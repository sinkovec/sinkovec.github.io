<template>
  <ul class="items-center gap-8 font-mono text-sm">
    <li v-for="nav of navigation" :key="nav.title">
      <NuxtLink
        :to="nav.path"
        class="inline-flex items-center min-h-11 text-nord-4 no-underline hover:text-nord-6"
        active-class="!text-nord-8 shadow-[inset_0_-2px_0_#88C0D0]"
      >
        <span>{{ nav.title }}</span>
      </NuxtLink>
    </li>
  </ul>
</template>

<script lang="ts" setup>
type NavigationItem = {
  title: string
  path: string
}

const navigation: NavigationItem[] = [
  {
    title: 'about',
    path: '/',
  },
  {
    title: 'blog',
    path: '/blog',
  },
  {
    title: 'resume',
    path: '/resume',
  },
]
</script>
