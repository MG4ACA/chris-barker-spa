<template>
  <section id="hero" class="hero" ref="heroEl">
    <!-- Three.js Canvas -->
    <canvas class="hero__canvas" ref="canvasEl"></canvas>

    <!-- Subtle vignette -->
    <div class="hero__vignette"></div>

    <!-- Horizontal rule —top accent -->
    <div class="hero__top-bar">
      <span class="hero__top-tag">Est. {{ year }} · Premium Academy</span>
      <span class="hero__top-tag">Scroll to Ascend ↓</span>
    </div>

    <!-- LEFT SIDE: manifesto text -->
    <div class="hero__left" ref="leftEl">
      <div class="hero__eyebrow" ref="eyebrowEl">
        <span class="hero__eyebrow-line"></span>
        <span>Chris Barker Academy</span>
      </div>

      <h1 class="hero__headline" ref="headlineEl">
        <span class="hero__line clip-reveal"><span class="inner">Master</span></span>
        <span class="hero__line hero__line--indent clip-reveal"><span class="inner hero__line--outline">the Three</span></span>
        <span class="hero__line clip-reveal"><span class="inner">Pillars.</span></span>
      </h1>

      <div class="hero__actions" ref="actionsEl">
        <a href="#pillars" class="hero__btn hero__btn--primary magnetic" data-magnetic>
          <span class="hero__btn-bg"></span>
          <span class="hero__btn-label">Begin the Journey</span>
          <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
            <path d="M2 7h10M8 3l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </a>
        <a href="#join" class="hero__btn hero__btn--ghost">Join the Movement</a>
      </div>
    </div>

    <!-- RIGHT SIDE: floating stats + sub copy -->
    <div class="hero__right" ref="rightEl">
      <div class="hero__pillar-tags" ref="tagsEl">
        <div class="hero__pillar-tag" v-for="(p, i) in pillars" :key="p.label" :ref="el => tagRefs[i] = el">
          <span class="hero__pillar-num">{{ p.num }}</span>
          <span class="hero__pillar-label">{{ p.label }}</span>
          <div class="hero__pillar-bar" :style="{ background: p.color }"></div>
        </div>
      </div>

      <p class="hero__sub" ref="subEl">
        This is not just education.<br />
        This is a mindset movement built on<br />
        <em>discipline, power, and purpose.</em>
      </p>

      <div class="hero__stats" ref="statsEl">
        <div class="hero__stat" v-for="s in stats" :key="s.n">
          <span class="hero__stat-n">{{ s.n }}</span>
          <span class="hero__stat-l">{{ s.l }}</span>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="hero__scroll-hint" ref="scrollHintEl">
      <div class="hero__scroll-track">
        <div class="hero__scroll-thumb"></div>
      </div>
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
const leftEl = ref(null)
const rightEl = ref(null)
const eyebrowEl = ref(null)
const headlineEl = ref(null)
const actionsEl = ref(null)
const tagsEl = ref(null)
const tagRefs = ref([])
const subEl = ref(null)
const statsEl = ref(null)
const scrollHintEl = ref(null)

const year = new Date().getFullYear()

const pillars = [
  { num: '01', label: 'Build Wealth',      color: 'linear-gradient(90deg,#d4af37,#f0d060)' },
  { num: '02', label: 'Build Strength',    color: 'linear-gradient(90deg,#c0c0d0,#e8e8f0)' },
  { num: '03', label: 'Build Discipline',  color: 'linear-gradient(90deg,#7070ff,#a0a0ff)' },
]

const stats = [
  { n: '12K+', l: 'Active Members' },
  { n: '48',   l: 'Expert Modules' },
  { n: '3',    l: 'Life Pillars' },
]

let renderer, scene, camera, pyramid, wireframePyramid, particles, particleGeo
let animFrameId
let mouseX = 0, mouseY = 0
let targetRotX = 0, targetRotY = 0

