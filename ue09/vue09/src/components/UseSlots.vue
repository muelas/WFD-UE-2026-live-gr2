<script setup lang="ts">

import Slots from "@/components/Slots.vue";
</script>

<template>
  <h2>Slots mit Inhalt</h2>
<Slots>
  <template v-slot:header>
    Urlaubsziele 2027
  </template>

  <p>Entdecke die schönsten Strände...</p>
  <p>Heute noch buchen!</p>

  <template #footer>
    14.12.2026
  </template>
</Slots>
  <h2>Slots mit Default Inhalt</h2>
  <Slots>
    <template #default>Ich bin der Inhalt!</template>
  </Slots>
</template>

<style scoped>

</style>