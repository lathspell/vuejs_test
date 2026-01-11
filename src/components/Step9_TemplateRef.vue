<script setup>

import {onMounted, ref} from "vue";

const pElementRef = ref(null)

onMounted(
    () => {
      pElementRef.value.textContent = "The textContent property of the p-Element was changed set mount-time!"
    }
)
</script>

<template>
  <h2>Step 9 - Template Ref</h2>

  <p ref="pElementRef">Hello</p>
</template>
