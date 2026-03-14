<template>
  <section class="pillars" id="pillars" ref="pillarsEl">
    <!-- Section header -->
    <div class="pillars__header" ref="headerEl">
      <span class="pillars__overline">The Foundation</span>
      <h2 class="pillars__title">
        <span class="clip-reveal"><span class="inner">Three Pillars.</span></span>
        <span class="clip-reveal"><span class="inner">One Mission.</span></span>
      </h2>
      <p class="pillars__intro">
        Every empire is built on structure. Every legend is forged on principle.<br />
        Master all three — and nothing can stop what you become.
      </p>
    </div>

    <!-- Pillar cards -->
    <div class="pillars__grid" ref="gridEl">
      <div
        v-for="(pillar, i) in pillars"
        :key="pillar.id"
        class="pillar-card"
        :class="`pillar-card--${pillar.id}`"
        :ref="el => cardRefs[i] = el"
      >
        <!-- Card glow -->
        <div class="pillar-card__glow"></div>

        <!-- Top accent line -->
        <div class="pillar-card__accent" :style="{ background: pillar.accent }"></div>

        <!-- Number -->
        <div class="pillar-card__num">{{ pillar.roman }}</div>

        <!-- Icon -->
        <div class="pillar-card__icon" v-html="pillar.icon"></div>

        <!-- Content -->
        <div class="pillar-card__content">
          <h3 class="pillar-card__title">{{ pillar.title }}</h3>
          <p class="pillar-card__tagline">{{ pillar.tagline }}</p>
          <p class="pillar-card__desc">{{ pillar.desc }}</p>
          <ul class="pillar-card__list">
            <li v-for="item in pillar.items" :key="item">{{ item }}</li>
          </ul>
        </div>

        <!-- Bottom CTA -->
        <a href="#join" class="pillar-card__link">
          Explore {{ pillar.title }}
          <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
            <path d="M2 7h10M8 3l4 4-4 4" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </a>
      </div>
    </div>

    <!-- Pyramid connector visual -->
    <div class="pillars__pyramid" ref="pyramidEl">
      <svg viewBox="0 0 320 180" fill="none" xmlns="http://www.w3.org/2000/svg" class="pillars__svg">
        <polygon points="160,10 310,170 10,170" stroke="rgba(212,175,55,0.2)" stroke-width="1" fill="none"/>
        <polygon points="160,10 310,170 10,170" stroke="rgba(212,175,55,0.05)" stroke-width="40" fill="none"/>
        <line x1="160" y1="10" x2="160" y2="170" stroke="rgba(212,175,55,0.1)" stroke-width="1" stroke-dasharray="4 6"/>
        <circle cx="160" cy="10" r="3" fill="#d4af37" opacity="0.7"/>
        <circle cx="310" cy="170" r="3" fill="#d4af37" opacity="0.7"/>
        <circle cx="10" cy="170" r="3" fill="#d4af37" opacity="0.7"/>
        <text x="160" y="100" text-anchor="middle" fill="rgba(212,175,55,0.15)" font-size="11" letter-spacing="4" font-family="Inter, sans-serif" font-weight="500">MASTERY</text>
      </svg>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const pillarsEl = ref(null)
const headerEl = ref(null)
const gridEl = ref(null)
const pyramidEl = ref(null)
const cardRefs = ref([])

