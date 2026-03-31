<template>
  <table class="table">
    <thead>
      <tr>
        <th scope="col">Id</th>
        <th scope="col">Email</th>
        <th scope="col">Action</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="user in users" :key="user.id">
        <th scope="row">{{ user.id }}</th>
        <td>{{ user.email }}</td>
        <td>
          <button
            type="button"
            class="btn btn-sm btn-danger"
            @click="removeLine(user.id)"
          >
            <Trash2 size="15" />
          </button>
        </td>
      </tr>
    </tbody>
  </table>
</template>
<script setup>
import { Trash2 } from "@lucide/vue";
const emit = defineEmits(["on-remove"]);
defineProps({
  users: Array,
});

const removeLine = (userId) => {
  emit("on-remove", userId);
};
</script>
<style>
</style>