<template>
  <section class="flex flex-col">
    <ResumeSectionTitle
      :title="title"
      class="bg-primary text-neutral-50 px-4"
    />
    <div
      class="flex flex-col px-4 pt-2 pb-3 gap-2.5 text-[11.5px] leading-snug"
    >
      <div v-for="(item, index) in items" :key="index" class="flex flex-col">
        <div v-for="(role, roleIndex) in item.roles" :key="roleIndex">
          <div class="flex justify-between">
            <span class="font-bold">{{ role.name }}</span>
            <div
              v-if="role.startDate || role.endDate"
              class="flex self-center gap-0.5 italic text-gray-400"
            >
              <span v-if="role.startDate">
                {{ formatDate(role.startDate) }}
              </span>
              <span v-if="role.startDate">-</span>
              <span v-if="role.endDate">
                {{ formatDate(role.endDate) }}
              </span>
              <span v-else>Present</span>
            </div>
          </div>
        </div>
        <div>
          <NuxtLink
            :to="item.organisation.url"
            class="text-gray-400 hover:text-gray-400 decoration-current"
          >
            <span class="italic">{{ item.organisation.name }}</span>
          </NuxtLink>
        </div>
        <span>{{ item.summary }}</span>
        <div class="flex flex-col">
          <div
            v-for="(highlight, hightlightIndex) in item.highlights"
            :key="hightlightIndex"
            class="flex gap-1"
          >
            <span class="translate-y-0.5">
              <Icon name="fa6-solid:angle-right" />
            </span>
            {{ highlight }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
import moment from 'moment'

type Role = {
  name: string
  startDate?: Date
  endDate?: Date
}

type Organisation = {
  name: string
  url: string
}

type ExperienceItem = {
  roles: Role[]
  organisation: Organisation
  summary: string
  highlights: string[]
  tags: string[]
}

defineProps<{
  title: string
  items: ExperienceItem[]
}>()

function formatDate(value: Date) {
  return moment(value).format('MMM yyyy')
}
</script>

<style></style>
