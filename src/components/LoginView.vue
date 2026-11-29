<script setup lang="ts">
import { onMounted, ref } from "vue";
import LoginForm from "./LoginForm.vue";

const TOKEN_KEY = "silkio-space-session-token";

// 预渲染时没有 window/localStorage，挂载后再读取登录状态与回跳地址
const loggedIn = ref(false);
const redirect = ref("");

onMounted(() => {
  loggedIn.value = Boolean(localStorage.getItem(TOKEN_KEY));
  redirect.value = new URLSearchParams(window.location.search).get("redirect") || "";
});

function onSuccess(token: string) {
  localStorage.setItem(TOKEN_KEY, token);
  if (redirect.value) {
    window.location.assign(redirect.value);
    return;
  }
  loggedIn.value = true;
}

function logout() {
  localStorage.removeItem(TOKEN_KEY);
  loggedIn.value = false;
}
</script>

<template>
  <div
    class="form-card mx-auto max-w-md rounded-card border border-hairline bg-white p-6 sm:p-8"
  >
    <div v-if="loggedIn" class="flex flex-col items-start gap-3">
      <h2 class="text-lg font-medium text-carbon">已登录</h2>
      <p class="text-sm text-pewter">
        当前浏览器已保存登录凭证，购买云同步权限时会自动绑定到该账号。
      </p>
      <div class="flex items-center gap-4">
        <a
          v-if="redirect"
          :href="redirect"
          class="tds-transition text-sm text-primary hover:underline"
        >
          继续购买
        </a>
        <a v-else href="/pricing/" class="tds-transition text-sm text-primary hover:underline">
          购买云同步权限
        </a>
        <button
          type="button"
          class="tds-transition text-sm text-pewter hover:underline"
          @click="logout"
        >
          退出登录
        </button>
      </div>
    </div>
    <LoginForm v-else @success="onSuccess" />
  </div>
</template>
