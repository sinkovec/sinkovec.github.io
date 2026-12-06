<template>
  <ol>
    <li
      v-for="(item, index) of items"
      :key="index"
      class="group flex flex-wrap gap-x-8"
    >
      <div class="flex-none basis-44 pt-6 pb-3 font-mono">
        <p
          v-if="item.startDate || item.endDate"
          class="text-sm font-medium whitespace-nowrap"
          :class="isCurrent(item) ? 'text-nord-6' : 'text-nord-4'"
        >
          <template v-if="item.startDate">
            <time :datetime="iso(item.startDate)">{{
              short(item.startDate)
            }}</time>
            →
          </template>
          <template v-if="item.endDate">
            <time :datetime="iso(item.endDate)">{{ short(item.endDate) }}</time>
          </template>
          <template v-else
            >now<span class="cursor" aria-hidden="true"
          /></template>
        </p>
        <p v-if="duration(item)" class="mt-1 text-xs text-nord-9">
          // {{ duration(item) }}
        </p>
      </div>
      <div
        class="relative flex-[999_1_480px] min-w-0 border-l-2 border-nord-8 pl-10"
        :class="index < items.length - 1 ? 'pb-6' : ''"
      >
        <span
          aria-hidden="true"
          class="absolute -left-[9px] top-[26px] size-4 rounded-full border-2 border-nord-8 transition"
          :class="
            isCurrent(item)
              ? 'bg-nord-8 shadow-[0_0_0_4px_#2E3440,0_0_0_6px_#88C0D0]'
              : 'bg-nord-0 group-hover:bg-nord-8'
          "
        />
        <article
          class="p-6 border rounded-md flex flex-col gap-5 transition"
          :class="
            isCurrent(item)
              ? 'border-nord-8 bg-nord-1'
              : 'border-transparent group-hover:bg-nord-1 group-hover:border-nord-3'
          "
        >
          <header
            class="flex flex-wrap items-baseline justify-between gap-x-4 gap-y-2"
          >
            <div>
              <h3 class="font-mono text-xl font-bold text-nord-6">
                {{ item.title }}
              </h3>
              <p class="mt-1 text-[15px]">
                <NuxtLink v-if="item.url" :to="item.url">{{
                  item.organisation
                }}</NuxtLink>
                <span v-else>{{ item.organisation }}</span>
              </p>
            </div>
            <span
              v-if="isCurrent(item) && current"
              class="inline-flex items-center gap-2 font-mono text-xs text-nord-14"
            >
              <span aria-hidden="true" class="size-2 rounded-full bg-nord-14" />
              current role
            </span>
          </header>
          <p v-if="item.summary" class="max-w-2xl text-pretty">
            {{ item.summary }}
          </p>
          <ul
            v-if="item.highlights?.length"
            class="max-w-2xl flex flex-col gap-2.5"
          >
            <li
              v-for="(highlight, hIndex) of item.highlights"
              :key="hIndex"
              class="flex gap-3"
            >
              <span aria-hidden="true" class="font-mono text-nord-8">›</span>
              <span>{{ highlight }}</span>
            </li>
          </ul>
          <ul
            v-if="item.tags?.length"
            aria-label="Technologies"
            class="flex flex-wrap gap-2"
          >
            <Chip v-for="tag of item.tags" :key="tag">{{ tag }}</Chip>
          </ul>
        </article>
      </div>
    </li>
  </ol>
</template>

<script lang="ts" setup>
import moment from 'moment'

type TimelineItem = {
  title: string
  organisation: string
  url?: string
  startDate?: Date
  endDate?: Date
  summary?: string
  highlights?: string[]
  tags?: string[]
}

withDefaults(defineProps<{ items: TimelineItem[]; current?: boolean }>(), {
  current: true,
})

const isCurrent = (item: TimelineItem) => !!item.startDate && !item.endDate
const iso = (value: Date) => moment(value).format('YYYY-MM')
const short = (value: Date) => moment(value).format('YYYY-MM')

function duration(item: TimelineItem) {
  if (!item.startDate) return ''
  const months = Math.max(
    1,
    moment(item.endDate ?? undefined).diff(moment(item.startDate), 'months'),
  )
  const years = Math.floor(months / 12)
  const rest = months % 12
  return [
    years && `${years} yr${years > 1 ? 's' : ''}`,
    rest && `${rest} mo${rest > 1 ? 's' : ''}`,
  ]
    .filter(Boolean)
    .join(' ')
}
</script>
