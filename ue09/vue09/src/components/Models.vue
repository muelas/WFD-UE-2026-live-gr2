<script setup lang="ts">
import {onMounted, onUpdated, ref} from "vue";

const name = ref("Max");
const type = ref("k");
const check = ref();

//Lifecycle Hook Test
onMounted(() => {
  console.log("'Models' wurde gemounted!");
});

onUpdated(() => {
  console.log("'Models' wurde geupdated!");
});
</script>

<template>
  <label for="name">Name: </label><input id="name" v-model="name" value="does not work">
  <p>Variable "name": {{ name }}</p>

  <label for="type">Type: </label>
  <select id="type" v-model="type">
    <option value="a">Adult</option>
    <option value="k">Kid</option>
  </select>
  <p>Variable "type": {{ type }}</p>

  <label for="check">School: </label>
  <input id="check" type="checkbox" v-model="check" true-value="yes" false-value="no">
  <p>Variable "check": {{ check }}</p>
</template>

<style scoped>
</style>