<script setup>
import { ref, onMounted } from 'vue'

const links = [
  { href: '#about', label: 'About' },
  { href: '#experience', label: 'Experience' },
  { href: '#projects', label: 'Projects' },
  { href: '#skills', label: 'Skills' },
]

const open = ref(false)
const isDark = ref(false)

onMounted(() => {
  const stored = document.documentElement.dataset.theme
  isDark.value = stored ? stored === 'dark' : window.matchMedia('(prefers-color-scheme: dark)').matches
})

function toggleTheme() {
  isDark.value = !isDark.value
  const theme = isDark.value ? 'dark' : 'light'
  document.documentElement.dataset.theme = theme
  localStorage.setItem('theme', theme)
}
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

      <div class="hidden items-center gap-3 md:flex">
        <button
          class="rounded-full border border-(--color-border) p-2 text-(--color-heading) transition-colors hover:bg-(--color-surface)"
          :aria-label="isDark ? 'Switch to light theme' : 'Switch to dark theme'"
          @click="toggleTheme"
        >
          <svg v-if="isDark" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="4" />
            <path stroke-linecap="round" d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41" />
          </svg>
          <svg v-else width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z" />
          </svg>
        </button>

        <a
          href="#contact"
          class="rounded-full bg-(--color-accent) px-4 py-2 text-sm font-medium text-white transition-opacity hover:opacity-90"
        >
          Get in Touch
        </a>
      </div>

      <div class="flex items-center gap-2 md:hidden">
        <button
          class="rounded-full border border-(--color-border) p-2 text-(--color-heading)"
          :aria-label="isDark ? 'Switch to light theme' : 'Switch to dark theme'"
          @click="toggleTheme"
        >
          <svg v-if="isDark" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="4" />
            <path stroke-linecap="round" d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41" />
          </svg>
          <svg v-else width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z" />
          </svg>
        </button>

        <button
          class="text-(--color-heading)"
          aria-label="Toggle menu"
          @click="open = !open"
        >
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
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
