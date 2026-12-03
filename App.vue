<script setup>
import TodoList from './components/TodoList.vue'
import CounterCard from './components/CounterCard.vue'
</script>

<template>
  <main class="page">
    <header>
      <h1>My Vue Project</h1>
      <p>Vue 3 + Vite. Edit <code>src/App.vue</code> to get started.</p>
    </header>
    <CounterCard />
    <TodoList />
  </main>
</template>

<style scoped>
.page { max-width: 560px; margin: 0 auto; padding: 48px 20px; display: grid; gap: 20px; }
h1 { margin: 0 0 4px; font-size: 2rem; }
header p { margin: 0; color: var(--muted); }
code { background: var(--border); padding: 1px 6px; border-radius: 4px; }
</style>
