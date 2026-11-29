<script setup lang="ts">
import { ref } from "vue";

// 统一使用生产 API；需要指向其他环境时用 PUBLIC_SYNC_API_BASE_URL 覆盖。
const fallbackApiRoot = "https://space.silkio.cn";

const API_ROOT = (import.meta.env.PUBLIC_SYNC_API_BASE_URL || fallbackApiRoot)
  .replace(/\/+$/, "")
  .replace(/\/api$/, "");
const apiUrl = (path: string) => `${API_ROOT}/api${path}`;

const emit = defineEmits<{ (e: "success", token: string): void }>();

const account = ref("");
const password = ref("");
const busy = ref(false);
const message = ref("");
const isError = ref(false);

const fieldClass = "field-input";
const buttonClass =
  "tds-transition flex h-11 w-full items-center justify-center rounded-btn bg-primary text-sm font-medium text-white hover:bg-primary-hover disabled:cursor-not-allowed disabled:opacity-60";

async function login() {
  if (busy.value) return;
  busy.value = true;
  message.value = "";
  isError.value = false;
  try {
    const response = await fetch(apiUrl("/auth/login"), {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ account: account.value.trim(), password: password.value }),
    });
    const text = await response.text();
    let data: {
      ok?: boolean;
      token?: string;
      message?: string;
      error?: { message?: string };
    } = {};
    try {
      data = text ? JSON.parse(text) : {};
    } catch {
      throw new Error("服务返回了无法识别的响应");
    }
    if (!response.ok || data.ok === false || !data.token) {
      throw new Error(data.error?.message || data.message || "请求失败，请稍后重试");
    }
    password.value = "";
    emit("success", data.token);
  } catch (error) {
    isError.value = true;
    message.value = error instanceof Error ? error.message : String(error);
  } finally {
    busy.value = false;
  }
}
</script>

<template>
  <form class="flex flex-col gap-5" :aria-busy="busy" @submit.prevent="login">
    <div class="field flex flex-col gap-1">
      <label for="login-account" class="text-sm font-medium text-carbon">邮箱</label>
      <input
        id="login-account"
        v-model.trim="account"
        name="account"
        type="email"
        required
        autocomplete="username"
        autocapitalize="none"
        spellcheck="false"
        enterkeyhint="next"
        :class="fieldClass"
      />
    </div>
    <div class="field flex flex-col gap-1">
      <label for="login-password" class="text-sm font-medium text-carbon">密码</label>
      <input
        id="login-password"
        v-model="password"
        name="password"
        type="password"
        required
        autocomplete="current-password"
        enterkeyhint="done"
        :class="fieldClass"
      />
    </div>
    <button type="submit" :disabled="busy" :class="buttonClass">
      {{ busy ? "请稍候…" : "登录" }}
    </button>
    <p class="text-center text-sm text-pewter">
      还没有账号？<a href="/register/" class="text-primary hover:underline">先注册</a>
    </p>
    <p
      v-if="message"
      role="status"
      aria-live="polite"
      class="text-sm"
      :class="isError ? 'text-[#b42318]' : 'text-pewter'"
    >
      {{ message }}
    </p>
  </form>
</template>
