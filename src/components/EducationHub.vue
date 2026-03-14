<template>
  <section class="education" id="education" ref="sectionEl">
    <div class="container">
      <!-- Header -->
      <div class="education__header" ref="headerEl">
        <div class="education__overline">Command Center</div>
        <h2 class="education__title">
          <span class="clip-reveal"><span class="inner">The Intelligence</span></span>
          <span class="clip-reveal"><span class="inner">Hub.</span></span>
        </h2>
        <p class="education__subtitle">
          Strategic knowledge. Precision content. Curated for those building legacies.
        </p>
      </div>

      <!-- Featured module -->
      <div class="education__featured" ref="featuredEl">
        <div class="education__featured-tag">Featured Programme</div>
        <div class="education__featured-content">
          <div class="education__featured-meta">
            <span class="education__featured-cat">Wealth Mastery</span>
            <span class="education__featured-dot">·</span>
            <span class="education__featured-level">Elite Level</span>
          </div>
          <h3 class="education__featured-title">The Sovereign Wealth Blueprint</h3>
          <p class="education__featured-desc">
            A 12-week deep immersion into financial sovereignty. From psychology of money to advanced 
            asset-building strategies used by the top 1%. Not theory — a complete operating system.
          </p>
          <div class="education__featured-stats">
            <div class="education__featured-stat">
              <span class="stat-n">12</span>
              <span class="stat-l">Weeks</span>
            </div>
            <div class="education__featured-stat">
              <span class="stat-n">48</span>
              <span class="stat-l">Modules</span>
            </div>
            <div class="education__featured-stat">
              <span class="stat-n">1:1</span>
              <span class="stat-l">Coaching</span>
            </div>
          </div>
          <a href="#join" class="education__featured-cta">Access Programme</a>
        </div>
        <div class="education__featured-visual">
          <div class="education__featured-orb"></div>
          <div class="education__featured-ring education__featured-ring--1"></div>
          <div class="education__featured-ring education__featured-ring--2"></div>
          <div class="education__featured-ring education__featured-ring--3"></div>
          <div class="education__featured-label">
            <span class="education__featured-num">01</span>
            <span class="education__featured-pillar">WEALTH</span>
          </div>
        </div>
      </div>

      <!-- Intelligence grid -->
      <div class="education__grid" ref="gridEl">
        <div
          v-for="(item, i) in modules"
          :key="item.id"
          class="edu-card"
          :ref="el => cardRefs[i] = el"
        >
          <div class="edu-card__top">
            <span class="edu-card__cat" :style="{ color: item.color }">{{ item.category }}</span>
            <span class="edu-card__badge">{{ item.badge }}</span>
          </div>
          <h4 class="edu-card__title">{{ item.title }}</h4>
          <p class="edu-card__desc">{{ item.desc }}</p>
          <div class="edu-card__footer">
            <span class="edu-card__duration">{{ item.duration }}</span>
            <a href="#join" class="edu-card__link">
              <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
                <path d="M2 7h10M8 3l4 4-4 4" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </a>
          </div>
        </div>
      </div>

      <!-- Bottom CTA -->
      <div class="education__bottom" ref="bottomEl">
        <p class="education__bottom-text">
          Every module designed for the serious builder.
        </p>
        <a href="#join" class="education__bottom-cta">View Full Curriculum</a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionEl = ref(null)
const headerEl = ref(null)
const featuredEl = ref(null)
const gridEl = ref(null)
const cardRefs = ref([])
const bottomEl = ref(null)

