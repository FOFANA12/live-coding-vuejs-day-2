<template>
  <div class="container">
    <div class="form-section mb-4">
      <UserForm />
      <p class="text-success" v-if="isAdminLocal">Bonjour admin</p>
    </div>

    <UserList :users="store.users" @on-remove="actionChildComponent"/>
  </div>
</template>

<script setup>
import { computed } from "vue";
import { useUserStore } from "./stores/user";

import UserForm from "./components/UserForm.vue";
import UserList from "./components/UserList.vue";

const store = useUserStore();

const isAdminLocal = computed(() => store.inputEmail === "fof@gmail.com");

const actionChildComponent = (userId) => {
  store.removeUser(userId);
}
</script>

<style scoped>
</style>