const initThree = () => {
  const canvas = canvasEl.value
  const w = window.innerWidth
  const h = window.innerHeight

  renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  renderer.setSize(w, h)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(50, w / h, 0.1, 100)
  camera.position.set(0.5, 0.2, 7)

  // Main pyramid
  const geo = new THREE.ConeGeometry(1.8, 3, 4, 1)

  const mat = new THREE.MeshPhysicalMaterial({
    color: 0x060610,
    metalness: 0.4,
    roughness: 0.1,
    transparent: true,
    opacity: 0.75,
    envMapIntensity: 1,
  })
  pyramid = new THREE.Mesh(geo, mat)

  const wireMat = new THREE.MeshBasicMaterial({
    color: 0xd4af37,
    wireframe: true,
    transparent: true,
    opacity: 0.18,
  })
  wireframePyramid = new THREE.Mesh(geo, wireMat)

  pyramid.rotation.x = Math.PI
  wireframePyramid.rotation.x = Math.PI

  scene.add(pyramid)
  scene.add(wireframePyramid)

  // Additional edge pyramid — larger, very faint
  const outerGeo = new THREE.ConeGeometry(2.4, 4.2, 4, 1)
  const outerMat = new THREE.MeshBasicMaterial({
    color: 0xd4af37, wireframe: true, transparent: true, opacity: 0.055
  })
  const outerPyramid = new THREE.Mesh(outerGeo, outerMat)
  outerPyramid.rotation.x = Math.PI
  scene.add(outerPyramid)

  // Gold glowing ring
  const ringGeo = new THREE.TorusGeometry(2.2, 0.006, 2, 80)
  const ringMat = new THREE.MeshBasicMaterial({ color: 0xd4af37, transparent: true, opacity: 0.35 })
  const ring = new THREE.Mesh(ringGeo, ringMat)
  ring.rotation.x = Math.PI / 2.4
  scene.add(ring)

  // Second ring
  const ring2Geo = new THREE.TorusGeometry(1.55, 0.004, 2, 80)
  const ring2Mat = new THREE.MeshBasicMaterial({ color: 0x8080ff, transparent: true, opacity: 0.18 })
  const ring2 = new THREE.Mesh(ring2Geo, ring2Mat)
  ring2.rotation.x = Math.PI / 2.4
  ring2.rotation.z = 0.5
  scene.add(ring2)

  // Particles
  const count = 700
  const positions = new Float32Array(count * 3)
  const colors = new Float32Array(count * 3)
  for (let i = 0; i < count; i++) {
    const r = 4 + Math.random() * 8
    const theta = Math.random() * Math.PI * 2
    const phi = Math.acos(2 * Math.random() - 1)
    positions[i * 3]     = r * Math.sin(phi) * Math.cos(theta)
    positions[i * 3 + 1] = r * Math.sin(phi) * Math.sin(theta)
    positions[i * 3 + 2] = r * Math.cos(phi)
    const gold = Math.random() > 0.4
    colors[i * 3]     = gold ? 0.83 : 0.43
    colors[i * 3 + 1] = gold ? 0.69 : 0.43
    colors[i * 3 + 2] = gold ? 0.22 : 1.0
  }
  particleGeo = new THREE.BufferGeometry()
  particleGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  particleGeo.setAttribute('color', new THREE.BufferAttribute(colors, 3))
  const particleMat = new THREE.PointsMaterial({ vertexColors: true, size: 0.022, transparent: true, opacity: 0.5 })
  particles = new THREE.Points(particleGeo, particleMat)
  scene.add(particles)

  // Lights
  scene.add(new THREE.AmbientLight(0xffffff, 0.1))

  const goldPt = new THREE.PointLight(0xd4af37, 3.5, 20)
  goldPt.position.set(4, 4, 4)
  scene.add(goldPt)

  const bluePt = new THREE.PointLight(0x3040ff, 1.5, 15)
  bluePt.position.set(-4, -3, 3)
  scene.add(bluePt)

  const whitePt = new THREE.PointLight(0xffffff, 0.8, 10)
  whitePt.position.set(0, 6, 2)
  scene.add(whitePt)

  let t0 = Date.now()
  let outerRot = 0

  const tick = () => {
    animFrameId = requestAnimationFrame(tick)
    const elapsed = (Date.now() - t0) * 0.001

    targetRotX += (mouseY * 0.25 - targetRotX) * 0.03
    targetRotY += (mouseX * 0.25 - targetRotY) * 0.03

    const baseRotY = elapsed * 0.18
    pyramid.rotation.y = baseRotY + targetRotY
    pyramid.rotation.z = targetRotX * 0.4 + Math.sin(elapsed * 0.6) * 0.03
    wireframePyramid.rotation.y = pyramid.rotation.y
    wireframePyramid.rotation.z = pyramid.rotation.z
    outerPyramid.rotation.y = -baseRotY * 0.4 + targetRotY * 0.5
    outerPyramid.rotation.x = Math.PI

    ring.rotation.z = elapsed * 0.12
    ring2.rotation.z = -elapsed * 0.08

    particles.rotation.y = elapsed * 0.012
    particles.rotation.x = elapsed * 0.006

    renderer.render(scene, camera)
  }
  tick()
}

