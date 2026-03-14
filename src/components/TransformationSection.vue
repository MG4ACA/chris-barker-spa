<template>
  <section class="transform" id="transformation" ref="sectionEl">
    <!-- Full-bleed background -->
    <div class="transform__bg">
      <div class="transform__bg-grid"></div>
    </div>

    <!-- Floating number decorations -->
    <span class="transform__deco transform__deco--1">01</span>
    <span class="transform__deco transform__deco--2">02</span>

    <div class="container">
      <!-- Manifesto block -->
      <div class="transform__manifesto" ref="manifestoEl">
        <div class="transform__tag">The Philosophy</div>

        <div class="transform__statement" ref="statementEl">
          <p class="transform__line" ref="line1El">
            Most people live<br />by accident.
          </p>
          <div class="transform__divider" ref="dividerEl"></div>
          <p class="transform__line transform__line--gold" ref="line2El">
            The elite few<br />live by design.
          </p>
        </div>

        <div class="transform__body" ref="bodyEl">
          <p>
            Chris Barker Academy exists for those who refuse mediocrity. 
            Who see every day as a forge. Who understand that wealth, strength, 
            and discipline are not three separate goals — they are one unified philosophy 
            of self-mastery.
          </p>
          <p>
            You don't drift into excellence.<br />
            <strong>You build it. Deliberately. Relentlessly.</strong>
          </p>
        </div>
      </div>

      <!-- Stages of transformation -->
      <div class="transform__stages" ref="stagesEl">
        <div
          v-for="(stage, i) in stages"
          :key="stage.num"
          class="transform__stage"
          :ref="el => stageRefs[i] = el"
        >
          <div class="transform__stage-num">{{ stage.num }}</div>
          <div class="transform__stage-content">
            <h3 class="transform__stage-title">{{ stage.title }}</h3>
            <p class="transform__stage-desc">{{ stage.desc }}</p>
          </div>
          <div class="transform__stage-line" v-if="i < stages.length - 1"></div>
        </div>
      </div>
    </div>

    <!-- Large background text -->
    <div class="transform__watermark" ref="watermarkEl">DISCIPLINE</div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionEl = ref(null)
const manifestoEl = ref(null)
const statementEl = ref(null)
const dividerEl = ref(null)
const line1El = ref(null)
const line2El = ref(null)
const bodyEl = ref(null)
const stagesEl = ref(null)
const stageRefs = ref([])
const watermarkEl = ref(null)

const stages = [
  { num: '01', title: 'Awakening', desc: 'The moment you realize the life you have is the direct result of the standards you have accepted.' },
  { num: '02', title: 'Discipline', desc: 'You build the rituals, habits, and systems that make excellence inevitable rather than accidental.' },
  { num: '03', title: 'Power', desc: 'Financial freedom, physical strength, and mental clarity compound into unstoppable momentum.' },
  { num: '04', title: 'Mastery', desc: 'You become the person others study. You lead by the life you live.' },
]

onMounted(() => {
  // Watermark parallax
  gsap.to(watermarkEl.value, {
    y: -120,
    ease: 'none',
    scrollTrigger: {
      trigger: sectionEl.value,
      start: 'top bottom',
      end: 'bottom top',
      scrub: 1.5,
    }
  })

  // Manifesto text reveal
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: manifestoEl.value,
      start: 'top 70%',
    }
  })

  tl.from('.transform__tag', { opacity: 0, y: 20, duration: 0.7 })
  tl.from(line1El.value, { opacity: 0, x: -60, duration: 1, ease: 'power3.out' }, '-=0.2')
  tl.from(dividerEl.value, { scaleX: 0, duration: 0.8, ease: 'power3.out', transformOrigin: 'left' }, '-=0.4')
  tl.from(line2El.value, { opacity: 0, x: 60, duration: 1, ease: 'power3.out' }, '-=0.6')
  tl.from(bodyEl.value, { opacity: 0, y: 30, duration: 0.9, ease: 'power3.out' }, '-=0.3')

  // Stage items
  stageRefs.value.forEach((stage, i) => {
    gsap.from(stage, {
      opacity: 0,
      x: -40,
      duration: 0.9,
      delay: i * 0.1,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: stagesEl.value,
        start: 'top 75%',
      }
    })
  })
})
</script>

