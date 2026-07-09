<script setup>
const projects = [
  {
    name: 'Outpatient Hospital Management Information System',
    company: 'JiJi Health',
    description:
      'An Outpatient HMIS that manages the full patient journey — from reception and triage through consultation, lab/radiology, pharmacy, and billing — giving hospitals and medical facilities a smooth, automated clinical workflow.',
    tags: ['Ruby on Rails', 'Vue.js', 'PostgreSQL', 'Sidekiq'],
    url: 'https://hmis.jiji.health/',
  },
  {
    name: 'Blood Management Information System',
    company: 'JiJi Health',
    description:
      'A Blood Management Information System covering donor registration, blood collection, blood type sampling, and banking, with reporting and analytics that give blood banks accurate visibility into inventory and donor data.',
    tags: ['Ruby on Rails', 'Vue.js', 'PostgreSQL'],
    url: 'https://damusasa.jiji.health/',
  },
  {
    name: 'FlexiGiG',
    company: 'FlexiGiG (formerly Swivel Marketing LTD.)',
    description:
      'On-demand workforce platform connecting clients with verified, trained workers. Built the web interface and mobile APIs enabling real-time job notifications and location tracking.',
    tags: ['Ruby on Rails', 'REST APIs', 'Mobile Backend'],
    url: 'https://flexigig-v1.onrender.com/admin_users/sign_in',
  },
]
</script>

<template>
  <section id="projects" class="mx-auto max-w-5xl px-6 py-16 md:py-24">
    <h2 class="text-sm font-medium tracking-wide text-(--color-accent) uppercase">Projects</h2>

    <div class="mt-8 grid grid-cols-1 gap-6 md:grid-cols-2">
      <article
        v-for="project in projects"
        :key="project.name"
        class="flex flex-col rounded-2xl border border-(--color-border) bg-(--color-surface) p-6"
      >
        <h3 class="text-lg font-semibold text-(--color-heading)">{{ project.name }}</h3>
        <p class="mt-1 text-sm text-(--color-text-muted)">{{ project.company }}</p>

        <p class="mt-4 flex-1 text-sm text-(--color-text)">{{ project.description }}</p>

        <div class="mt-4 flex flex-wrap gap-2">
          <span
            v-for="tag in project.tags"
            :key="tag"
            class="rounded-full bg-(--color-accent-soft) px-3 py-1 text-xs font-medium text-(--color-accent)"
          >
            {{ tag }}
          </span>
        </div>

        <a
          :href="project.url"
          target="_blank"
          rel="noopener noreferrer"
          class="mt-6 inline-flex w-fit items-center gap-1 text-sm font-medium text-(--color-accent) hover:underline"
        >
          Visit Site
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H9M17 7v8" />
          </svg>
        </a>
      </article>
    </div>
  </section>
</template>