const onResize = () => {
  if (!renderer) return
  const w = window.innerWidth, h = window.innerHeight
  renderer.setSize(w, h)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

const onMouseMove = (e) => {
  mouseX = (e.clientX / window.innerWidth - 0.5) * 2
  mouseY = (e.clientY / window.innerHeight - 0.5) * 2
}

onMounted(() => {
  initThree()
  window.addEventListener('resize', onResize)
  window.addEventListener('mousemove', onMouseMove)

  // GSAP entrance
  const tl = gsap.timeline({ delay: 0.15 })

  // canvas fade
  tl.from(canvasEl.value, { opacity: 0, duration: 2, ease: 'power2.inOut' }, 0)

  // eyebrow
  tl.from(eyebrowEl.value, { opacity: 0, x: -30, duration: 0.9, ease: 'power3.out' }, 0.2)

  // headline clip reveal
  const inners = headlineEl.value.querySelectorAll('.inner')
  tl.from(inners, { y: '115%', duration: 1.1, stagger: 0.14, ease: 'power4.out' }, 0.35)

  // actions
  tl.from(actionsEl.value.children, { opacity: 0, y: 30, duration: 0.7, stagger: 0.1, ease: 'power3.out' }, '-=0.4')

  // right side
  tl.from(tagRefs.value, { opacity: 0, x: 50, duration: 0.7, stagger: 0.1, ease: 'power3.out' }, '-=0.8')
  tl.from(subEl.value, { opacity: 0, y: 20, duration: 0.8, ease: 'power3.out' }, '-=0.4')
  tl.from(statsEl.value.children, { opacity: 0, y: 15, duration: 0.5, stagger: 0.08, ease: 'power3.out' }, '-=0.3')
  tl.from(scrollHintEl.value, { opacity: 0, duration: 0.8 }, '-=0.2')

  // Scroll — left text drifts up
  gsap.to(leftEl.value, {
    y: -80, opacity: 0, ease: 'none',
    scrollTrigger: {
      trigger: heroEl.value,
      start: 'center top',
      end: 'bottom top',
      scrub: 1,
    }
  })

  gsap.to(canvasEl.value, {
    y: -100, ease: 'none',
    scrollTrigger: {
      trigger: heroEl.value,
      start: 'top top',
      end: 'bottom top',
      scrub: 1.5,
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
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  overflow: hidden;
  background:
    radial-gradient(ellipse 70% 70% at 60% 55%, rgba(212,175,55,0.07) 0%, transparent 65%),
    radial-gradient(ellipse 50% 60% at 20% 40%, rgba(0,20,100,0.07) 0%, transparent 60%),
    var(--abyss);
}

.hero__canvas {
  position: absolute;
  inset: 0;
  width: 100% !important;
  height: 100% !important;
  z-index: 1;
}

.hero__vignette {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 100% 100% at 50% 50%, transparent 40%, rgba(0,0,5,0.8) 100%);
  z-index: 2;
  pointer-events: none;
}

.hero__top-bar {
  position: absolute;
  top: 0; left: 0; right: 0;
  padding: 7rem 3rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 20;
  border-bottom: 1px solid var(--border-subtle);
}

.hero__top-tag {
  font-size: 0.58rem;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: var(--faded);
  font-weight: 400;
}

/* LEFT */
.hero__left {
  position: relative;
  z-index: 10;
  padding: 0 4rem 0 3.5rem;
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.hero__eyebrow {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-family: var(--font-body);
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: var(--gold-pure);
}

.hero__eyebrow-line {
  display: block;
  width: 36px;
  height: 1px;
  background: var(--gold-pure);
  opacity: 0.55;
}

.hero__headline {
  font-family: var(--font-display);
  font-size: clamp(5rem, 9vw, 9.5rem);
  line-height: 0.88;
  text-transform: uppercase;
  letter-spacing: 0.02em;
  color: var(--platinum);
}

.hero__line {
  display: block;
  overflow: hidden;
}

.hero__line .inner { display: block; }

.hero__line--indent { padding-left: 2.5rem; }

.hero__line--outline {
  -webkit-text-stroke: 1.5px var(--platinum);
  color: transparent;
}

.hero__actions {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.hero__btn {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-body);
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  text-decoration: none;
  padding: 1rem 1.8rem;
  transition: all 0.35s var(--ease-power);
  position: relative;
  overflow: hidden;
}

.hero__btn--primary {
  background: var(--gold-pure);
  color: var(--void);
}

.hero__btn-bg {
  position: absolute;
  inset: 0;
  background: var(--gold-light);
  transform: translateX(-100%);
  transition: transform 0.4s var(--ease-power);
  z-index: 0;
}

.hero__btn--primary:hover .hero__btn-bg { transform: translateX(0); }

.hero__btn--primary .hero__btn-label,
.hero__btn--primary svg {
  position: relative;
  z-index: 1;
}

.hero__btn--primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 16px 45px rgba(212,175,55,0.4);
}

.hero__btn--ghost {
  color: var(--muted);
  border: 1px solid var(--border-subtle);
}

.hero__btn--ghost:hover {
  color: var(--platinum);
  border-color: var(--border-glow);
}

/* RIGHT */
.hero__right {
  position: relative;
  z-index: 10;
  padding: 0 3rem 0 3rem;
  display: flex;
  flex-direction: column;
  gap: 3rem;
  border-left: 1px solid var(--border-subtle);
  height: 100%;
  justify-content: center;
}

.hero__pillar-tags {
  display: flex;
  flex-direction: column;
  gap: 1.4rem;
}

.hero__pillar-tag {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.hero__pillar-num {
  font-family: var(--font-display);
  font-size: 0.9rem;
  color: var(--gold-dim);
  letter-spacing: 0.1em;
  min-width: 28px;
}

.hero__pillar-label {
  font-family: var(--font-body);
  font-size: 0.8rem;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--muted);
  flex: 1;
}

.hero__pillar-bar {
  height: 1.5px;
  width: 50px;
  border-radius: 1px;
  opacity: 0.6;
}

.hero__sub {
  font-family: var(--font-serif);
  font-size: 1.05rem;
  color: var(--muted);
  line-height: 1.85;
  border-left: 2px solid rgba(212,175,55,0.25);
  padding-left: 1.5rem;
}

.hero__sub em {
  font-style: italic;
  color: var(--silver);
}

.hero__stats {
  display: flex;
  gap: 2.5rem;
}

.hero__stat {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.hero__stat-n {
  font-family: var(--font-display);
  font-size: 2.2rem;
  color: var(--gold-pure);
  line-height: 1;
}

.hero__stat-l {
  font-size: 0.6rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--faded);
}

.hero__scroll-hint {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
  z-index: 20;
}

.hero__scroll-track {
  width: 1px;
  height: 60px;
  background: rgba(255,255,255,0.08);
  position: relative;
  overflow: hidden;
}

.hero__scroll-thumb {
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 30px;
  background: linear-gradient(to bottom, transparent, var(--gold-pure));
  animation: scrollDown 2s ease-in-out infinite;
}

@keyframes scrollDown {
  0% { transform: translateY(-100%); opacity: 0; }
  30% { opacity: 1; }
  100% { transform: translateY(200%); opacity: 0; }
}

@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
    align-items: flex-end;
    padding-bottom: 6rem;
  }
  .hero__right { display: none; }
  .hero__left { padding: 0 1.5rem; }
  .hero__top-bar { padding: 6rem 1.5rem 1rem; }
  .hero__headline { font-size: clamp(3.5rem, 12vw, 6rem); }
}
</style>
