<script setup>
import {ref} from "vue";

const step3_class = ref('step3_div')
</script>

<template>
  <h2>Step 3 - referencing a variable</h2>
  <div :class="step3_class">This text is red.</div>
</template>

<style>
.step3_div {
  color: red;
}
</style>