<template>
  <main class="tracker">
    <h1>Student Score Tracker</h1>

    <section>
      <p><strong>Student:</strong> {{ studentName }}</p>
      <ul>
        <li v-for="(item, index) in scores" :key="index">
          {{ item.subject }}: {{ item.score }}
          <span :class="['score-badge', scoreStatus(item.score)]">
            {{ scoreStatus(item.score) }}
          </span>
        </li>
      </ul>

      <div class="results">
        <p><strong>Total score:</strong> {{ totalScore }}</p>
        <p><strong>Average score:</strong> {{ averageScore }}</p>
        <p>
          <strong>Status:</strong>
          <span :class="['status-badge', statusClass]">{{ status }}</span>
        </p>
      </div>
    </section>
  </main>
</template>

<script setup>
import { computed, ref } from 'vue'

const studentName = ref('Mr. Daniel')
const scores = ref([
  { subject: 'English', score: 24 },
  { subject: 'Vue.js', score: 35 },
  { subject: 'Laravel', score: 10 }
])

const passingScore = 50

const totalScore = computed(() => {
  return scores.value.reduce((sum, item) => sum + item.score, 0)
})

const averageScore = computed(() => {
  if (scores.value.length === 0) return 0
  return Math.round(totalScore.value / scores.value.length)
})

const status = computed(() => {
  return averageScore.value >= passingScore ? 'Pass' : 'Fail'
})

const statusClass = computed(() => {
  return status.value === 'Pass' ? 'pass' : 'fail'
})

const scoreStatus = (score) => {
  return score >= passingScore ? 'Pass' : 'Fail'
}
</script>

<style scoped>
.tracker {
  max-width: 600px;
  margin: 32px auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 12px;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 18px;
}

ul {
  padding-left: 20px;
}

li {
  margin-bottom: 8px;
}

.score-badge,
.status-badge {
  display: inline-block;
  margin-left: 12px;
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 0.85rem;
  color: #fff;
}

.pass {
  background-color: #198754;
}

.fail {
  background-color: #dc3545;
}

.results {
  margin-top: 16px;
}
</style>