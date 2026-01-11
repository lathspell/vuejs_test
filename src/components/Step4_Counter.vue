<script setup>
import {ref} from 'vue'

const step4_count = ref(0)

function step4_increment() {
  step4_count.value++
}
</script>

<template>
  <h2>Step 4 - counter</h2>
  <button @click="step4_increment()">Count is: {{ step4_count }}</button>
</template>