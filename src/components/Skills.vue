<script setup>
const categories = [
  {
    label: 'Languages',
    items: ['JavaScript', 'Ruby', 'Java', 'SQL (PostgreSQL, MySQL)', 'HTML/CSS'],
  },
  {
    label: 'Frameworks',
    items: ['Vue.js', 'React.js', 'Ruby on Rails', 'Spring Boot', 'TailwindCSS', 'Bootstrap', 'Bulma'],
  },
  {
    label: 'Developer Tools',
    items: ['Git', 'GitHub', 'GitLab', 'Google Cloud Platform', 'VS Code', 'IntelliJ'],
  },
  {
    label: 'Libraries',
    items: ['Firebase', 'Material UI'],
  },
]
</script>

<template>
  <section id="skills" class="mx-auto max-w-5xl px-6 py-16 md:py-24">
    <h2 class="text-sm font-medium tracking-wide text-(--color-accent) uppercase">Skills</h2>

    <div class="mt-8 grid grid-cols-1 gap-8 sm:grid-cols-2">
      <div v-for="category in categories" :key="category.label">
        <h3 class="text-sm font-semibold text-(--color-heading)">{{ category.label }}</h3>
        <div class="mt-3 flex flex-wrap gap-2">
          <span
            v-for="item in category.items"
            :key="item"
            class="rounded-full bg-(--color-surface) px-3 py-1 text-sm text-(--color-text) ring-1 ring-(--color-border)"
          >
            {{ item }}
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
