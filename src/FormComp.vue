<script setup>
import { ref } from 'vue'
const emit = defineEmits(['submitForm'])

const picked = ref('')

function handleSubmit() {
  emit('submitForm', picked.value)
}
</script>

<template>
  <form action="" @submit.prevent="handleSubmit">
    <div class="image-container">
      <img src="./images/icon-star.svg" alt="" />
    </div>
    <fieldset>
      <legend class="text-preset-2">How did we do?</legend>
      <p class="text-preset-5-regular">
        Please let us know how we did with your support request. All feedback is appreciated to help
        us improve our offering!
      </p>
      <div class="radio-group">
        <template v-for="n in 5" :key="n">
          <div class="radio">
            <input
              type="radio"
              name="rating"
              :id="n"
              :value="n"
              required
              v-model="picked"
              :aria-label="`Rate ${n} out of 5`"
            />
            <label :for="n" class="text-preset-5-bold">{{ n }}</label>
          </div>
        </template>
      </div>
    </fieldset>
    <button type="submit" class="text-preset-5-bold">SUBMIT</button>
  </form>
</template>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

img {
  width: 0.875rem;
  height: 0.875rem;
}

.image-container {
  width: 2.5rem;
  height: 2.5rem;
  background-color: var(--color-grey-950);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

fieldset {
  border: none;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

legend {
  margin-bottom: 1rem;
}

legend {
  color: var(--color-white);
}

p {
  color: var(--color-grey-500);
}

button {
  padding: 1rem 0;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--color-orange-500);
  border: none;
  border-radius: 1.40625rem;
  transition: all 0.2s ease;
}

button:hover,
button:focus-visible {
  background-color: var(--color-white);
}

.radio-group {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
}

input {
  opacity: 0;
  position: absolute;
}

label {
  padding-top: 2px;
  letter-spacing: 0;
  line-height: 1;
  color: var(--color-grey-500);
  width: 2.5rem;
  height: 2.5rem;
  background-color: var(--color-grey-900);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

label:hover {
  background-color: var(--color-white);
  color: var(--color-grey-900);
  transition: all 0.2s ease;
}

input:focus-visible + label {
  outline: 2px solid white;
  outline-offset: 2px;
  border-radius: 50%;
}

input:checked + label {
  background-color: var(--color-orange-500);
  color: var(--color-grey-900);
}
</style>
