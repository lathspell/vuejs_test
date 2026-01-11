<script setup>

// We define a component argument called "name" of type String.
// It can be called either via `<Step12_Props name="Tim"/>` to pass a literal or with `:name="nameVar"` with a variable.
// defineProps() is a compile-time macro and doesn't need to be imported
const props = defineProps({
  name: String
})

</script>

<template>
  <h2>Step 12 - Props</h2>

  <p>Hello {{ name }}</p>
</template>