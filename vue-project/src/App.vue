<script setup>
import { ref } from "vue";

let htmlk = ref(`<p class="text-7xl text-amber-500">Panthera je najj!</p>`);
function Promijeni_h() {
  htmlk.value = `<p class="text-9xl text-blue-600">Panterica je sve!</p>`;
}
</script>

<template>
  <div v-html="htmlk"></div>
  <button class="border-8 border-amber-950" @click="Promijeni_h">
    Promijeni html
  </button>
</template>

<style scoped></style>
