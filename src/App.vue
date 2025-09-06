<template>
  <main class="container">
    <h1>Computed vs Method</h1>

    <UsuarioInput :modelValue="name" @update:modelValue="name = $event" />

    <section class="grid">
      <WelcomeComputed :name="name" />
      <WelcomeMethod :name="name" />
    </section>

    <CounterBox class="mt" />

    <details class="mt">
      <summary>Ver notas </summary>
      <p>Abre la consola:</p>
      <ul>
        <li><code>[computed]</code> se verá solo cuando cambie <code>name</code>.</li>
        <li><code>[method]</code> se verá en cada render (por ejemplo, al incrementar el contador).</li>
      </ul>
    </details>
  </main>
</template>

<script setup>
import { ref } from 'vue'
import UsuarioInput from './components/UsuarioInput.vue'
import WelcomeMethod from './components/WelcomeMethod.vue'
import WelcomeComputed from './components/WelcomeComputed.vue'
import CounterBox from './components/CounterBox.vue'

const name = ref('')
</script>

<style>
:root {
  color-scheme: light dark;
  --bg: #ffffff;
  --fg: #0f172a;
  --muted: #64748b;
  --border: #e5e7eb;
  --card: #ffffff;
  --card-border: #e5e7eb;
  --input-bg: #ffffff;
  --input-border: #cbd5e1;
  --code-bg: #e6f0ff;
  --code-fg: #0b2545;
  --code-border: #a7bcd6;
  --shadow: 0 1px 2px rgba(0,0,0,.06);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0b1220;
    --fg: #e5e7eb;
    --muted: #cbd5e1;
    --border: #1f2937;
    --card: #0f172a;
    --card-border: #1f2937;
    --input-bg: #111827;
    --input-border: #374151;
    --code-bg: #0b2545;
    --code-fg: #e6f0ff;
    --code-border: #2b3a55;
    --shadow: 0 1px 2px rgba(0,0,0,.3);
  }
}

html, body, #app {
  height: 100%;
  background: var(--bg);
  color: var(--fg);
}

.container {
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji", sans-serif;
  max-width: 720px;
  margin: 40px auto;
  padding: 0 16px;
}

.grid {
  display: grid;
  gap: 12px;
  grid-template-columns: 1fr;
  margin-top: 16px;
}
@media (min-width: 720px) {
  .grid {
    grid-template-columns: 1fr 1fr;
  }
}
.mt { margin-top: 16px; }

section, details, summary {
  background: transparent;
  color: inherit;
}

.box {
  background: var(--card);
  border: 1px solid var(--code-border);
  border-radius: 10px;
  padding: 12px;
  box-shadow: var(--shadow);
}

h1, h2, h3 { color: var(--fg); }
p { color: var(--fg); }
small { color: var(--muted); }

code {
  background: var(--code-bg);
  color: var(--code-fg);
  border: 1px solid var(--code-border);
  padding: 2px 6px;
  border-radius: 6px;
  font-weight: 600;
}
h2 code { display: inline-block; transform: translateY(-1px); }

input, select, textarea, button {
  background: var(--input-bg);
  color: var(--fg);
  border: 1px solid var(--input-border);
  border-radius: 8px;
  padding: 8px 10px;
  outline: none;
}
input:focus, select:focus, textarea:focus, button:focus {
  border-color: #60a5fa;
  box-shadow: 0 0 0 3px rgba(96,165,250,.25);
}

details {
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 8px 12px;
}
summary {
  cursor: pointer;
  color: var(--fg);
  font-weight: 600;
}
ul { margin: 8px 0 0 20px; }

* { background-clip: padding-box; }
</style>