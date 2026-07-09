<script setup>
const roles = [
  {
    title: 'Senior Software Engineer',
    company: 'JiJi Health',
    location: 'Muthaiga Square, Nairobi, Kenya',
    period: 'March 2025 – Present',
    summary:
      'JiJi Health is a software development and consultancy agency that builds and streamlines hospital and medical facility operational systems and applications.',
    bullets: [
      'Building and maintaining an Outpatient Hospital Management Information System that captures patient data from reception through triage, consultation, and discharge in a smooth automated flow.',
      'Building a Blood Management Information System covering donor registration, blood collection, blood typing, banking, reporting, and analytics.',
      'Codebase review, refactoring, and deployment management on DigitalOcean servers.',
      'Participating in ideation, business logic evaluation, system design, feasibility study, and implementation of scalable and maintainable solutions.',
    ],
  },
  {
    title: 'Full-Stack Software Developer',
    company: 'FlexiGiG (formerly Swivel Marketing LTD.)',
    location: 'Upperhill, Nairobi, Kenya',
    period: 'Nov 2022 – Feb 2025',
    summary:
      'FlexiGiG is a SaaS company that pools distributors/clients and freelancers/giggers into a common marketplace of operations and service execution.',
    bullets: [
      'Built the core FlexiGiG application architecture together with API integration for an Android app used by freelancers/giggers, seamlessly handling at least 2,500 requests per day.',
      "Built the Flexi Client Management Application, relaying freelancers'/giggers' daily attendance, field-work performance, earnings, and movement in real time onto well-curated, responsive interfaces.",
      'Actively participated in business logic evaluation, system design, feasibility study, and implementation of scalable and maintainable solutions.',
    ],
  },
  {
    title: 'Software Developer',
    company: 'Salix Data Africa LTD.',
    location: 'Valley Rd, Nairobi, Kenya',
    period: 'Nov 2021 – Nov 2022',
    summary:
      'Salix Data Africa is a software consultancy agency that builds automated workflows eliminating the need for repetitive and routine tasks.',
    bullets: [
      "Built the enterprise's management software using Vue.js and a Filebound backend framework.",
      'Built automation solutions for routine/repetitive jobs using MS Power Automate, MS Power BI, and the UiPath Automation Platform, cutting job delivery time by up to 60x compared to manual handling and filing.',
    ],
  },
]
</script>

<template>
  <section id="experience" class="mx-auto max-w-5xl px-6 py-16 md:py-24">
    <h2 class="text-sm font-medium tracking-wide text-(--color-accent) uppercase">Experience</h2>

    <ol class="mt-8 space-y-12">
      <li
        v-for="role in roles"
        :key="role.company + role.period"
        class="border-l-2 border-(--color-border) pl-6"
      >
        <div class="flex flex-wrap items-baseline justify-between gap-x-4 gap-y-1">
          <h3 class="text-lg font-semibold text-(--color-heading)">
            {{ role.title }} · {{ role.company }}
          </h3>
          <span class="text-sm text-(--color-text-muted)">{{ role.period }}</span>
        </div>
        <p class="text-sm text-(--color-text-muted)">{{ role.location }}</p>

        <p class="mt-3 text-(--color-text)">{{ role.summary }}</p>

        <ul class="mt-4 space-y-2">
          <li
            v-for="bullet in role.bullets"
            :key="bullet"
            class="flex gap-2 text-sm text-(--color-text)"
          >
            <span class="mt-2 h-1 w-1 shrink-0 rounded-full bg-(--color-accent)"></span>
            <span>{{ bullet }}</span>
          </li>
        </ul>
      </li>
    </ol>
  </section>
</template>
