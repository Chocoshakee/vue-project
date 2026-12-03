<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <section class="card">
    <h2>Counter</h2>
    <div class="row">
      <button @click="count--" aria-label="Decrease">−</button>
      <strong>{{ count }}</strong>
      <button @click="count++" aria-label="Increase">+</button>
      <button class="ghost" @click="count = 0">Reset</button>
    </div>
  </section>
</template>

<style scoped>
.card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 20px; }
h2 { margin: 0 0 12px; font-size: 1.1rem; }
.row { display: flex; align-items: center; gap: 12px; }
strong { min-width: 2.5ch; text-align: center; font-size: 1.4rem; }
button { border: 0; background: var(--accent); color: #fff; border-radius: 6px; padding: 6px 14px; }
button.ghost { background: transparent; color: var(--muted); border: 1px solid var(--border); margin-left: auto; }
</style>
