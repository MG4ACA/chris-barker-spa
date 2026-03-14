<template>
  <Transition name="loader" @leave="onLeave">
    <div class="loader" v-if="visible" ref="loaderEl">
      <!-- Curtain panels -->
      <div class="loader__curtain loader__curtain--left" ref="curtainL"></div>
      <div class="loader__curtain loader__curtain--right" ref="curtainR"></div>

      <!-- Content -->
      <div class="loader__content" ref="contentEl">
        <!-- Animated pyramid -->
        <svg class="loader__pyramid" viewBox="0 0 160 140" fill="none" ref="svgEl">
          <polygon ref="poly1" class="loader__poly" points="80,8 152,132 8,132" stroke="#d4af37" stroke-width="1.2" fill="none" stroke-dasharray="400" stroke-dashoffset="400"/>
          <polygon ref="poly2" class="loader__poly loader__poly--inner" points="80,30 130,118 30,118" stroke="rgba(212,175,55,0.3)" stroke-width="0.8" fill="rgba(212,175,55,0.03)" stroke-dasharray="300" stroke-dashoffset="300"/>
          <line ref="ln1" x1="80" y1="8" x2="80" y2="132" stroke="rgba(212,175,55,0.15)" stroke-width="0.8" stroke-dasharray="4 5" opacity="0"/>
          <circle cx="80" cy="8" r="2.5" fill="#d4af37" opacity="0" ref="dotTop"/>
          <circle cx="152" cy="132" r="2" fill="#d4af37" opacity="0" ref="dotBR"/>
          <circle cx="8" cy="132" r="2" fill="#d4af37" opacity="0" ref="dotBL"/>
        </svg>

        <!-- Academy name -->
        <div class="loader__brand" ref="brandEl">
          <span class="loader__brand-main">CHRIS BARKER</span>
          <span class="loader__brand-sub">ACADEMY</span>
        </div>

        <!-- Progress counter -->
        <div class="loader__progress" ref="progressEl">
          <span class="loader__count" ref="countEl">0</span>
          <span class="loader__pct">%</span>
        </div>

        <!-- Progress bar -->
        <div class="loader__bar-wrap">
          <div class="loader__bar" ref="barEl"></div>
        </div>

        <!-- Tagline -->
        <p class="loader__tagline" ref="taglineEl">Wealth · Strength · Discipline</p>
      </div>
    </div>
  </Transition>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'

const emit = defineEmits(['done'])

const visible = ref(true)
const loaderEl = ref(null)
const contentEl = ref(null)
const curtainL = ref(null)
const curtainR = ref(null)
const svgEl = ref(null)
const poly1 = ref(null)
const poly2 = ref(null)
const ln1 = ref(null)
const dotTop = ref(null)
const dotBR = ref(null)
const dotBL = ref(null)
const brandEl = ref(null)
const progressEl = ref(null)
const countEl = ref(null)
const barEl = ref(null)
const taglineEl = ref(null)

const onLeave = (el, done) => done()

onMounted(() => {
  const tl = gsap.timeline()

  // Draw pyramid outline
  tl.to(poly1.value, { strokeDashoffset: 0, duration: 1.4, ease: 'power3.inOut' })
  tl.to(poly2.value, { strokeDashoffset: 0, duration: 1, ease: 'power2.inOut' }, '-=0.7')
  tl.to([dotTop.value, dotBR.value, dotBL.value], { opacity: 1, duration: 0.4, stagger: 0.15 }, '-=0.4')
  tl.to(ln1.value, { opacity: 1, duration: 0.5 }, '-=0.3')

  // Brand reveal
  tl.from(brandEl.value.children, { y: 40, opacity: 0, duration: 0.7, stagger: 0.12, ease: 'power3.out' }, '-=0.3')

  // Count up 0→100
  let counter = { val: 0 }
  tl.to(counter, {
    val: 100,
    duration: 1.6,
    ease: 'power2.inOut',
    onUpdate() {
      const v = Math.round(counter.val)
      if (countEl.value) countEl.value.textContent = v
      if (barEl.value) barEl.value.style.width = v + '%'
    }
  }, '-=0.2')

  tl.from(taglineEl.value, { opacity: 0, y: 10, duration: 0.5 }, '<0.4')

  // Hold at 100
  tl.to({}, { duration: 0.5 })

  // Exit — content fades, curtains sweep out
  tl.to(contentEl.value, { opacity: 0, y: -30, duration: 0.6, ease: 'power3.in' })
  tl.to(curtainL.value, { x: '-101%', duration: 0.9, ease: 'power4.inOut' }, '-=0.2')
  tl.to(curtainR.value, { x: '101%', duration: 0.9, ease: 'power4.inOut' }, '<0.08')

  tl.call(() => {
    visible.value = false
    emit('done')
  })
})
</script>

<style scoped>
.loader {
  position: fixed;
  inset: 0;
  z-index: 99999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--void);
  overflow: hidden;
}

.loader__curtain {
  position: absolute;
  inset-block: 0;
  width: 51%;
  background: var(--void);
  z-index: 2;
}
.loader__curtain--left { left: 0; }
.loader__curtain--right { right: 0; }

.loader__content {
  position: relative;
  z-index: 3;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  text-align: center;
}

.loader__pyramid {
  width: 130px;
  height: auto;
  margin-bottom: 0.5rem;
}

.loader__brand {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.15rem;
  overflow: hidden;
}

.loader__brand-main {
  font-family: var(--font-display);
  font-size: 2.4rem;
  letter-spacing: 0.18em;
  color: var(--platinum);
  line-height: 1;
}

.loader__brand-sub {
  font-family: var(--font-body);
  font-size: 0.62rem;
  letter-spacing: 0.55em;
  color: var(--gold-pure);
  text-transform: uppercase;
  font-weight: 500;
}

.loader__progress {
  display: flex;
  align-items: baseline;
  gap: 0.15rem;
  margin-top: 0.5rem;
}

.loader__count {
  font-family: var(--font-display);
  font-size: 3.5rem;
  line-height: 1;
  color: var(--gold-pure);
  min-width: 3ch;
  text-align: right;
}

.loader__pct {
  font-family: var(--font-display);
  font-size: 1.2rem;
  color: var(--gold-dim);
}

.loader__bar-wrap {
  width: 200px;
  height: 1px;
  background: rgba(255, 255, 255, 0.08);
  position: relative;
}

.loader__bar {
  position: absolute;
  top: 0; left: 0; bottom: 0;
  width: 0%;
  background: linear-gradient(90deg, var(--gold-dim), var(--gold-pure));
  transition: width 0.05s linear;
}

.loader__tagline {
  font-size: 0.6rem;
  letter-spacing: 0.35em;
  color: var(--muted);
  text-transform: uppercase;
}
</style>