const pillars = [
  {
    id: 'wealth',
    roman: 'I',
    title: 'Wealth',
    tagline: 'Build financial sovereignty.',
    accent: 'linear-gradient(90deg, #d4af37, #f0d060)',
    icon: `<svg width="48" height="48" viewBox="0 0 48 48" fill="none">
      <path d="M24 6v4M24 38v4M6 24h4M38 24h4" stroke="#d4af37" stroke-width="1.5" stroke-linecap="round"/>
      <circle cx="24" cy="24" r="10" stroke="#d4af37" stroke-width="1" opacity="0.3"/>
      <path d="M21 28c0 1.66 1.34 3 3 3s3-1.34 3-3-1.34-3-3-3-3-1.34-3-3 1.34-3 3-3" stroke="#d4af37" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M24 17v2M24 29v2" stroke="#d4af37" stroke-width="1.5" stroke-linecap="round"/>
    </svg>`,
    desc: 'Money is a skill. Learn to build, protect, and multiply wealth with the precision of an architect.',
    items: ['Financial intelligence frameworks', 'Multiple income stream systems', 'Investment & asset building', 'Wealth mindset reprogramming'],
  },
  {
    id: 'strength',
    roman: 'II',
    title: 'Strength',
    tagline: 'Forge an unbreakable body.',
    accent: 'linear-gradient(90deg, #c0c0d0, #e8e8f0)',
    icon: `<svg width="48" height="48" viewBox="0 0 48 48" fill="none">
      <rect x="4" y="20" width="6" height="8" rx="1" stroke="#c0c0d0" stroke-width="1.5"/>
      <rect x="38" y="20" width="6" height="8" rx="1" stroke="#c0c0d0" stroke-width="1.5"/>
      <rect x="10" y="16" width="5" height="16" rx="1" stroke="#c0c0d0" stroke-width="1.5"/>
      <rect x="33" y="16" width="5" height="16" rx="1" stroke="#c0c0d0" stroke-width="1.5"/>
      <line x1="15" y1="24" x2="33" y2="24" stroke="#c0c0d0" stroke-width="1.5" stroke-linecap="round"/>
      <circle cx="24" cy="24" r="3" stroke="#c0c0d0" stroke-width="1" opacity="0.4"/>
    </svg>`,
    desc: 'Physical strength is the foundation. A powerful body feeds a powerful mind. Train like your legacy depends on it.',
    items: ['Performance training systems', 'Body composition mastery', 'Recovery & peak performance', 'Athletic longevity protocols'],
  },
  {
    id: 'discipline',
    roman: 'III',
    title: 'Discipline',
    tagline: 'Command your own will.',
    accent: 'linear-gradient(90deg, #6060ff, #a0a0ff)',
    icon: `<svg width="48" height="48" viewBox="0 0 48 48" fill="none">
      <circle cx="24" cy="24" r="14" stroke="rgba(120,120,255,0.4)" stroke-width="1"/>
      <path d="M24 10v4M24 34v4M10 24h4M34 24h4" stroke="#8080ff" stroke-width="1.5" stroke-linecap="round"/>
      <circle cx="24" cy="24" r="3" fill="#8080ff" opacity="0.6"/>
      <path d="M24 24 L24 14" stroke="#8080ff" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M24 24 L30 22" stroke="#8080ff" stroke-width="1" stroke-linecap="round" opacity="0.6"/>
    </svg>`,
    desc: 'Discipline is the bridge between goals and accomplishment. It is the ultimate competitive advantage.',
    items: ['Daily ritual engineering', 'Mental toughness training', 'Focus & productivity systems', 'Identity-level habit transformation'],
  },
]

onMounted(() => {
  // Header reveal
  const titleLines = headerEl.value.querySelectorAll('.inner')
  gsap.from(titleLines, {
    y: '100%',
    duration: 1,
    stagger: 0.15,
    ease: 'power4.out',
    scrollTrigger: {
      trigger: headerEl.value,
      start: 'top 80%',
    }
  })

  gsap.from(headerEl.value.querySelector('.pillars__overline'), {
    opacity: 0, y: 20, duration: 0.8,
    scrollTrigger: { trigger: headerEl.value, start: 'top 80%' }
  })

  gsap.from(headerEl.value.querySelector('.pillars__intro'), {
    opacity: 0, y: 25, duration: 0.9, delay: 0.3,
    scrollTrigger: { trigger: headerEl.value, start: 'top 80%' }
  })

  // Card reveals — emerge from darkness with stagger
  cardRefs.value.forEach((card, i) => {
    gsap.from(card, {
      y: 80,
      opacity: 0,
      duration: 1.1,
      delay: i * 0.12,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: gridEl.value,
        start: 'top 75%',
      }
    })
  })

  // Pyramid SVG draw effect
  gsap.from(pyramidEl.value, {
    opacity: 0, scale: 0.8, duration: 1.5, ease: 'power3.out',
    scrollTrigger: { trigger: pyramidEl.value, start: 'top 80%' }
  })
})
</script>

