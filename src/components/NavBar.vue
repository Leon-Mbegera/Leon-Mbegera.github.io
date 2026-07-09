<script setup>
import { ref } from 'vue'

const links = [
  { href: '#about', label: 'About' },
  { href: '#experience', label: 'Experience' },
  { href: '#projects', label: 'Projects' },
  { href: '#skills', label: 'Skills' },
]

const open = ref(false)
</script>

<template>
  <header
    class="sticky top-0 z-50 border-b border-(--color-border) bg-(--color-bg)/80 backdrop-blur"
  >
    <nav class="mx-auto flex max-w-5xl items-center justify-between px-6 py-4">
      <a href="#top" class="font-semibold text-(--color-heading)">LM</a>

      <ul class="hidden items-center gap-8 md:flex">
        <li v-for="link in links" :key="link.href">
          <a
            :href="link.href"
            class="text-sm text-(--color-text-muted) transition-colors hover:text-(--color-heading)"
          >
            {{ link.label }}
          </a>
        </li>
      </ul>

      <a
        href="#contact"
        class="hidden rounded-full bg-(--color-accent) px-4 py-2 text-sm font-medium text-white transition-opacity hover:opacity-90 md:inline-block"
      >
        Get in Touch
      </a>

      <button
        class="text-(--color-heading) md:hidden"
        aria-label="Toggle menu"
        @click="open = !open"
      >
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      </button>
    </nav>

    <ul v-if="open" class="flex flex-col gap-4 border-t border-(--color-border) px-6 py-4 md:hidden">
      <li v-for="link in links" :key="link.href">
        <a :href="link.href" class="text-sm text-(--color-text-muted)" @click="open = false">
          {{ link.label }}
        </a>
      </li>
      <li>
        <a href="#contact" class="text-sm font-medium text-(--color-accent)" @click="open = false">
          Get in Touch
        </a>
      </li>
    </ul>
  </header>
</template>
