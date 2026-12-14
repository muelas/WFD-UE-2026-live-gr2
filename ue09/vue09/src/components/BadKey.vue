<!-- TODO -->
<!--
Das Experiment: So siehst du den Fehler
Führe im linken (schlechten) Bereich folgende Schritte aus:

Schreibe in das Input-Feld neben Alice den Text: "Ich bin Alice".

Klicke auf den Löschen-Button neben Alice.

Das Ergebnis:

Alice verschwindet (korrekt).

Bob rutscht nach oben an die erste Stelle.

ABER: Im Input-Feld neben Bob steht plötzlich "Ich bin Alice". 😱
-->

<script setup lang="ts">

import {ref} from 'vue';

// 1. Typ-Definition für unsere User
interface User {
  id: number;
  name: string;
}

// Initiale Daten generieren
const getInitialUsers = (): User[] => [
  {id: 1, name: 'Alice'},
  {id: 2, name: 'Bob'},
  {id: 3, name: 'Charlie'},
];

// 2. Reactive State
// Wichtig: Wir kopieren die Arrays, damit sie unabhängig voneinander sind
const usersBad = ref<User[]>(getInitialUsers());
const usersGood = ref<User[]>(getInitialUsers());

// 3. Logik zum Löschen

// SCHLECHT: Löschen basierend auf Index
const removeByIndex = (index: number) => {
  usersBad.value.splice(index, 1);
};

// GUT: Löschen basierend auf ID
const removeById = (id: number) => {
  usersGood.value = usersGood.value.filter((user) => user.id !== id);
};
</script>

<template>
  <div class="wrapper">

    <div class="card error">
      <h2>❌ Don't: Index als Key</h2>
      <p class="desc">Schreibe Text bei "Alice" und lösche sie dann.</p>

      <ul>
        <li v-for="(user, index) in usersBad" :key="index">
          <div class="row">
            <strong>{{ user.name }}</strong>
            <input type="text" placeholder="Notiz..."/>
            <button @click="removeByIndex(index)">Löschen</button>
          </div>
        </li>
      </ul>
    </div>

    <div class="card success">
      <h2>✅ Do: ID als Key</h2>
      <p class="desc">Hier wird der Input korrekt mitgelöscht.</p>

      <ul>
        <li v-for="user in usersGood" :key="user.id">
          <div class="row">
            <strong>{{ user.name }}</strong>
            <input type="text" placeholder="Notiz..."/>
            <button @click="removeById(user.id)">Löschen</button>
          </div>
        </li>
      </ul>
    </div>

  </div>
</template>

<style scoped>
.wrapper {
  display: flex;
  gap: 2rem;
  font-family: sans-serif;
}

.card {
  border: 1px solid #ccc;
  padding: 1rem;
  border-radius: 8px;
  width: 300px;
}

.error {
  border-color: red;
  background-color: #fff0f0;
}

.success {
  border-color: green;
  background-color: #f0fff0;
}

ul {
  padding: 0;
}

li {
  list-style: none;
  margin-bottom: 0.5rem;
}

.row {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

input {
  width: 80px;
}
</style>