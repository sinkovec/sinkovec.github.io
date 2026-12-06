<template>
  <div class="flex items-center gap-4 mb-8">
    <h2 :id="id" class="font-mono text-xl font-bold text-nord-6">
      <span aria-hidden="true" class="text-nord-8"># </span>{{ title }}
    </h2>
    <span aria-hidden="true" class="flex-1 h-px bg-nord-2" />
  </div>
</template>

<script lang="ts" setup>
defineProps<{
  title: string
  id?: string
}>()
</script>
