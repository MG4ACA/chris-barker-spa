<template>
  <section class="hero" ref="heroEl">
    <!-- Three.js Canvas -->
    <canvas class="hero__canvas" ref="canvasEl"></canvas>

    <!-- Cursor parallax background layers -->
    <div class="hero__layer hero__layer--1" ref="layer1"></div>
    <div class="hero__layer hero__layer--2" ref="layer2"></div>

    <!-- Content -->
    <div class="hero__content">
      <div class="hero__eyebrow" ref="eyebrowEl">
        <span class="hero__eyebrow-line"></span>
        <span class="hero__eyebrow-text">Chris Barker Academy</span>
        <span class="hero__eyebrow-line"></span>
      </div>

      <h1 class="hero__headline" ref="headlineEl">
        <span class="hero__headline-line clip-reveal">
          <span class="inner">Master the</span>
        </span>
        <span class="hero__headline-line clip-reveal hero__headline-line--gold">
          <span class="inner">Three Pillars</span>
        </span>
        <span class="hero__headline-line clip-reveal">
          <span class="inner">of Power.</span>
        </span>
      </h1>

      <p class="hero__sub" ref="subEl">
        Wealth. Strength. Discipline.<br />
        <span class="text-muted">This is not just education. This is a mindset movement.</span>
      </p>

      <div class="hero__actions" ref="actionsEl">
        <a href="#pillars" class="hero__btn hero__btn--primary">
          Begin the Journey
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
            <path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </a>
        <a href="#join" class="hero__btn hero__btn--ghost">Join the Movement</a>
      </div>

      <!-- Stats row -->
      <div class="hero__stats" ref="statsEl">
        <div class="hero__stat">
          <span class="hero__stat-num">12K+</span>
          <span class="hero__stat-label">Members</span>
        </div>
        <div class="hero__stat-divider"></div>
        <div class="hero__stat">
          <span class="hero__stat-num">3</span>
          <span class="hero__stat-label">Pillars of Mastery</span>
        </div>
        <div class="hero__stat-divider"></div>
        <div class="hero__stat">
          <span class="hero__stat-num">∞</span>
          <span class="hero__stat-label">Growth Potential</span>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="hero__scroll" ref="scrollEl">
      <span class="hero__scroll-text">Scroll to Ascend</span>
      <div class="hero__scroll-line"></div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import * as THREE from 'three'

const heroEl = ref(null)
const canvasEl = ref(null)
const layer1 = ref(null)
const layer2 = ref(null)
const eyebrowEl = ref(null)
const headlineEl = ref(null)
const subEl = ref(null)
const actionsEl = ref(null)
const statsEl = ref(null)
const scrollEl = ref(null)

let renderer, scene, camera, pyramid, wireframePyramid, particles, animFrameId
let mouseX = 0, mouseY = 0
let targetRotX = 0, targetRotY = 0

