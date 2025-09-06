<template>
  <div class="box">
    <h3>Forzando renders</h3>
    <p>Contador: {{ counter }}</p>
    <button @click="counter++">Incrementar</button>
    <small>Este contador provoca renders sin cambiar <code>name</code>.</small>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const counter = ref(0)
</script>

<style scoped>
.box {
  background: var(--card);
  border: 1px solid var(--code-border);
  border-radius: 10px;
  padding: 12px;
  box-shadow: var(--shadow);
  color: var(--fg);
}
small { color: var(--muted); }

code {
  background: var(--code-bg);
  color: var(--code-fg);
  border: 1px solid var(--code-border);
  padding: 2px 6px;
  border-radius: 6px;
  font-weight: 600;
}
</style>