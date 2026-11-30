<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from "vue";
import QRCode from "qrcode";

// 统一使用生产 API；需要指向其他环境时用 PUBLIC_SYNC_API_BASE_URL 覆盖。
const fallbackApiRoot = "https://space.silkio.cn";
const API_ROOT = (import.meta.env.PUBLIC_SYNC_API_BASE_URL || fallbackApiRoot)
  .replace(/\/+$/, "")
  .replace(/\/api$/, "");
const apiUrl = (path: string) => `${API_ROOT}/api${path}`;
const TOKEN_KEY = "silkio-space-session-token";

// 微信委托代扣需额外申请，且要求商户稳定运营一段时间；当前先关闭用户入口。
// 代码路径保留，后续资质满足时改为 true 即可恢复。
const SUBSCRIPTION_VISIBLE = false;

interface Plan {
  id: string;
  label: string;
  amountFen: number;
  amountYuan: number;
  renewAmountFen?: number;
  renewAmountYuan?: number;
  compareAtFen?: number;
  compareAtYuan?: number;
  autoRenew?: boolean;
  durationDays: number;
  description: string;
}

interface PayOrder {
  outTradeNo: string;
  status: string;
  codeUrl: string;
  amountFen: number;
  expiresAtMs: number;
  transactionId: string;
}

interface PayContract {
  outContractCode: string;
  uid: string;
  plan: string;
  status: string;
  redirectUrl: string;
  contractId: string;
  chargeCount: number;
}

// 与后端 pay/config.js 默认套餐保持一致；后端不可达时兜底展示
const FALLBACK_PLANS: Plan[] = [
  {
    id: "sub_month",
    label: "连续包月",
    amountFen: 400,
    amountYuan: 4,
    renewAmountFen: 600,
    renewAmountYuan: 6,
    compareAtYuan: 8,
    autoRenew: true,
    durationDays: 31,
    description: "Silkio Space 同步权限连续包月（首期 31 天）",
  },
  {
    id: "month",
    label: "单月",
    amountFen: 800,
    amountYuan: 8,
    durationDays: 31,
    description: "Silkio Space 同步权限单月（31 天）",
  },
  {
    id: "year",
    label: "年卡",
    amountFen: 4800,
    amountYuan: 48,
    durationDays: 372,
    description: "Silkio Space 同步权限年卡（372 天）",
  },
];

const token = ref("");
const loginUrl = ref("/login/");
const plans = ref<Plan[]>([]);
const selectedPlan = ref("month");
const qrDataUrl = ref("");
const order = ref<PayOrder | null>(null);
const contract = ref<PayContract | null>(null);
const statusText = ref("");
const busy = ref(false);
const message = ref("");
const isError = ref(false);

const selectedPlanObj = computed(
  () => plans.value.find((plan) => plan.id === selectedPlan.value),
);
const isSubscription = computed(() => selectedPlanObj.value?.autoRenew === true);

let pollTimer: number | undefined;
let polling = false;

const buttonClass =
  "tds-transition flex h-11 w-full items-center justify-center rounded-btn bg-primary text-sm font-medium text-white hover:bg-primary-hover disabled:cursor-not-allowed disabled:opacity-60";

function setMessage(text: string, error = false) {
  message.value = text;
  isError.value = error;
}

function stopPolling() {
  if (pollTimer !== undefined) window.clearTimeout(pollTimer);
  pollTimer = undefined;
  polling = false;
}

async function api(path: string, options: RequestInit = {}) {
  const headers = new Headers(options.headers);
  headers.set("Content-Type", "application/json");
  if (token.value) headers.set("Authorization", `Bearer ${token.value}`);

  const response = await fetch(apiUrl(path), { ...options, headers });
  const text = await response.text();
  let data: any = {};
  try {
    data = text ? JSON.parse(text) : {};
  } catch {
    throw new Error("服务返回了无法识别的响应");
  }
  if (!response.ok || data.ok === false) {
    throw new Error(data.error?.message || data.message || `请求失败（HTTP ${response.status}）`);
  }
  return data;
}

function visiblePlans(items: Plan[]): Plan[] {
  return SUBSCRIPTION_VISIBLE
    ? items
    : items.filter((plan) => plan.id !== "sub_month" && !plan.autoRenew);
}

async function loadPlans() {
  try {
    const data = await api("/pay/plans");
    const remote: Plan[] = data.plans || [];
    plans.value = remote.length ? visiblePlans(remote) : visiblePlans(FALLBACK_PLANS);
  } catch {
    plans.value = visiblePlans(FALLBACK_PLANS);
  }
  if (!plans.value.some((item) => item.id === selectedPlan.value)) {
    selectedPlan.value = plans.value[0]?.id ?? "month";
  }
}

function onSelectPlan(event: Event) {
  const detail = (event as CustomEvent).detail as { planId?: string } | undefined;
  if (!detail?.planId) return;
  if (!SUBSCRIPTION_VISIBLE && detail.planId === "sub_month") return;
  selectedPlan.value = detail.planId;
}

