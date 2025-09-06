<template>
  <div class="box">
    <h2>Con <code>computed</code></h2>
    <p>{{ welcome }}</p>
    <small>⚙️ Se recalcula solo cuando se ingresa <code>Nombre de usuario</code>.</small>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  name: { type: String, default: '' }
})

const welcome = computed(() => {
  console.log('[computed] recalculando…')
  const trimmed = props.name.trim()
  return trimmed ? `¡Bienvenido/a, ${trimmed}!` : '¡Bienvenido/a!'
})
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