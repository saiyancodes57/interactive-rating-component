<script setup>
import { ref } from 'vue'
import FormComp from './FormComp.vue'
import SuccessComp from './SuccessComp.vue'

const submitted = ref(false)
const selectedScore = ref(null)

function updateSubmitted(picked) {
  submitted.value = true
  selectedScore.value = picked
}
</script>

<template>
  <main class="rating-component" aria-live="polite">
    <FormComp v-if="!submitted" @submit-form="updateSubmitted" />
    <SuccessComp v-else :score="selectedScore" />
  </main>
</template>

<style scoped>
main {
  background: var(--gradient-1);
  padding: 1.5rem;
  /* Use a percentage for the base width and max-width for the limit */
  width: 90%;
  max-width: 20.4375rem;
  border-radius: 1.875rem;
}
</style>
