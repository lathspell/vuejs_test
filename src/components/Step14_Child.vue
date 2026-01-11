<script setup>

</script>

<template>
  Child component's slot data:
  <p class="slot">
    <slot/>
  </p>
</template>

<style scoped>
.slot {
  background-color: aqua;
}
</style>
