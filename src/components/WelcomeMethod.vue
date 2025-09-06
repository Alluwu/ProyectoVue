<template>
  <div class="box">
    <h2>Con <code>method</code></h2>
    <p>{{ welcomeMethod() }}</p>
    <small>🔁 Se ejecuta en cada render.</small>
  </div>
</template>

<script setup>
const props = defineProps({
  name: { type: String, default: '' }
})

function welcomeMethod () {
  console.log('[method] ejecutando…')
  const trimmed = props.name.trim()
  return trimmed ? `¡Bienvenido/a, ${trimmed}!` : '¡Bienvenido/a!'
}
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