<script setup>
import { ref, computed } from 'vue'

const newTask = ref('')
const tasks = ref([
  { id: 1, text: 'Run npm install', done: true },
  { id: 2, text: 'Run npm run dev', done: false },
])

const remaining = computed(() => tasks.value.filter((t) => !t.done).length)

function addTask() {
  const text = newTask.value.trim()
  if (!text) return
  tasks.value.push({ id: Date.now(), text, done: false })
  newTask.value = ''
}

function removeTask(id) {
  tasks.value = tasks.value.filter((t) => t.id !== id)
}
</script>

<template>
  <section class="card">
    <h2>Tasks <small>{{ remaining }} left</small></h2>

    <div class="add">
      <input v-model="newTask" placeholder="Add a task" @keyup.enter="addTask" />
      <button @click="addTask">Add task</button>
    </div>

    <ul v-if="tasks.length">
      <li v-for="task in tasks" :key="task.id">
        <label>
          <input type="checkbox" v-model="task.done" />
          <span :class="{ done: task.done }">{{ task.text }}</span>
        </label>
        <button class="remove" @click="removeTask(task.id)" aria-label="Delete task">✕</button>
      </li>
    </ul>
    <p v-else class="empty">No tasks yet. Add one above.</p>
  </section>
</template>

<style scoped>
.card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 20px; }
h2 { margin: 0 0 12px; font-size: 1.1rem; }
small { color: var(--muted); font-weight: 400; margin-left: 6px; }
.add { display: flex; gap: 8px; margin-bottom: 12px; }
.add input { flex: 1; padding: 8px 10px; border: 1px solid var(--border); border-radius: 6px; font: inherit; }
.add button { border: 0; background: var(--accent); color: #fff; border-radius: 6px; padding: 8px 14px; }
ul { list-style: none; margin: 0; padding: 0; }
li { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-top: 1px solid var(--border); }
label { display: flex; gap: 10px; align-items: center; cursor: pointer; }
.done { text-decoration: line-through; color: var(--muted); }
.remove { border: 0; background: none; color: var(--muted); }
.remove:hover { color: #c0392b; }
.empty { color: var(--muted); margin: 0; }
</style>
