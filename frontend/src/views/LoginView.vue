<template>
  <div class="card" style="max-width: 420px; margin: 2rem auto">
    <h2>Вход</h2>
    <div v-if="error" class="error">{{ error }}</div>
    <form @submit.prevent="onSubmit">
      <label>Email</label>
      <input v-model="email" type="email" required />
      <label>Пароль</label>
      <input v-model="password" type="password" required minlength="6" />
      <div style="margin-top: 1rem; display: flex; gap: 0.5rem">
        <button class="button" :disabled="auth.loading">Войти</button>
        <router-link to="/register" class="button secondary">Регистрация</router-link>
      </div>
    </form>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useAuthStore } from "../stores/auth";

const auth = useAuthStore();
const router = useRouter();

const email = ref("");
const password = ref("");
const error = ref("");

async function onSubmit() {
  error.value = "";
  try {
    await auth.login(email.value, password.value);
    router.push("/profile");
  } catch (e) {
    error.value = e instanceof Error ? e.message : "Ошибка входа";
  }
}
</script>