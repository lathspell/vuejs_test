<script setup>
import {ref, watch} from 'vue'

// The button really only increases this variable. It does not call any method like fetchData().
// This is done the other way around, a "watcher" is used to react on a change of this variable
// and then calls the function.
const todoId = ref(1)

const todoData = ref(null)

async function fetchData() {
  todoData.value = null
  const res = await fetch(`https://jsonplaceholder.typicode.com/todos/${todoId.value}`)
  todoData.value = await res.json()
}

watch(todoId, () => {
  fetchData()
})

fetchData()
</script>

<template>
  <h2>Step 10 - Watchers</h2>

  <p>Todo id: {{ todoId }}</p>
  <button @click="todoId++" :disabled="!todoData">Fetch next todo</button>

  <p v-if="!todoData">Loading...</p>
  <pre v-else>{{ todoData }}</pre>
</template>