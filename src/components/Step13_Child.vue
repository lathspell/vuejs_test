<script setup>
// declare emitted events
const emit = defineEmits(['response'])

// emit with argument
emit('response', 'Hello from child component!')
</script>

<template>

</template>