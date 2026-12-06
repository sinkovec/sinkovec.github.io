<template>
  <div>
    <section
      class="pt-24 pb-20 flex flex-wrap items-center justify-between gap-x-16 gap-y-12"
    >
      <div class="flex-[1_1_520px] min-w-0 flex flex-col gap-4">
        <p class="font-mono text-sm text-nord-4">
          <span class="text-nord-9">~/about</span>
          <span class="text-nord-8"> $</span> whoami<span
            class="cursor"
            aria-hidden="true"
          />
        </p>
        <h1
          class="font-mono text-[clamp(36px,8vw,60px)] leading-[1.15] font-bold tracking-tight text-nord-6"
        >
          Brian Sinkovec
        </h1>
        <p class="font-mono text-xl font-medium text-nord-8">
          Software Engineer
        </p>
        <p class="max-w-xl text-lg text-pretty">
          Passionate software engineer from Aachen, Germany, with a strong focus
          on DevOps, automation and cloud-native technologies.
        </p>
        <div class="flex flex-wrap gap-4 mt-4">
          <NuxtLink to="/resume" class="btn-primary">
            View resume<span aria-hidden="true">→</span>
          </NuxtLink>
          <NuxtLink href="#contact" class="btn-secondary">
            Get in touch
          </NuxtLink>
        </div>
      </div>
      <img
        src="/assets/img/bio-photo.png"
        alt="Portrait of Brian Sinkovec"
        class="flex-none h-auto"
        style="width: 280px"
      />
    </section>

    <section aria-labelledby="about">
      <SectionHeading id="about" title="about" />
      <div class="flex flex-wrap items-start justify-between gap-x-16 gap-y-10">
        <div
          class="flex-[999_1_480px] min-w-0 max-w-2xl flex flex-col gap-5 text-[17px] leading-[1.7] text-pretty"
        >
          <p>
            I graduated from
            <NuxtLink to="https://www.rwth-aachen.de">
              RWTH Aachen University
            </NuxtLink>
            in 2023 and obtained my master's degree in computer science with
            honors. Since then I am working as a software engineer with a strong
            focus on DevOps and automation at day, while also developing
            personal side projects and learning about cloud technologies and
            best practices.
          </p>
          <p>
            Besides being a nerd, I like coffee, hiking, and martial arts, among
            other things.
          </p>
        </div>
        <aside
          aria-label="Hobbies"
          class="flex-[0_1_280px] flex flex-col gap-4"
        >
          <p class="font-mono text-xs text-nord-9">// off-duty</p>
          <ul class="grid grid-cols-3 gap-3 text-nord-8">
            <li
              v-for="hobby of hobbies"
              :key="hobby.name"
              class="aspect-square flex flex-col items-center justify-center gap-2 border border-nord-2 rounded-md bg-nord-1 transition hover:border-nord-8"
            >
              <Icon :name="hobby.icon" class="text-3xl" />
              <span
                class="px-1 text-center font-mono text-xs leading-tight text-nord-4"
              >
                {{ hobby.name }}
              </span>
            </li>
          </ul>
        </aside>
      </div>
    </section>

    <section aria-labelledby="focus" class="mt-24">
      <SectionHeading id="focus" title="focus" />
      <ol
        class="grid grid-cols-[repeat(auto-fit,minmax(min(420px,100%),1fr))] gap-x-16 gap-y-10"
      >
        <li
          v-for="(item, index) of focus"
          :key="item.title"
          class="flex gap-5 pt-6 border-t border-nord-2"
        >
          <span
            aria-hidden="true"
            class="font-mono text-sm font-medium leading-[1.9] text-nord-8"
          >
            {{ String(index + 1).padStart(2, '0') }}
          </span>
          <div class="flex flex-col gap-2">
            <h3 class="font-mono text-xl font-bold text-nord-6">
              {{ item.title }}
            </h3>
            <p class="text-pretty">{{ item.text }}</p>
          </div>
        </li>
      </ol>
    </section>

    <section aria-labelledby="contact" class="mt-24">
      <SectionHeading id="contact" title="contact" />
      <p class="mb-8 max-w-2xl text-[17px] leading-[1.7] text-pretty">
        Feel free to contact me. Except you're a bot, then don't.
      </p>
      <div
        class="grid grid-cols-[repeat(auto-fit,minmax(min(280px,100%),1fr))] gap-6"
      >
        <NuxtLink
          v-for="link of links"
          :key="link.label"
          :to="link.url"
          class="group p-6 border border-nord-2 rounded-md bg-nord-1 flex items-center gap-4 no-underline transition hover:border-nord-8"
        >
          <span
            aria-hidden="true"
            class="flex-none size-12 rounded-md bg-nord-0 flex items-center justify-center text-xl text-nord-8"
          >
            <Icon :name="link.icon" />
          </span>
          <span class="flex-1 min-w-0 flex flex-col font-mono">
            <span class="text-xs text-nord-4">{{ link.label }}</span>
            <span class="text-sm text-nord-6 break-words">{{ link.text }}</span>
          </span>
          <span
            aria-hidden="true"
            class="font-mono text-lg text-nord-8 transition group-hover:translate-x-0.5 group-hover:-translate-y-0.5"
          >
            ↗
          </span>
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
const hobbies = [
  { name: 'coffee', icon: 'fa6-solid:mug-hot' },
  { name: 'hiking', icon: 'fa6-solid:person-hiking' },
  { name: 'martial arts', icon: 'fa6-solid:hand-fist' },
]

const focus = [
  {
    title: 'DevSecOps',
    text: 'Most interested in DevOps and security, a.k.a. DevSecOps.',
  },
  {
    title: 'Cloud-native',
    text: 'Developing with Kubernetes, cloud-native tools, and automation.',
  },
  {
    title: 'Always learning',
    text: 'Love to learn new programming languages and paradigms. Proficient with Java and Spring Boot, Python, and some TypeScript. And YAML of course.',
  },
  {
    title: 'Keep it simple',
    text: 'Advocate clean and everything-as-code, and to keep it simple.',
  },
]

const links = [
  {
    label: 'GitHub',
    text: 'github.com/sinkovec',
    url: 'https://www.github.com/sinkovec',
    icon: 'fa6-brands:github',
  },
  {
    label: 'LinkedIn',
    text: 'linkedin.com/in/brian-sinkovec',
    url: 'https://linkedin.com/in/brian-sinkovec-9541b8242',
    icon: 'fa6-brands:linkedin',
  },
  {
    label: 'Email',
    text: 'bsin1807@gmail.com',
    url: 'mailto:bsin1807@gmail.com',
    icon: 'fa6-solid:envelope',
  },
]
</script>
