<template>
  <div>
    <section
      class="pt-24 pb-20 flex flex-wrap items-end justify-between gap-x-16 gap-y-10"
    >
      <div class="flex-[1_1_520px] min-w-0 flex flex-col gap-4">
        <p class="font-mono text-sm text-nord-4">
          <span class="text-nord-9">~/resume</span>
          <span class="text-nord-8"> $</span> cat career.log<span
            class="cursor"
            aria-hidden="true"
          />
        </p>
        <h1
          class="font-mono text-[44px] leading-[1.15] font-bold tracking-tight text-nord-6"
        >
          Career path
        </h1>
        <p class="max-w-xl text-lg text-pretty">
          {{ data.basics.label }} with a focus on DevOps and automation. Most
          recent role first.
        </p>
      </div>
      <NuxtLink to="/resume/print" class="btn-primary">
        <Icon name="fa6-solid:print" />Download A4 / Print
      </NuxtLink>
    </section>

    <section aria-labelledby="experience">
      <SectionHeading id="experience" title="experience" />
      <ResumeTimeline :items="work" />
    </section>

    <section aria-labelledby="education" class="mt-24">
      <SectionHeading id="education" title="education" />
      <ResumeTimeline :items="education" />
    </section>

    <section aria-labelledby="projects" class="mt-24">
      <SectionHeading id="projects" title="projects" />
      <ResumeTimeline :items="projects" />
    </section>

    <section aria-labelledby="skills" class="mt-24">
      <SectionHeading id="skills" title="skills" />
      <div class="flex flex-wrap gap-x-12 gap-y-10">
        <div
          v-for="group of data.skills"
          :key="group.category"
          class="flex-[2_1_280px] min-w-0 flex flex-col gap-4"
        >
          <h3
            class="flex items-center gap-2.5 font-mono text-[15px] font-bold text-nord-6"
          >
            <Icon :name="group.icon" class="text-xl text-nord-8" />
            {{ group.category }}
          </h3>
          <ul class="flex flex-wrap gap-2">
            <Chip v-for="tag of group.tags" :key="tag">{{ tag }}</Chip>
          </ul>
        </div>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import data from '~~/data/resume.yaml'

const work = data.work.map((item: any) => ({
  title: item.positions.map((p: any) => p.name).join(' / '),
  organisation: item.company,
  url: item.url,
  startDate: item.positions.at(-1)?.startDate,
  endDate: item.positions[0]?.endDate,
  summary: item.summary,
  highlights: item.highlights,
  tags: item.tags,
}))

const education = data.education.map((item: any) => ({
  title: `${item.area}, ${item.degree}`,
  organisation: item.institution,
  url: item.url,
  startDate: item.startDate,
  endDate: item.endDate,
  highlights:
    item.highlights ??
    [
      item.score && `Score: ${item.score}`,
      item.thesis && `Thesis: ${item.thesis}`,
    ].filter(Boolean),
  tags: item.courses,
}))

const projects = data.projects.map((item: any) => ({
  title: item.title,
  organisation: item.repo,
  url: `${item.url}/${item.repo}`,
  summary: item.summary,
  highlights: item.highlights,
  tags: item.tags,
}))
</script>
