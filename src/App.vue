<template>
  <main class="page">
    <section class="card">
      <p class="eyebrow">Vue 3 practice</p>
      <h1>Hello {{ msg }}</h1>

      <label class="field" for="message">
        <span>Change the message with `v-model`:</span>
        <input id="message" v-model="msg" type="text" placeholder="Type your text" />
      </label>

      <p class="message">Current `msg` value: {{ msg }}</p>
      <p class="counter">Counter: {{ count }}</p>

      <div class="actions">
        <button type="button" @click="count++">Increase counter</button>
        <button type="button" class="secondary" @click="changeMessage">
          Change `msg` programmatically
        </button>
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref } from 'vue'

const msg = ref('World')
const count = ref(0)


function changeMessage() {
  msg.value = msg.value === 'Vue!' ? 'World' : 'Vue!'
}
</script>
