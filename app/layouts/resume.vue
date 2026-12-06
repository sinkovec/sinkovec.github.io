<template>
  <div
    class="backdrop-brightness-200 min-h-screen flex justify-center py-16 print:p-0 print:min-h-0"
  >
    <div
      class="w-a4 h-a4 paper:shadow-2xl paper:rounded-xl overflow-hidden antialiased"
    >
      <slot />
    </div>
  </div>
</template>

<script lang="ts" setup>
useHead({
  meta: [{ name: 'viewport', content: 'width=1024' }],
})
</script>