<style scoped>
.transform {
  position: relative;
  padding: var(--space-2xl) 0;
  background: var(--obsidian-mid);
  overflow: hidden;
}

.transform__bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.transform__bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(212, 175, 55, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(212, 175, 55, 0.03) 1px, transparent 1px);
  background-size: 80px 80px;
}

.transform__deco {
  position: absolute;
  font-family: var(--font-display);
  font-size: 10rem;
  color: rgba(255, 255, 255, 0.015);
  line-height: 1;
  pointer-events: none;
  user-select: none;
}

.transform__deco--1 { top: 5%; left: -2%; }
.transform__deco--2 { bottom: 10%; right: -2%; }

.transform__tag {
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--gold-pure);
  margin-bottom: 3rem;
}

.transform__manifesto {
  max-width: 900px;
  margin: 0 auto var(--space-xl);
}

.transform__statement {
  display: flex;
  align-items: center;
  gap: 4rem;
  margin-bottom: 4rem;
  flex-wrap: wrap;
}

.transform__line {
  font-family: var(--font-display);
  font-size: clamp(2.8rem, 5.5vw, 5.5rem);
  line-height: 0.95;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--platinum);
  flex: 1;
  min-width: 260px;
}

.transform__line--gold {
  background: linear-gradient(135deg, var(--gold-light), var(--gold-pure), var(--gold-dim));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.transform__divider {
  width: 1px;
  height: 180px;
  background: linear-gradient(to bottom, transparent, var(--gold-pure), transparent);
  flex-shrink: 0;
}

.transform__body {
  max-width: 680px;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.transform__body p {
  font-family: var(--font-serif);
  font-size: 1.05rem;
  color: var(--muted);
  line-height: 1.9;
}

.transform__body strong {
  color: var(--platinum);
  font-weight: 400;
}

/* Stages */
.transform__stages {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  position: relative;
  border-top: 1px solid var(--border-subtle);
  padding-top: 4rem;
  max-width: 1200px;
  margin: 0 auto;
  gap: 0;
}

.transform__stage {
  position: relative;
  padding: 2rem 2rem 2rem 0;
  border-right: 1px solid var(--border-subtle);
}

.transform__stage:last-child {
  border-right: none;
}

.transform__stage:first-child {
  padding-left: 0;
}

.transform__stage-num {
  font-family: var(--font-display);
  font-size: 3.5rem;
  color: var(--gold-pure);
  opacity: 0.2;
  line-height: 1;
  margin-bottom: 1rem;
}

.transform__stage-title {
  font-family: var(--font-display);
  font-size: 1.6rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--platinum);
  margin-bottom: 1rem;
}

.transform__stage-desc {
  font-size: 0.82rem;
  color: var(--muted);
  line-height: 1.75;
  padding-right: 1rem;
}

.transform__watermark {
  position: absolute;
  bottom: -2rem;
  left: 50%;
  transform: translateX(-50%);
  font-family: var(--font-display);
  font-size: clamp(6rem, 18vw, 18rem);
  color: rgba(255, 255, 255, 0.02);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  pointer-events: none;
  user-select: none;
  white-space: nowrap;
}

@media (max-width: 900px) {
  .transform__stages {
    grid-template-columns: repeat(2, 1fr);
  }
  .transform__statement {
    flex-direction: column;
    gap: 2rem;
  }
  .transform__divider {
    width: 60px;
    height: 1px;
  }
}

@media (max-width: 600px) {
  .transform__stages {
    grid-template-columns: 1fr;
  }
}
</style>
