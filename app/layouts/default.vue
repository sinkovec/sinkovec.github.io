<template>
  <div class="min-h-dvh flex flex-col">
    <AppHeader />
    <main class="grow">
      <div class="mx-auto w-full max-w-6xl px-8">
        <slot />
      </div>
    </main>
    <AppFooter />
  </div>
</template>

<script lang="ts" setup>
useHead({
  meta: [{ name: 'viewport', content: 'width=device-width, initial-scale=1' }],
})
</script>