const modules = [
  {
    id: 1, category: 'Strength', color: '#c0c0d0', badge: 'Core',
    title: 'High-Performance Training System',
    desc: 'The training methodology built for men who demand results. Structured programming, recovery protocols, and peak output.',
    duration: '8 Weeks',
  },
  {
    id: 2, category: 'Discipline', color: '#8080ff', badge: 'Foundation',
    title: 'The Morning Ritual Architecture',
    desc: 'Engineer your first 90 minutes to set the trajectory of your entire day. The elite do not leave mornings to chance.',
    duration: '4 Weeks',
  },
  {
    id: 3, category: 'Wealth', color: '#d4af37', badge: 'Advanced',
    title: 'Income Stream Engineering',
    desc: 'Identify, build, and automate multiple income channels. From side income to fully sovereign financial systems.',
    duration: '10 Weeks',
  },
  {
    id: 4, category: 'Mindset', color: '#d4af37', badge: 'Elite',
    title: 'Identity-Level Transformation',
    desc: 'Change who you are at the core, and your results change automatically. The psychological master class.',
    duration: '6 Weeks',
  },
  {
    id: 5, category: 'Discipline', color: '#8080ff', badge: 'Core',
    title: 'Focus Protocol: Deep Work System',
    desc: 'In a distracted world, the ability to focus deeply is a superpower. Build the systems that protect your attention.',
    duration: '3 Weeks',
  },
  {
    id: 6, category: 'Strength', color: '#c0c0d0', badge: 'Advanced',
    title: 'Longevity & Peak Recovery',
    desc: 'Perform at your ceiling while protecting your body for the long game. Sleep, nutrition, and recovery science applied.',
    duration: '5 Weeks',
  },
]

onMounted(() => {
  const titleLines = headerEl.value.querySelectorAll('.inner')
  gsap.from(titleLines, {
    y: '100%', duration: 1, stagger: 0.15, ease: 'power4.out',
    scrollTrigger: { trigger: headerEl.value, start: 'top 80%' }
  })

  gsap.from(headerEl.value.querySelector('.education__overline'), {
    opacity: 0, y: 20, duration: 0.7,
    scrollTrigger: { trigger: headerEl.value, start: 'top 80%' }
  })

  gsap.from(headerEl.value.querySelector('.education__subtitle'), {
    opacity: 0, y: 20, duration: 0.8, delay: 0.25,
    scrollTrigger: { trigger: headerEl.value, start: 'top 80%' }
  })

  gsap.from(featuredEl.value, {
    opacity: 0, y: 50, duration: 1.2, ease: 'power3.out',
    scrollTrigger: { trigger: featuredEl.value, start: 'top 75%' }
  })

  cardRefs.value.forEach((card, i) => {
    gsap.from(card, {
      opacity: 0, y: 50, duration: 0.9,
      delay: (i % 3) * 0.1,
      ease: 'power3.out',
      scrollTrigger: { trigger: gridEl.value, start: 'top 75%' }
    })
  })

  gsap.from(bottomEl.value, {
    opacity: 0, y: 30, duration: 0.8,
    scrollTrigger: { trigger: bottomEl.value, start: 'top 85%' }
  })
})
</script>

<style scoped>
.education {
  padding: var(--space-2xl) 0;
  background: var(--abyss);
  position: relative;
}

.education::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border-subtle), transparent);
}

.education__header {
  margin-bottom: var(--space-xl);
}

.education__overline {
  display: inline-block;
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--gold-pure);
  margin-bottom: 1.5rem;
}

.education__title {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 7vw, 7rem);
  text-transform: uppercase;
  line-height: 0.9;
  letter-spacing: 0.04em;
  color: var(--platinum);
  margin-bottom: 1.5rem;
}

.education__title .clip-reveal {
  display: block;
  overflow: hidden;
}

.education__subtitle {
  font-family: var(--font-serif);
  font-size: 1rem;
  color: var(--muted);
  max-width: 480px;
}

/* Featured */
.education__featured {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 4rem;
  align-items: center;
  background: var(--dark-card);
  border: 1px solid var(--border-subtle);
  padding: 3.5rem;
  margin-bottom: 3rem;
  position: relative;
  overflow: hidden;
  transition: border-color 0.4s ease;
}

.education__featured:hover {
  border-color: var(--border-glow);
}

.education__featured::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--gold-dim), var(--gold-pure), var(--gold-dim));
}

.education__featured-tag {
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gold-pure);
  margin-bottom: 1.5rem;
}

.education__featured-meta {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  margin-bottom: 1rem;
}

.education__featured-cat,
.education__featured-level {
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--muted);
}

.education__featured-dot {
  color: var(--border-subtle);
}

.education__featured-title {
  font-family: var(--font-display);
  font-size: 2.6rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--platinum);
  line-height: 1;
  margin-bottom: 1.5rem;
}