<style scoped>
.pillars {
  padding: var(--space-2xl) 0;
  background: radial-gradient(ellipse 100% 60% at 50% 0%, rgba(212, 175, 55, 0.04) 0%, transparent 60%),
              var(--obsidian);
  position: relative;
  overflow: hidden;
}

.pillars::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--gold-pure), transparent);
  opacity: 0.2;
}

.pillars__header {
  text-align: center;
  margin-bottom: var(--space-xl);
  padding: 0 2rem;
}

.pillars__overline {
  display: inline-block;
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--gold-pure);
  margin-bottom: 1.5rem;
}

.pillars__title {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 7vw, 7rem);
  line-height: 0.9;
  text-transform: uppercase;
  color: var(--platinum);
  margin-bottom: 2rem;
  letter-spacing: 0.04em;
}

.pillars__title .clip-reveal {
  display: block;
  overflow: hidden;
}

.pillars__intro {
  font-family: var(--font-serif);
  font-size: 1.1rem;
  color: var(--muted);
  line-height: 1.9;
  max-width: 560px;
  margin: 0 auto;
}

.pillars__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5px;
  max-width: 1300px;
  margin: 0 auto;
  padding: 0 2rem;
}

.pillar-card {
  position: relative;
  background: var(--dark-card);
  padding: 3rem 2.5rem 2.5rem;
  display: flex;
  flex-direction: column;
  gap: 0;
  overflow: hidden;
  transition: transform 0.4s var(--ease-power), background 0.4s ease;
  border: 1px solid var(--border-subtle);
  cursor: default;
}

.pillar-card:hover {
  background: var(--dark-surface);
  transform: translateY(-8px);
  border-color: rgba(212, 175, 55, 0.15);
}

.pillar-card:hover .pillar-card__glow {
  opacity: 1;
}

.pillar-card__glow {
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.5s ease;
  pointer-events: none;
  background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(212, 175, 55, 0.06) 0%, transparent 70%);
}

.pillar-card__accent {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
}

.pillar-card__num {
  font-family: var(--font-display);
  font-size: 0.85rem;
  color: var(--faded);
  letter-spacing: 0.2em;
  margin-bottom: 1.8rem;
}

.pillar-card__icon {
  margin-bottom: 2rem;
  opacity: 0.85;
  transition: opacity 0.3s ease;
}

.pillar-card:hover .pillar-card__icon {
  opacity: 1;
}

.pillar-card__content {
  flex: 1;
}

.pillar-card__title {
  font-family: var(--font-display);
  font-size: 2.8rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--platinum);
  line-height: 1;
  margin-bottom: 0.6rem;
}

.pillar-card__tagline {
  font-family: var(--font-serif);
  font-size: 0.95rem;
  font-style: italic;
  color: var(--gold-pure);
  margin-bottom: 1.5rem;
  opacity: 0.85;
}

.pillar-card__desc {
  font-size: 0.85rem;
  color: var(--muted);
  line-height: 1.75;
  margin-bottom: 2rem;
}

.pillar-card__list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  margin-bottom: 2.5rem;
}

.pillar-card__list li {
  font-size: 0.78rem;
  color: var(--faded);
  letter-spacing: 0.04em;
  padding-left: 1.2rem;
  position: relative;
}

.pillar-card__list li::before {
  content: '—';
  position: absolute;
  left: 0;
  color: var(--gold-dim);
  font-size: 0.7rem;
}

.pillar-card__link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.7rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gold-pure);
  text-decoration: none;
  margin-top: auto;
  transition: gap 0.3s ease;
}

.pillar-card__link:hover {
  gap: 0.8rem;
}

.pillars__pyramid {
  max-width: 320px;
  margin: var(--space-xl) auto 0;
  opacity: 0.6;
}

.pillars__svg {
  width: 100%;
  height: auto;
}

@media (max-width: 900px) {
  .pillars__grid {
    grid-template-columns: 1fr;
    gap: 1px;
  }
}
</style>
