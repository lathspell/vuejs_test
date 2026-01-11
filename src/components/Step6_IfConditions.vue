<script setup>
import {ref} from 'vue'

const step6_toggle = ref(true)
</script>

<template>
  <h2>Step 6 - Toggle with v-if</h2>
  <p>
    <button @click="step6_toggle = !step6_toggle">Toggle</button>
    :
    <span v-if="step6_toggle">showing the "if" branch</span>
    <span v-else>showing the "else" branch</span>
  </p>
</template>