.education__featured-desc {
  font-family: var(--font-serif);
  font-size: 0.95rem;
  color: var(--muted);
  line-height: 1.85;
  margin-bottom: 2.5rem;
  max-width: 560px;
}

.education__featured-stats {
  display: flex;
  gap: 3rem;
  margin-bottom: 2.5rem;
}

.education__featured-stat {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.stat-n {
  font-family: var(--font-display);
  font-size: 2.2rem;
  color: var(--gold-pure);
  line-height: 1;
}

.stat-l {
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.education__featured-cta {
  display: inline-flex;
  align-items: center;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--void);
  background: var(--gold-pure);
  padding: 0.9rem 2rem;
  text-decoration: none;
  transition: all 0.3s ease;
}

.education__featured-cta:hover {
  background: var(--gold-light);
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(212, 175, 55, 0.3);
}

/* Visual orb */
.education__featured-visual {
  position: relative;
  height: 260px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.education__featured-orb {
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, rgba(212, 175, 55, 0.3) 0%, transparent 70%);
  border-radius: 50%;
  position: absolute;
}

.education__featured-ring {
  position: absolute;
  border-radius: 50%;
  border: 1px solid rgba(212, 175, 55, 0.15);
  animation: ringPulse 4s ease-in-out infinite;
}

.education__featured-ring--1 { width: 120px; height: 120px; animation-delay: 0s; }
.education__featured-ring--2 { width: 180px; height: 180px; animation-delay: 0.6s; animation-duration: 5s; }
.education__featured-ring--3 { width: 240px; height: 240px; animation-delay: 1.2s; animation-duration: 6s; }

@keyframes ringPulse {
  0%, 100% { opacity: 0.15; transform: scale(1); }
  50% { opacity: 0.4; transform: scale(1.04); }
}

.education__featured-label {
  position: absolute;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
}

.education__featured-num {
  font-family: var(--font-display);
  font-size: 2.5rem;
  color: var(--gold-pure);
  line-height: 1;
}

.education__featured-pillar {
  font-size: 0.6rem;
  letter-spacing: 0.3em;
  color: var(--gold-dim);
  font-weight: 500;
}

/* Grid */
.education__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border-subtle);
  margin-bottom: var(--space-xl);
}

.edu-card {
  background: var(--dark-card);
  padding: 2.5rem 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  transition: background 0.3s ease, transform 0.3s ease;
  cursor: default;
}

.edu-card:hover {
  background: var(--dark-surface);
  transform: translateY(-4px);
}

.edu-card__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.edu-card__cat {
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.edu-card__badge {
  font-size: 0.58rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--faded);
  border: 1px solid var(--border-subtle);
  padding: 0.2rem 0.6rem;
}

.edu-card__title {
  font-family: var(--font-display);
  font-size: 1.4rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--platinum);
  line-height: 1.1;
}

.edu-card__desc {
  font-size: 0.8rem;
  color: var(--muted);
  line-height: 1.7;
  flex: 1;
}

.edu-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-subtle);
}

.edu-card__duration {
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--faded);
}

.edu-card__link {
  color: var(--gold-pure);
  text-decoration: none;
  display: flex;
  align-items: center;
  transition: transform 0.3s ease;
}

.edu-card__link:hover {
  transform: translateX(4px);
}

/* Bottom */
.education__bottom {
  text-align: center;
}

.education__bottom-text {
  font-family: var(--font-serif);
  font-size: 1rem;
  color: var(--muted);
  font-style: italic;
  margin-bottom: 2rem;
}

.education__bottom-cta {
  display: inline-flex;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--platinum);
  text-decoration: none;
  border: 1px solid var(--border-subtle);
  padding: 0.9rem 2.5rem;
  transition: all 0.35s ease;
}

.education__bottom-cta:hover {
  border-color: var(--border-glow);
  color: var(--gold-pure);
}

@media (max-width: 900px) {
  .education__featured {
    grid-template-columns: 1fr;
  }
  .education__featured-visual {
    display: none;
  }
  .education__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .education__grid {
    grid-template-columns: 1fr;
  }
}
</style>