const initThree = () => {
  const canvas = canvasEl.value
  const w = window.innerWidth
  const h = window.innerHeight

  renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  renderer.setSize(w, h)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setClearColor(0x000000, 0)

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(55, w / h, 0.1, 100)
  camera.position.z = 6

  // — Solid pyramid (low poly gem)
  const geo = new THREE.ConeGeometry(1.6, 2.6, 4, 1)
  const mat = new THREE.MeshPhongMaterial({
    color: 0x0a0a14,
    shininess: 120,
    specular: new THREE.Color(0xd4af37),
    transparent: true,
    opacity: 0.6,
  })
  pyramid = new THREE.Mesh(geo, mat)

  // — Gold wireframe overlay
  const wireMat = new THREE.MeshBasicMaterial({
    color: 0xd4af37,
    wireframe: true,
    transparent: true,
    opacity: 0.25,
  })
  wireframePyramid = new THREE.Mesh(geo, wireMat)

  // — Rotate so tip points up
  pyramid.rotation.x = Math.PI
  wireframePyramid.rotation.x = Math.PI

  scene.add(pyramid)
  scene.add(wireframePyramid)

  // — Ambient + point lights
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.15)
  scene.add(ambientLight)

  const goldLight = new THREE.PointLight(0xd4af37, 2, 15)
  goldLight.position.set(3, 3, 3)
  scene.add(goldLight)

  const blueLight = new THREE.PointLight(0x0040ff, 0.8, 10)
  blueLight.position.set(-3, -2, 2)
  scene.add(blueLight)

  // — Particle field
  const particleGeo = new THREE.BufferGeometry()
  const count = 400
  const positions = new Float32Array(count * 3)
  for (let i = 0; i < count * 3; i++) {
    positions[i] = (Math.random() - 0.5) * 18
  }
  particleGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  const particleMat = new THREE.PointsMaterial({
    color: 0xd4af37,
    size: 0.025,
    transparent: true,
    opacity: 0.4,
  })
  particles = new THREE.Points(particleGeo, particleMat)
  scene.add(particles)

  // — Inner glow ring
  const ringGeo = new THREE.RingGeometry(1.8, 1.85, 64)
  const ringMat = new THREE.MeshBasicMaterial({ color: 0xd4af37, transparent: true, opacity: 0.12, side: THREE.DoubleSide })
  const ring = new THREE.Mesh(ringGeo, ringMat)
  ring.rotation.x = Math.PI / 2.5
  scene.add(ring)

  const animate = () => {
    animFrameId = requestAnimationFrame(animate)
    const t = Date.now() * 0.001

    targetRotX += (mouseY * 0.3 - targetRotX) * 0.04
    targetRotY += (mouseX * 0.3 - targetRotY) * 0.04

    pyramid.rotation.y = targetRotY + t * 0.2
    pyramid.rotation.z = targetRotX * 0.5 + Math.sin(t * 0.5) * 0.04
    wireframePyramid.rotation.y = pyramid.rotation.y
    wireframePyramid.rotation.z = pyramid.rotation.z
    ring.rotation.z = t * 0.1

    particles.rotation.y = t * 0.015
    particles.rotation.x = t * 0.008

    renderer.render(scene, camera)
  }
  animate()
}

