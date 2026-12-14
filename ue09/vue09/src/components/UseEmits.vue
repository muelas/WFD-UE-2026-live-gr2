<script setup lang="ts">
import Emits from "@/components/Emits.vue";
import {ref} from "vue";

const simple = ref(false);
const hello = ref("");
const t = ref();

function handleMe(val: string) {
  hello.value = val;
}

function timerDone(val: number) {
  t.value = val;
}
</script>

<template>
  <h2>Einbinden</h2>
  <Emits
      @simple-event="simple=true"
      @myEvent="handleMe"
      @done="timerDone"
  ></Emits>
  <h2>Ergebnisse der Events</h2>
  <ul>
    <li><b>Simple? </b><span v-if="simple">Wurde angeklickt!</span></li>
    <li><b>MyEvent: </b>{{ hello }}</li>
    <li><b>Done? </b>{{ t}}</li>
  </ul>
</template>

<style scoped>

</style>