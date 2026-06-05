<script setup>
import { computed, ref } from 'vue'

const maxCharacters = 120

const recipient = ref('A Friend')
const sender = ref('Your Name')
const message = ref('Hope your day is bright, kind, and full of good surprises.')
const fontSize = ref(24)
const isDarkMode = ref(false)
const cheers = ref(0)

const remainingCharacters = computed(() => maxCharacters - message.value.length)
const messageStatus = computed(() => {
  if (remainingCharacters.value === 0) return 'Limit reached'
  if (remainingCharacters.value <= 20) return 'Almost full'
  return 'Characters left'
})

function addCheer() {
  cheers.value += 1
}

function resetCheers() {
  cheers.value = 0
}
</script>

<template>
  <main class="page" :class="{ 'page-dark': isDarkMode }">
    <section class="workspace">
      <form class="controls" @submit.prevent>
        <div class="title-row">
          <div>
            <p class="eyebrow">Vue 3 Greeting Card</p>
            <h1>Build a card</h1>
          </div>

          <label class="toggle">
            <input v-model="isDarkMode" type="checkbox" />
            <span>Dark mode</span>
          </label>
        </div>

        <label>
          Recipient
          <input v-model.trim="recipient" type="text" maxlength="32" />
        </label>

        <label>
          Message
          <textarea v-model="message" :maxlength="maxCharacters" rows="5"></textarea>
        </label>

        <div class="character-row" :class="{ warning: remainingCharacters <= 20 }">
          <span>{{ messageStatus }}</span>
          <strong>{{ remainingCharacters }}/{{ maxCharacters }}</strong>
        </div>

        <label>
          Sender
          <input v-model.trim="sender" type="text" maxlength="32" />
        </label>

        <label>
          Text size
          <input v-model.number="fontSize" type="range" min="18" max="34" />
        </label>

        <div class="counter">
          <button type="button" @click="addCheer">Add cheer</button>
          <button type="button" class="secondary" @click="resetCheers">Reset</button>
          <span>{{ cheers }} {{ cheers === 1 ? 'cheer' : 'cheers' }}</span>
        </div>
      </form>

      <article class="card-preview" :class="{ 'card-dark': isDarkMode }">
        <div class="card-pattern" aria-hidden="true"></div>
        <p class="recipient">Dear {{ recipient || 'friend' }},</p>
        <p class="message" :style="{ fontSize: `${fontSize}px` }">{{ message || 'Write your message here.' }}</p>
        <p class="cheers" v-if="cheers > 0">+{{ cheers }} cheer{{ cheers === 1 ? '' : 's' }} sent</p>
        <p class="signature">From, {{ sender || 'someone awesome' }}</p>
      </article>
    </section>
  </main>
</template>
