<script setup>
import {ref} from 'vue'

// give each todo a unique id
let id = 0

const newTodoInputField = ref('')
const todos = ref([
  {id: id++, text: 'Learn HTML'},
  {id: id++, text: 'Learn JavaScript'},
  {id: id++, text: 'Learn Vue'}
])

function addTodo() {
  todos.value.push({id: id++, text: newTodoInputField.value})
}

function removeTodo(removedId) {
  todos.value = todos.value.filter((it) => { return it !== removedId })
}
</script>

<template>
  <h2>Step 7 - Loops</h2>

  <form @submit.prevent="addTodo">
    <input v-model="newTodoInputField" required placeholder="new todo">
    <button>Add Todo</button>
  </form>

  <ul>
    <li v-for="todo in todos" :key="todo.id">
      {{ todo.text }}
      <button @click="removeTodo(todo)">X</button>
    </li>
  </ul>
</template>