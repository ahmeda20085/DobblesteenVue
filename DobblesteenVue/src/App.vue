<script setup>
import { ref } from "vue";
import Dobblesteen from "./components/HelloWorld.vue";

const count = ref({
  1: 0,
  2: 0,
  3: 0,
  4: 0,
  5: 0,
  6: 0,
});
</script>

<template>
  <h1>JavaScript dobbelstenen</h1>
  <Dobblesteen v-model="count" />
  <p>Totaal aantal 6: {{ count[6] }}</p>
</template>