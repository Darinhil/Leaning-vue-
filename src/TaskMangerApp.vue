<template>
  <main class="container py-5">
    <div class="card shadow-sm">
      <div class="card-body">
        <h1 class="card-title mb-4">Task Manager</h1>

        <form @submit.prevent="addTask" class="row g-3 align-items-end mb-4">
          <div class="col-md-6">
            <label class="form-label visually-hidden" for="taskName">Task</label>
            <input
              id="taskName"
              v-model="taskName"
              placeholder="Write task"
              type="text"
              class="form-control"
              autocomplete="off"
            />
          </div>

          <div class="col-md-3">
            <label class="form-label visually-hidden" for="priority">Priority</label>
            <select id="priority" v-model="priority" class="form-select">
              <option>High</option>
              <option>Medium</option>
              <option>Low</option>
            </select>
          </div>

          <div class="col-md-3 d-grid">
            <button type="submit" class="btn btn-primary">Add Task</button>
          </div>
        </form>

        <ul class="list-group">
          <li
            v-for="task in tasks"
            :key="task.id"
            class="list-group-item d-flex justify-content-between align-items-center"
          >
            <span>{{ task.name }}</span>
            <span :class="['badge', 'rounded-pill', priorityBadge(task.priority)]">
              {{ task.priority }}
            </span>
          </li>
        </ul>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'

const taskName = ref('')
const priority = ref('Medium')
const tasks = ref([])

const addTask = () => {
  if (!taskName.value.trim()) return

  tasks.value.push({
    id: Date.now(),
    name: taskName.value.trim(),
    priority: priority.value
  })

  taskName.value = ''
  priority.value = 'Medium'
}

const priorityBadge = (value) => {
  if (value === 'High') return 'bg-danger'
  if (value === 'Medium') return 'bg-warning text-dark'
  return 'bg-success'
}
</script>

<style scoped>
.card {
  max-width: 760px;
  margin: 0 auto;
}
</style>
