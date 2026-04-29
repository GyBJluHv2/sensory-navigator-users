<template>
  <div class="card" style="max-width: 480px; margin: 2rem auto">
    <h2>Регистрация</h2>
    <div v-if="error" class="error">{{ error }}</div>
    <form @submit.prevent="onSubmit">
      <label>Email</label>
      <input v-model="email" type="email" required />
      <label>Имя пользователя</label>
      <input v-model="username" type="text" required minlength="3" maxlength="64" />
      <label>Отображаемое имя (необязательно)</label>
      <input v-model="displayName" type="text" />
      <label>Пароль</label>
      <input v-model="password" type="password" required minlength="6" />
      <label>Повторите пароль</label>
      <input v-model="passwordConfirm" type="password" required minlength="6" />
      <div style="margin-top: 1rem; display: flex; gap: 0.5rem">
        <button class="button" :disabled="auth.loading">Зарегистрироваться</button>
        <router-link to="/login" class="button secondary">Уже есть аккаунт</router-link>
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
const username = ref("");
const displayName = ref("");
const password = ref("");
const passwordConfirm = ref("");
const error = ref("");

async function onSubmit() {
  error.value = "";
  if (password.value !== passwordConfirm.value) {
    error.value = "Пароли не совпадают";
    return;
  }
  try {
    await auth.register({
      email: email.value,
      username: username.value,
      password: password.value,
      display_name: displayName.value,
    });
    router.push("/profile");
  } catch (e) {
    error.value = e instanceof Error ? e.message : "Ошибка регистрации";
  }
}
</script>