function orderStatusText(status: string) {
  if (status === "PAID") return "支付成功，同步权限已开通。";
  if (status === "CLOSED") return "订单已关闭。";
  if (status === "EXPIRED") return "二维码已过期，请刷新后重新扫码。";
  if (status === "FAILED") return "订单创建失败，请重新下单。";
  if (status === "USERPAYING") return "用户支付中，请稍候……";
  return "请使用微信扫码支付，支付完成后页面会自动更新。";
}

function contractStatusText(status: string) {
  if (status === "ACTIVE") return "连续包月已生效，当前周期权益保留至到期。";
  if (status === "TERMINATED") return "连续包月协议已解约，当前周期权益保留至到期。";
  if (status === "SIGNING") return "请使用微信扫码确认签约；签约成功后将按首期价格自动扣款开通。";
  return "请使用微信扫码确认签约。";
}

function schedulePoll(deadline: number) {
  if (Date.now() > deadline) {
    stopPolling();
    statusText.value = "支付确认超时，请刷新二维码后重新扫码。";
    return;
  }
  pollTimer = window.setTimeout(async () => {
    if (polling || !order.value) return;
    polling = true;
    try {
      const data = await api(
        `/pay/wechat/order?outTradeNo=${encodeURIComponent(order.value.outTradeNo)}`,
      );
      order.value = data.order;
      statusText.value = orderStatusText(data.order.status);
      if (data.order.status === "PAID") {
        stopPolling();
        setMessage("同步权限已开通，请回到桌面客户端使用。");
      } else if (["CLOSED", "EXPIRED", "FAILED"].includes(data.order.status)) {
        stopPolling();
      } else {
        schedulePoll(deadline);
      }
    } catch (error) {
      stopPolling();
      setMessage(error instanceof Error ? error.message : String(error), true);
    } finally {
      polling = false;
    }
  }, 2000);
}

function scheduleContractPoll(deadline: number) {
  if (Date.now() > deadline) {
    stopPolling();
    statusText.value = "签约确认超时，请刷新二维码后重试。";
    return;
  }
  pollTimer = window.setTimeout(async () => {
    if (polling || !contract.value) return;
    polling = true;
    try {
      const data = await api("/pay/wechat/contract");
      contract.value = data.contract;
      statusText.value = contractStatusText(data.contract.status);
      if (data.contract.status !== "SIGNING") {
        stopPolling();
        if (data.contract.status === "ACTIVE") {
          setMessage("签约成功，首期扣款完成后同步权限将自动开通，可回到桌面客户端使用。");
        }
      } else {
        scheduleContractPoll(deadline);
      }
    } catch (error) {
      stopPolling();
      setMessage(error instanceof Error ? error.message : String(error), true);
    } finally {
      polling = false;
    }
  }, 3000);
}

async function refreshContract() {
  try {
    const data = await api("/pay/wechat/contract");
    contract.value = data.contract;
  } catch {
    // 连续包月未开通或查询失败时不打扰购买流程
  }
}

async function terminateSubscription() {
  if (busy.value || contract.value?.status !== "ACTIVE") return;
  if (!window.confirm("确认关闭自动续费？当前周期权益保留至到期。")) return;

  stopPolling();
  busy.value = true;
  setMessage("");
  try {
    const data = await api("/pay/wechat/contract/terminate", {
      method: "POST",
      body: JSON.stringify({}),
    });
    contract.value = data.contract;
    statusText.value = contractStatusText(data.contract.status);
    setMessage("已关闭自动续费，当前周期权益保留至到期。");
  } catch (error) {
    setMessage(error instanceof Error ? error.message : String(error), true);
  } finally {
    busy.value = false;
  }
}

async function startPurchase() {
  if (busy.value) return;
  if (!SUBSCRIPTION_VISIBLE && (isSubscription.value || selectedPlan.value === "sub_month")) {
    setMessage("连续包月暂未开放，请选择单月或年卡。", true);
    return;
  }
  stopPolling();
  busy.value = true;
  setMessage("");
  try {
    if (SUBSCRIPTION_VISIBLE && isSubscription.value) {
      const data = await api("/pay/wechat/contract/sign", {
        method: "POST",
        body: JSON.stringify({ plan: selectedPlan.value }),
      });
      contract.value = data.contract;
      order.value = null;
      qrDataUrl.value = await QRCode.toDataURL(data.contract.redirectUrl, {
        width: 240,
        margin: 1,
        errorCorrectionLevel: "M",
      });
      statusText.value = contractStatusText(data.contract.status);
      scheduleContractPoll(Date.now() + 15 * 60 * 1000);
    } else {
      const data = await api("/pay/wechat/order", {
        method: "POST",
        body: JSON.stringify({ plan: selectedPlan.value }),
      });
      order.value = data.order;
      contract.value = null;
      qrDataUrl.value = await QRCode.toDataURL(data.order.codeUrl, {
        width: 240,
        margin: 1,
        errorCorrectionLevel: "M",
      });
      statusText.value = orderStatusText(data.order.status);
      schedulePoll(Date.now() + 10 * 60 * 1000);
    }
  } catch (error) {
    setMessage(error instanceof Error ? error.message : String(error), true);
  } finally {
    busy.value = false;
  }
}

