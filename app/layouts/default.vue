<template>
  <div class="flex gap-2">
    <NuxtLink to="/about">A propos</NuxtLink>
    <br />
    <NuxtLink to="/notes">Notes</NuxtLink>
    <br />
    <NuxtLink :to="`/notes/${randomNumber()}`">Notes by id</NuxtLink>
  </div>
  <slot />
</template>

<script setup>
const randomNumber = () => {
  return Math.floor(Math.random() * 100) + 1;
};
</script>
