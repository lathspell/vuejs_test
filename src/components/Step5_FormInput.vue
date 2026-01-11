<script setup>
import {capitalize, ref} from 'vue'

const step5a_text = ref('')

function step5a_on_input(s) {
  // a v-on handler receives the native DOM event as the argument
  step5_text.value = capitalize(s.target.value)
}

const step5b_text = ref('')
</script>

<template>
  <h2>Step 5a - form input action</h2>
  <p>
    The input will automatically be capitalized:
    <input :value="step5a_text" @input="step5a_on_input" placeholder="Type here"><br/>
    Additionally it can be shown anywhere as it was stored in a variable: {{ step5a_text }}
  </p>

  <h2>Step 5b - Simplified form input actions</h2>
  <p>
    The input will automatically be capitalized.
    <input v-model="step5b_text" placeholder="Type here"><br/>
    The above input is now shown using the variable: {{ step5b_text }}
  </p>
</template>