function logout() {
  stopPolling();
  token.value = "";
  order.value = null;
  contract.value = null;
  qrDataUrl.value = "";
  localStorage.removeItem(TOKEN_KEY);
  setMessage("已退出登录。");
}

onMounted(() => {
  token.value = localStorage.getItem(TOKEN_KEY) || "";
  const requested = new URLSearchParams(window.location.search).get("plan");
  if (requested && (SUBSCRIPTION_VISIBLE || requested !== "sub_month")) {
    selectedPlan.value = requested;
  }
  // 登录入口统一为 /login/，登录成功后凭 redirect 回到当前页继续购买
  loginUrl.value = `/login/?redirect=${encodeURIComponent(
    window.location.pathname + window.location.search,
  )}`;
  window.addEventListener("silkio:select-plan", onSelectPlan);
  loadPlans();
  if (SUBSCRIPTION_VISIBLE && token.value) void refreshContract();
});

onUnmounted(() => {
  window.removeEventListener("silkio:select-plan", onSelectPlan);
  stopPolling();
});
</script>

<template>
  <div class="mx-auto max-w-xl">
    <div v-if="!token" class="flex flex-col items-start gap-4">
      <p class="text-sm text-pewter">
        购买前请先登录 Silkio Space 账号，支付成功后云同步权限会自动绑定到该账号。
      </p>
      <a :href="loginUrl" :class="buttonClass">登录后购买</a>
      <p class="text-sm text-pewter">
        还没有账号？<a href="/register/" class="text-primary hover:underline">先注册</a>
      </p>
    </div>

    <div v-else class="flex flex-col gap-5">
      <div class="flex items-center justify-between">
        <p class="text-sm text-pewter">已登录，确认套餐后扫码支付。</p>
        <button type="button" class="text-xs text-pewter hover:underline" @click="logout">退出</button>
      </div>

      <div
        v-if="selectedPlanObj"
        class="flex items-center justify-between rounded-card border border-primary bg-purple-50 px-4 py-3 text-sm"
      >
        <span class="flex-1 text-carbon">
          <span
            v-if="selectedPlanObj.compareAtYuan"
            class="mr-2 inline-flex items-center rounded-btn bg-primary px-2 py-0.5 text-xs font-medium text-white"
          >
            首月特惠
          </span>
          {{ selectedPlanObj.label }}
        </span>
        <span class="font-medium text-carbon">
          <span
            v-if="selectedPlanObj.compareAtYuan"
            class="mr-1 text-xs font-normal text-fog line-through"
          >
            ¥{{ selectedPlanObj.compareAtYuan.toFixed(2) }}
          </span>
          ¥{{ selectedPlanObj.amountYuan.toFixed(2) }}
          <template v-if="selectedPlanObj.renewAmountYuan">
            · 此后 ¥{{ selectedPlanObj.renewAmountYuan.toFixed(2) }}/月自动续费
          </template>
        </span>
      </div>
      <p v-else class="text-sm text-fog">正在获取套餐信息…</p>

      <div
        v-if="SUBSCRIPTION_VISIBLE && contract?.status === 'ACTIVE'"
        class="flex items-center justify-between gap-4 rounded-btn border border-hairline px-4 py-3 text-sm"
      >
        <div>
          <p class="font-medium text-carbon">连续包月已生效</p>
          <p class="mt-0.5 text-xs text-pewter">
            关闭后不再自动续费，当前周期权益保留至到期。
          </p>
        </div>
        <button
          type="button"
          :disabled="busy"
          class="shrink-0 text-xs text-pewter hover:underline disabled:cursor-not-allowed disabled:opacity-60"
          @click="terminateSubscription"
        >
          {{ busy ? "处理中…" : "关闭自动续费" }}
        </button>
      </div>
      <p
        v-else-if="SUBSCRIPTION_VISIBLE && contract?.status === 'TERMINATED'"
        class="rounded-btn border border-hairline px-4 py-3 text-xs text-pewter"
      >
        连续包月已解约，当前周期权益保留至到期。
      </p>

      <a href="#plans" class="text-xs text-primary hover:underline">更换套餐</a>

      <button type="button" :disabled="busy || !selectedPlanObj" :class="buttonClass" @click="startPurchase">
        {{ busy ? "请稍候…" : isSubscription ? "微信扫码签约并开通" : "微信扫码支付" }}
      </button>

      <div v-if="qrDataUrl" class="flex flex-col items-center gap-3 rounded-btn border border-hairline p-6">
        <img
          :src="qrDataUrl"
          :alt="isSubscription ? '微信签约二维码' : '微信支付二维码'"
          class="h-60 w-60"
        />
        <p class="text-center text-sm text-carbon">{{ statusText }}</p>
        <button type="button" class="text-xs text-primary hover:underline" @click="startPurchase">
          刷新二维码
        </button>
      </div>
    </div>

    <p
      v-if="message"
      role="status"
      aria-live="polite"
      class="mt-5 text-sm"
      :class="isError ? 'text-[#b42318]' : 'text-pewter'"
    >
      {{ message }}
    </p>
  </div>
</template>
