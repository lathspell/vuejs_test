<script setup>
import {computed, ref} from 'vue'

// give each todo a unique id
let id = 0

const newTodoInputField = ref('')
const todos = ref([
  {id: id++, done: false, text: 'Learn HTML'},
  {id: id++, done: false, text: 'Learn JavaScript'},
  {id: id++, done: false, text: 'Learn Vue'}
])

let hideCompleted = ref(false)

const filteredTodos = computed(() => {
  return hideCompleted.value
      ? todos.value.filter((t) => !t.done)
      : todos.value
})

function addTodo() {
  todos.value.push({id: id++, done: false, text: newTodoInputField.value})
}

function removeTodo(removedId) {
  todos.value = todos.value.filter((it) => {
    return it !== removedId
  })
}
</script>

<template>
  <h2>Step 8 - Computer Properties</h2>

  <form @submit.prevent="addTodo">
    <input v-model="newTodoInputField" required placeholder="new todo">
    <button>Add Todo</button>
  </form>

  <ul>
    <li v-for="todo in filteredTodos" :key="todo.id">
      <input type="checkbox" v-model="todo.done">
      <span :class="{ done: todo.done }">{{ todo.text }}</span>
      <button @click="removeTodo(todo)">X</button>
    </li>
  </ul>
  <button @click="hideCompleted = !hideCompleted">{{ hideCompleted ? 'Show all' : 'Hide completed' }}</button>
</template>


<style>
.done {
  text-decoration: line-through;
}
</style>