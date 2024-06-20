<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Check the seller before you pay</h1>
    <p>Profile photos on classifieds are often stolen. A quick check takes a minute.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Use the marketplace's protected payment option.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
