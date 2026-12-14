<script setup lang="ts">
import {ref} from "vue";

const emit = defineEmits<{
  simpleEvent: [],
  myEvent: [val: string],
  done: [time: number],
}>();

const p = ref("");

const timer = 2000;

setTimeout(() => {
  emit("done", timer);
}, timer);
</script>

<template>
  <h3>simpleEvent - ohne Parameter</h3>
  <button @click="emit('simpleEvent')">Emit - simple</button>

  <h3>myEvent - 1 Parameter</h3>
  <input v-model="p">
  <button @click="emit('myEvent', p)">Emit - my</button>
</template>

<style scoped>

</style>