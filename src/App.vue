<template>
  <!-- Cinematic Preloader -->
  <PreLoader @done="onLoaderDone" />

  <!-- Main site (hidden until loader exits) -->
  <div class="app-shell" :class="{ 'app-shell--ready': ready }">
    <!-- Custom Cursor -->
    <div class="cursor-dot" ref="cursorDot"></div>
    <div class="cursor-ring" ref="cursorRing"></div>

    <!-- Navigation -->
    <NavigationBar />

    <!-- Main Scroll Container -->
    <main ref="mainEl">
      <HeroSection />
      <MarqueeStrip variant="gold" />
      <ThreePillars />
      <MarqueeStrip :direction="'right'" variant="dim"
        :items="['Awakening','Discipline','Power','Mastery','The Forge','Ascension','Self Mastery','Legacy']"
      />
      <TransformationSection />
      <MarqueeStrip variant="gold" />
      <EducationHub />
      <EmailCapture />
      <FooterSection />
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Lenis from '@studio-freight/lenis'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

import PreLoader from './components/PreLoader.vue'
import MarqueeStrip from './components/MarqueeStrip.vue'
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
const ready = ref(false)

let lenis = null
let rafId = null

const onLoaderDone = () => {
  ready.value = true

  // Init Lenis after loader is done
  lenis = new Lenis({
    duration: 1.5,
    easing: t => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    smooth: true,
  })

  lenis.on('scroll', ScrollTrigger.update)

  gsap.ticker.add(time => {
    lenis.raf(time * 1000)
  })
  gsap.ticker.lagSmoothing(0)
}

onMounted(() => {
  // Cursor animation
  let mouseX = 0, mouseY = 0
  let dotX = 0, dotY = 0
  let ringX = 0, ringY = 0
  let isHovering = false

  const onMouseMove = (e) => {
    mouseX = e.clientX
    mouseY = e.clientY

    const target = e.target
    isHovering = (target.tagName === 'A' || target.tagName === 'BUTTON' || target.closest('a') || target.closest('button'))
  }

  const animate = () => {
    dotX += (mouseX - dotX) * 0.92
    dotY += (mouseY - dotY) * 0.92
    ringX += (mouseX - ringX) * 0.10
    ringY += (mouseY - ringY) * 0.10

    if (cursorDot.value) {
      cursorDot.value.style.transform = `translate(${dotX - 3}px, ${dotY - 3}px)`
      cursorDot.value.style.opacity = isHovering ? '0' : '1'
    }
    if (cursorRing.value) {
      const scale = isHovering ? 2.2 : 1
      cursorRing.value.style.transform = `translate(${ringX - 20}px, ${ringY - 20}px) scale(${scale})`
      cursorRing.value.style.borderColor = isHovering ? '#d4af37' : 'rgba(212,175,55,0.7)'
    }
    rafId = requestAnimationFrame(animate)
  }

  document.addEventListener('mousemove', onMouseMove)
  animate()
})

onUnmounted(() => {
  if (lenis) lenis.destroy()
  if (rafId) cancelAnimationFrame(rafId)
})
</script>

<style scoped>
.app-shell {
  opacity: 0;
  transition: opacity 0.6s ease 0.2s;
}

.app-shell--ready {
  opacity: 1;
}
</style>
