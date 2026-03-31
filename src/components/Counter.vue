<template>
  <h2>Valeur actuelle est : {{ store.count }}</h2>
  <button type="button" class="btn btn-info me-4" @click="store.increment">+</button>
  <button type="button" class="btn btn-danger" @click="store.decrement">-</button>
</template>
<script setup>
import { useCounterStore } from "@stores";
const store = useCounterStore();
</script>

<style scoped>
</style>