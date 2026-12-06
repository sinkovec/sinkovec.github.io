<template>
  <footer class="mt-24 border-t border-nord-2">
    <div
      class="mx-auto max-w-6xl px-8 py-7 flex flex-wrap items-center justify-between gap-x-8 gap-y-3 font-mono text-sm"
    >
      <p class="text-nord-4">© {{ new Date().getFullYear() }} Brian Sinkovec</p>
      <nav aria-label="Elsewhere">
        <ul class="flex items-center gap-6">
          <li v-for="item of socialItems" :key="item.name">
            <NuxtLink :to="item.link" class="inline-flex items-center min-h-11">
              {{ item.name }}
            </NuxtLink>
          </li>
        </ul>
      </nav>
    </div>
  </footer>
</template>

<script lang="ts" setup>
const socialItems = [
  { name: 'github', link: 'https://www.github.com/sinkovec' },
  {
    name: 'linkedin',
    link: 'https://linkedin.com/in/brian-sinkovec-9541b8242',
  },
  { name: 'xing', link: 'https://xing.com/profile/Brian_Sinkovec' },
  { name: 'email', link: 'mailto:bsin1807@gmail.com' },
]
</script>
