<template>
  <div class="marquee-wrap" :class="wrapClass" ref="wrapEl">
    <div class="marquee" ref="marqueeEl">
      <div class="marquee__track" ref="trackEl">
        <span v-for="n in 3" :key="n" class="marquee__group">
          <template v-for="item in items" :key="item">
            <span class="marquee__word">{{ item }}</span>
            <span class="marquee__sep">✦</span>
          </template>
        </span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const props = defineProps({
  direction: { type: String, default: 'left' }, // 'left' | 'right'
  speed: { type: Number, default: 60 },          // px/sec base speed
  variant: { type: String, default: 'default' }, // 'default' | 'gold' | 'dim'
  items: {
    type: Array,
    default: () => [
      'Build Wealth', 'Build Strength', 'Build Discipline',
      'Elite Mindset', 'High Performance', 'Self Mastery',
    ],
  },
})

const wrapEl = ref(null)
const trackEl = ref(null)
let tw = null
let velocity = 0
let baseSpeed = computed(() => props.direction === 'right' ? -props.speed : props.speed)

const wrapClass = computed(() => ({
  [`marquee-wrap--${props.variant}`]: true,
}))

onMounted(() => {
  const el = trackEl.value
  const totalWidth = el.scrollWidth / 3 // one group width

  tw = gsap.to(el, {
    x: props.direction === 'right' ? totalWidth : -totalWidth,
    duration: totalWidth / props.speed,
    ease: 'none',
    repeat: -1,
    modifiers: {
      x: gsap.utils.unitize(x => parseFloat(x) % totalWidth),
    }
  })

  // Speed up/slow down with scroll velocity
  ScrollTrigger.create({
    onUpdate(self) {
      const vel = self.getVelocity()
      gsap.to(tw, {
        timeScale: 1 + Math.abs(vel) * 0.003,
        duration: 0.5,
        ease: 'power2.out',
        overwrite: true,
      })
    }
  })
})

onUnmounted(() => {
  if (tw) tw.kill()
})
</script>

<style scoped>
.marquee-wrap {
  position: relative;
  padding: 1.4rem 0;
  overflow: hidden;
  border-top: 1px solid var(--border-subtle);
  border-bottom: 1px solid var(--border-subtle);
  background: var(--void);
}

.marquee-wrap--gold {
  background: linear-gradient(90deg, var(--void), rgba(212,175,55,0.04), var(--void));
}

.marquee-wrap--dim {
  background: var(--obsidian-mid);
  border-color: transparent;
}

.marquee {
  white-space: nowrap;
  will-change: transform;
}

.marquee__track {
  display: inline-flex;
  align-items: center;
  gap: 0;
  will-change: transform;
}

.marquee__group {
  display: inline-flex;
  align-items: center;
  gap: 2rem;
  padding-right: 2rem;
}

.marquee__word {
  font-family: var(--font-display);
  font-size: 0.95rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--faded);
  white-space: nowrap;

  .marquee-wrap--gold & {
    color: var(--gold-dim);
  }
}

.marquee__sep {
  color: var(--gold-pure);
  opacity: 0.35;
  font-size: 0.6rem;
  flex-shrink: 0;
}
</style>
