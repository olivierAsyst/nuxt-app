<template>
  <!-- <a href="/">Home</a> -->
  <h1>About</h1>
  <button
    @click="enableLayout()"
    class="shadow-md bg-violet-500/40 p-2 rounded"
  >
    Update layout
  </button>
</template>

<script setup>
definePageMeta({
  layout: false,
});

function enableLayout(params) {
  setPageLayout('custom');
}
</script>
