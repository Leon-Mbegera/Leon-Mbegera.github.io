<script setup>
const education = [
  {
    school: 'KCA University',
    program: 'B.Sc. Software Engineering',
    period: 'Sep 2018 – Apr 2022',
    location: 'Nairobi, Kenya',
  },
  {
    school: 'Microverse',
    program: 'Full Stack Software Development (Virtual Bootcamp)',
    period: 'Feb 2021 – Feb 2022',
    location: 'San Francisco, United States',
  },
]
</script>

<template>
  <section id="about" class="mx-auto max-w-5xl px-6 py-16 md:py-24">
    <h2 class="text-sm font-medium tracking-wide text-(--color-accent) uppercase">About</h2>

    <div class="mt-4 grid grid-cols-1 gap-12 md:grid-cols-5">
      <p class="text-lg leading-relaxed text-(--color-text) md:col-span-3">
        I'm a full-stack software engineer based in Nairobi with 6+ years of
        experience, proficient in JavaScript, Ruby, Java, and their associated
        frameworks and technologies. I'm adaptable, language-agnostic, and
        adept at quickly mastering new languages or frameworks as needed.
        With a strong work ethic and a keen learning mindset, I thrive in
        collaborative environments, consistently delivering positive impact
        and driving team success.
      </p>

      <div class="md:col-span-2">
        <h3 class="text-sm font-semibold text-(--color-heading)">Education</h3>
        <ul class="mt-4 space-y-5">
          <li v-for="item in education" :key="item.school">
            <p class="font-medium text-(--color-heading)">{{ item.school }}</p>
            <p class="text-sm text-(--color-text-muted)">{{ item.program }}</p>
            <p class="text-sm text-(--color-text-muted)">{{ item.period }} · {{ item.location }}</p>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>
