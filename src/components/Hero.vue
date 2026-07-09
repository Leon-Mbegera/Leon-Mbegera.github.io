<script setup>
const stats = [
  { value: '6+', label: 'Years of Experience' },
  { value: '3', label: 'Companies Shipped Production Systems For' },
  { value: '2', label: 'Healthcare Systems Currently in Production' },
]
</script>

<template>
  <section id="top" class="mx-auto max-w-5xl px-6 pt-20 pb-16 text-center md:pt-28 md:pb-24">
    <p class="text-sm font-medium tracking-wide text-(--color-accent) uppercase">
      Full-Stack Software Engineer
    </p>

    <h1 class="mt-4 text-4xl font-semibold tracking-tight text-(--color-heading) md:text-6xl">
      Building reliable software for<br class="hidden md:block" />
      healthcare and SaaS teams
    </h1>

    <p class="mx-auto mt-6 max-w-2xl text-lg text-(--color-text-muted)">
      I'm Leon, a full-stack engineer based in Nairobi. I build and maintain
      production systems end-to-end — from Rails and Spring Boot APIs to Vue
      and React interfaces — for hospital operations, SaaS, and enterprise
      workflow tools.
    </p>

    <div class="mt-8 flex flex-wrap items-center justify-center gap-4">
      <a
        href="#projects"
        class="rounded-full bg-(--color-accent) px-6 py-3 text-sm font-medium text-white transition-opacity hover:opacity-90"
      >
        View My Work
      </a>
      <a
        href="#contact"
        class="rounded-full border border-(--color-border) px-6 py-3 text-sm font-medium text-(--color-heading) transition-colors hover:bg-(--color-surface)"
      >
        Get in Touch
      </a>
    </div>

    <dl class="mx-auto mt-16 grid max-w-2xl grid-cols-1 gap-6 sm:grid-cols-3">
      <div v-for="stat in stats" :key="stat.label" class="rounded-2xl border border-(--color-border) p-6">
        <dt class="sr-only">{{ stat.label }}</dt>
        <dd class="text-3xl font-semibold text-(--color-heading)">{{ stat.value }}</dd>
        <dd class="mt-1 text-sm text-(--color-text-muted)">{{ stat.label }}</dd>
      </div>
    </dl>
  </section>
</template>
