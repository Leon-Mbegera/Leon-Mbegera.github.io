<script setup>
import NavBar from './components/NavBar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Experience from './components/Experience.vue'
import Projects from './components/Projects.vue'
import Skills from './components/Skills.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="min-h-screen">
    <NavBar />
    <main>
      <Hero />
      <About />
      <Experience />
      <Projects />
      <Skills />
    </main>
    <Footer />
  </div>
</template>
