<script setup>
const links = [
  { label: 'Email', href: 'mailto:mbegeraleon89@gmail.com' },
  { label: 'LinkedIn', href: 'https://linkedin.com/in/leonmbegera/' },
  { label: 'GitHub', href: 'https://github.com/Leon-Mbegera' },
]
</script>

<template>
  <footer id="contact" class="border-t border-(--color-border)">
    <div class="mx-auto max-w-5xl px-6 py-16 text-center md:py-24">
      <h2 class="text-sm font-medium tracking-wide text-(--color-accent) uppercase">Contact</h2>
      <p class="mt-4 text-3xl font-semibold text-(--color-heading) md:text-4xl">
        Let's build something reliable together.
      </p>
      <p class="mt-4 text-(--color-text-muted)">
        Open to full-stack engineering roles and collaborations. Based in Nairobi, Kenya.
      </p>

      <div class="mt-8 flex flex-wrap items-center justify-center gap-4">
        <a
          v-for="link in links"
          :key="link.label"
          :href="link.href"
          target="_blank"
          rel="noopener noreferrer"
          class="rounded-full border border-(--color-border) px-5 py-2 text-sm font-medium text-(--color-heading) transition-colors hover:bg-(--color-surface)"
        >
          {{ link.label }}
        </a>
      </div>

      <p class="mt-16 text-xs text-(--color-text-muted)">
        +254 727 361 327 · Nairobi, Kenya
      </p>
      <p class="mt-2 text-xs text-(--color-text-muted)">
        © {{ new Date().getFullYear() }} Leon Mbegera Kabati
      </p>
    </div>
  </footer>
</template>
