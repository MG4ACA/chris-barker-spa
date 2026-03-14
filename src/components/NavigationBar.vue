<template>
  <nav class="nav" :class="{ 'nav--scrolled': isScrolled }">
    <a href="#hero" class="nav__logo">
      <span class="nav__logo-text">CBA</span>
      <span class="nav__logo-sub">CHRIS BARKER ACADEMY</span>
    </a>
    <div class="nav__links">
      <a href="#pillars" class="nav__link">Pillars</a>
      <a href="#transformation" class="nav__link">Philosophy</a>
      <a href="#education" class="nav__link">Education</a>
      <a href="#join" class="nav__cta">Join the Elite</a>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)

const onScroll = () => {
  isScrolled.value = window.scrollY > 80
}

onMounted(() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5rem 3rem;
  transition: background 0.5s ease, padding 0.4s ease;
}

.nav--scrolled {
  background: rgba(5, 5, 7, 0.92);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border-subtle);
  padding: 1rem 3rem;
}

.nav__logo {
  display: flex;
  flex-direction: column;
  gap: 0;
  line-height: 1;
  text-decoration: none;
}

.nav__logo-text {
  font-family: var(--font-display);
  font-size: 1.6rem;
  color: var(--gold-pure);
  letter-spacing: 0.15em;
  line-height: 1;
}

.nav__logo-sub {
  font-family: var(--font-body);
  font-size: 0.52rem;
  color: var(--muted);
  letter-spacing: 0.25em;
  text-transform: uppercase;
  font-weight: 400;
}

.nav__links {
  display: flex;
  align-items: center;
  gap: 2.5rem;
}

.nav__link {
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--faded);
  text-decoration: none;
  transition: color 0.3s ease;
  position: relative;
}

.nav__link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--gold-pure);
  transition: width 0.3s ease;
}

.nav__link:hover {
  color: var(--platinum);
}

.nav__link:hover::after {
  width: 100%;
}

.nav__cta {
  font-family: var(--font-body);
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--gold-pure);
  text-decoration: none;
  border: 1px solid var(--border-glow);
  padding: 0.65rem 1.5rem;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.nav__cta::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gold-ghost);
  transform: translateX(-100%);
  transition: transform 0.4s var(--ease-power);
}

.nav__cta:hover::before {
  transform: translateX(0);
}

.nav__cta:hover {
  color: var(--gold-light);
  border-color: var(--gold-pure);
}

@media (max-width: 768px) {
  .nav {
    padding: 1.2rem 1.5rem;
  }
  .nav__links {
    display: none;
  }
}
</style>
