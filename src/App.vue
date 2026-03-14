<template>
  <!-- Custom Cursor -->
  <div class="cursor-dot" ref="cursorDot"></div>
  <div class="cursor-ring" ref="cursorRing"></div>

  <!-- Navigation -->
  <NavigationBar />

  <!-- Main Scroll Container -->
  <main ref="mainEl">
    <HeroSection />
    <ThreePillars />
    <TransformationSection />
    <EducationHub />
    <EmailCapture />
    <FooterSection />
  </main>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Lenis from '@studio-freight/lenis'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

import NavigationBar from './components/NavigationBar.vue'
import HeroSection from './components/HeroSection.vue'
import ThreePillars from './components/ThreePillars.vue'
import TransformationSection from './components/TransformationSection.vue'
import EducationHub from './components/EducationHub.vue'
import EmailCapture from './components/EmailCapture.vue'
import FooterSection from './components/FooterSection.vue'

gsap.registerPlugin(ScrollTrigger)

const cursorDot = ref(null)
const cursorRing = ref(null)
const mainEl = ref(null)

let lenis = null
let rafId = null

onMounted(() => {
  // — Lenis smooth scroll
  lenis = new Lenis({
    duration: 1.4,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    direction: 'vertical',
    smooth: true,
  })

  lenis.on('scroll', ScrollTrigger.update)

  gsap.ticker.add((time) => {
    lenis.raf(time * 1000)
  })
  gsap.ticker.lagSmoothing(0)

  // — Custom cursor
  let mouseX = 0
  let mouseY = 0
  let dotX = 0
  let dotY = 0
  let ringX = 0
  let ringY = 0

  const onMouseMove = (e) => {
    mouseX = e.clientX
    mouseY = e.clientY
  }

  const animateCursor = () => {
    dotX += (mouseX - dotX) * 0.9
    dotY += (mouseY - dotY) * 0.9
    ringX += (mouseX - ringX) * 0.12
    ringY += (mouseY - ringY) * 0.12

    if (cursorDot.value) {
      cursorDot.value.style.transform = `translate(${dotX - 3}px, ${dotY - 3}px)`
    }
    if (cursorRing.value) {
      cursorRing.value.style.transform = `translate(${ringX - 20}px, ${ringY - 20}px)`
    }
    rafId = requestAnimationFrame(animateCursor)
  }

  document.addEventListener('mousemove', onMouseMove)
  animateCursor()
})

onUnmounted(() => {
  if (lenis) lenis.destroy()
  if (rafId) cancelAnimationFrame(rafId)
})
</script>

<style scoped>
main {
  position: relative;
}
</style>
