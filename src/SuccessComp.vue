<script setup>
defineProps(['score'])
</script>

<template>
  <section class="success">
    <img src="./images/illustration-thank-you.svg" alt="" />
    <span class="text-preset-5-regular selected">You selected {{ score }} out of 5</span>
    <div class="message-container">
      <h1 class="thanks text-preset-2" tabindex="3">Thank you!</h1>
      <p class="paragraph text-preset-5-regular">
        We appreciate you taking the time to give a rating. If you ever need more support, don’t
        hesitate to get in touch!
      </p>
    </div>
  </section>
</template>

<style scoped>
section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}
.selected {
  color: var(--color-orange-500);
  background-color: var(--color-grey-900);
  padding: 0.5rem 1rem;
  border-radius: 22.5px;
  width: fit-content;
}

.message-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  text-align: center;
}

.thanks {
  color: var(--color-white);
}

.paragraph {
  color: var(--color-grey-500);
  text-wrap-style: stable;
}
</style>