const onResize = () => {
  if (!renderer) return
  const w = window.innerWidth
  const h = window.innerHeight
  renderer.setSize(w, h)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

const onMouseMove = (e) => {
  mouseX = (e.clientX / window.innerWidth - 0.5) * 2
  mouseY = (e.clientY / window.innerHeight - 0.5) * 2

  // parallax layers
  if (layer1.value) {
    layer1.value.style.transform = `translate(${mouseX * -18}px, ${mouseY * -14}px)`
  }
  if (layer2.value) {
    layer2.value.style.transform = `translate(${mouseX * -32}px, ${mouseY * -24}px)`
  }
}

onMounted(() => {
  initThree()
  window.addEventListener('resize', onResize)
  window.addEventListener('mousemove', onMouseMove)

  // — GSAP entrance animation
  const tl = gsap.timeline({ delay: 0.3 })

  // fade in canvas
  tl.from(canvasEl.value, { opacity: 0, duration: 2, ease: 'power2.inOut' })

  // eyebrow
  tl.from(eyebrowEl.value, { opacity: 0, y: 20, duration: 0.8, ease: 'power3.out' }, '-=1.2')

  // headline lines stagger
  const inners = headlineEl.value.querySelectorAll('.inner')
  tl.from(inners, {
    y: '110%',
    duration: 1,
    stagger: 0.12,
    ease: 'power4.out',
  }, '-=0.4')

  tl.from(subEl.value, { opacity: 0, y: 30, duration: 0.8, ease: 'power3.out' }, '-=0.4')
  tl.from(actionsEl.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power3.out' }, '-=0.3')
  tl.from(statsEl.value, { opacity: 0, y: 20, duration: 0.6, ease: 'power3.out' }, '-=0.2')
  tl.from(scrollEl.value, { opacity: 0, duration: 0.8 }, '-=0.2')

  // — Scroll parallax on hero
  gsap.to(canvasEl.value, {
    y: -120,
    ease: 'none',
    scrollTrigger: {
      trigger: heroEl.value,
      start: 'top top',
      end: 'bottom top',
      scrub: 1.5,
    }
  })

  gsap.to('.hero__content', {
    y: -80,
    opacity: 0,
    ease: 'none',
    scrollTrigger: {
      trigger: heroEl.value,
      start: 'center top',
      end: 'bottom top',
      scrub: 1,
    }
  })
})

onUnmounted(() => {
  if (animFrameId) cancelAnimationFrame(animFrameId)
  if (renderer) renderer.dispose()
  window.removeEventListener('resize', onResize)
  window.removeEventListener('mousemove', onMouseMove)
})
</script>

<style scoped>
.hero {
  position: relative;
  width: 100%;
  height: 100vh;
  min-height: 700px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: radial-gradient(ellipse 80% 60% at 60% 50%, rgba(212, 175, 55, 0.05) 0%, transparent 70%),
              radial-gradient(ellipse 50% 80% at 15% 40%, rgba(0, 40, 120, 0.08) 0%, transparent 70%),
              var(--abyss);
}

.hero__canvas {
  position: absolute;
  inset: 0;
  width: 100% !important;
  height: 100% !important;
  z-index: 1;
}

.hero__layer {
  position: absolute;
  inset: -10%;
  z-index: 0;
  transition: transform 0.08s linear;
  pointer-events: none;
}

.hero__layer--1 {
  background: radial-gradient(ellipse 400px 400px at 65% 50%, rgba(212, 175, 55, 0.04) 0%, transparent 70%);
}

.hero__layer--2 {
  background: radial-gradient(ellipse 300px 300px at 65% 50%, rgba(0, 30, 100, 0.06) 0%, transparent 70%);
}

.hero__content {
  position: relative;
  z-index: 10;
  text-align: center;
  max-width: 900px;
  padding: 0 2rem;
}

.hero__eyebrow {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.2rem;
  margin-bottom: 2rem;
}

.hero__eyebrow-text {
  font-family: var(--font-body);
  font-size: 0.68rem;
  font-weight: 500;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gold-pure);
}

.hero__eyebrow-line {
  display: block;
  width: 40px;
  height: 1px;
  background: var(--gold-pure);
  opacity: 0.5;
}

.hero__headline {
  font-family: var(--font-display);
  font-size: clamp(4.5rem, 10vw, 9rem);
  line-height: 0.92;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: var(--platinum);
  margin-bottom: 2.5rem;
}

.hero__headline-line {
  display: block;
  overflow: hidden;
}

.hero__headline-line .inner {
  display: block;
}

.hero__headline-line--gold .inner {
  color: var(--gold-pure);
  background: linear-gradient(135deg, var(--gold-light) 0%, var(--gold-pure) 50%, var(--gold-dim) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero__sub {
  font-family: var(--font-serif);
  font-size: clamp(1.1rem, 2vw, 1.3rem);
  color: var(--silver);
  line-height: 1.8;
  margin-bottom: 3rem;
  letter-spacing: 0.04em;
}

.hero__actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  margin-bottom: 4rem;
  flex-wrap: wrap;
}

.hero__btn {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  text-decoration: none;
  padding: 1rem 2rem;
  transition: all 0.35s var(--ease-power);
  position: relative;
  overflow: hidden;
}

.hero__btn--primary {
  background: var(--gold-pure);
  color: var(--void);
}

.hero__btn--primary::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gold-light);
  transform: translateX(-100%);
  transition: transform 0.4s var(--ease-power);
  z-index: 0;
}

.hero__btn--primary:hover::before {
  transform: translateX(0);
}

.hero__btn--primary span,
.hero__btn--primary svg {
  position: relative;
  z-index: 1;
}

.hero__btn--primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 40px rgba(212, 175, 55, 0.35);
}

.hero__btn--ghost {
  color: var(--muted);
  border: 1px solid var(--border-subtle);
}

.hero__btn--ghost:hover {
  color: var(--platinum);
  border-color: var(--border-glow);
}

.hero__stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3rem;
}

.hero__stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
}

.hero__stat-num {
  font-family: var(--font-display);
  font-size: 2rem;
  color: var(--gold-pure);
  letter-spacing: 0.05em;
  line-height: 1;
}

.hero__stat-label {
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.hero__stat-divider {
  width: 1px;
  height: 32px;
  background: var(--border-subtle);
}

.hero__scroll {
  position: absolute;
  bottom: 2.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
  z-index: 10;
}

.hero__scroll-text {
  font-size: 0.6rem;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: var(--muted);
}

.hero__scroll-line {
  width: 1px;
  height: 50px;
  background: linear-gradient(to bottom, var(--gold-pure), transparent);
  animation: scrollPulse 2s ease-in-out infinite;
}

@keyframes scrollPulse {
  0%, 100% { opacity: 0.3; transform: scaleY(1); }
  50% { opacity: 1; transform: scaleY(0.6); }
}

@media (max-width: 768px) {
  .hero__stats {
    gap: 1.5rem;
  }
  .hero__actions {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>
