<script setup>
import { ref } from 'vue'
import Step13_ChildComp from './Step13_Child.vue'

// This is the variable we use in our template.
// When calling the child component, we pass a Lambda that updates this variable with whatever the child emits.
const childMsg = ref('No child msg yet')
</script>

<template>
  <h2>Step 13 - Emits</h2>

  <Step13_ChildComp @response="(it) => childMsg = it"/>
  <p>{{ childMsg }}</p>
</template>