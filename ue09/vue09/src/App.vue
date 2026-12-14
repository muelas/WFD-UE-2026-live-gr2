<script setup lang="ts">
import Models from "@/components/Models.vue";
import BadKey from "@/components/BadKey.vue";
import Emits from "@/components/Emits.vue";
import UseEmits from "@/components/UseEmits.vue";
import ForAdvanced from "@/components/ForAdvanced.vue";
import UseSlots from "@/components/UseSlots.vue";
</script>

<template>
  <h1>Bad Key Example</h1>
  <BadKey></BadKey>
  <h1>v-model</h1>
  <Models></Models>
  <h1>Emits</h1>
  <UseEmits></UseEmits>
  <h1>v-for Advanced</h1>
  <ForAdvanced></ForAdvanced>
  <h1>Slots</h1>
  <UseSlots></UseSlots>
</template>

<style scoped></style>
