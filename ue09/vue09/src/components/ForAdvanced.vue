<script setup lang="ts">
import {ref} from "vue";

const f = ref(["Andreas", "Katrin", "Felix", "Max"]);

const myObject=ref({
  name: "Felix",
  age: "8",
  kid: true
});
</script>

<template>
  <h2> v-for für Zahlenliste </h2>
  <span v-for="n in 10">{{ n }}, </span>

  <h2>v-for mit key</h2>
  <ul>
    <li v-for="(name,i) in f" :key="name">{{ name }} ({{i}})</li>
  </ul>

  <h2>v-for mit template</h2>
  <ul>
    <template v-for="(name) in f">
      <li>{{ name }}</li>
      <li>{{ name }}</li>
      <li>{{ name }}</li>
    </template>
  </ul>

  <h2>v-for mit Objekt</h2>
  <h3>value only</h3>
  <ul>
    <li v-for="value in myObject">{{ value }}</li>
  </ul>
  <h3>key und value</h3>
  <ul>
    <li v-for="(value, key) in myObject">{{key}}: {{value}}</li>
  </ul>
  <h3>key, value und index</h3>
  <ul>
    <li v-for="(value, key, index) in myObject">{{index}}. {{key}}: {{ value}}</li>
  </ul>
</template>

<style scoped>

</style>