<template>
  <section class="email" id="join" ref="sectionEl">
    <!-- Cinematic background -->
    <div class="email__bg">
      <div class="email__bg-radial"></div>
      <div class="email__bg-lines"></div>
    </div>

    <div class="container">
      <div class="email__inner" ref="innerEl">
        <!-- Left — copy -->
        <div class="email__copy">
          <div class="email__tag">The Decisive Moment</div>

          <h2 class="email__headline" ref="headlineEl">
            <span class="clip-reveal"><span class="inner">The majority</span></span>
            <span class="clip-reveal"><span class="inner email__headline--muted">watches.</span></span>
            <span class="clip-reveal email__headline-gap"><span class="inner email__headline--gold">The disciplined</span></span>
            <span class="clip-reveal"><span class="inner email__headline--gold">build.</span></span>
          </h2>

          <p class="email__sub" ref="subEl">
            Join thousands of high-performers receiving weekly intelligence on wealth, 
            strength, and discipline. No noise. No motivational fluff. 
            Only what moves the needle.
          </p>

          <!-- Trust indicators -->
          <div class="email__trust" ref="trustEl">
            <div class="email__trust-item">
              <span class="email__trust-dot"></span>
              Weekly strategic dispatches
            </div>
            <div class="email__trust-item">
              <span class="email__trust-dot"></span>
              Exclusive member content
            </div>
            <div class="email__trust-item">
              <span class="email__trust-dot"></span>
              First access to programmes
            </div>
          </div>
        </div>

        <!-- Right — form -->
        <div class="email__form-wrap" ref="formWrapEl">
          <div class="email__form-header">
            <span class="email__form-count">12,400+</span>
            <span class="email__form-label">disciplined members</span>
          </div>

          <form class="email__form" @submit.prevent="handleSubmit">
            <div class="email__field" :class="{ 'email__field--focused': nameFocused }">
              <label class="email__label">Full Name</label>
              <input
                id="email-name"
                type="text"
                class="email__input"
                placeholder="Your name"
                v-model="form.name"
                @focus="nameFocused = true"
                @blur="nameFocused = false"
                required
              />
            </div>

            <div class="email__field" :class="{ 'email__field--focused': emailFocused }">
              <label class="email__label">Email Address</label>
              <input
                id="email-address"
                type="email"
                class="email__input"
                placeholder="your@email.com"
                v-model="form.email"
                @focus="emailFocused = true"
                @blur="emailFocused = false"
                required
              />
            </div>

            <Transition name="success">
              <div v-if="submitted" class="email__success">
                <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                  <circle cx="10" cy="10" r="9" stroke="#d4af37" stroke-width="1"/>
                  <path d="M6 10l3 3 5-5" stroke="#d4af37" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                You're in. Welcome to the disciplined few.
              </div>
            </Transition>

            <button v-if="!submitted" type="submit" class="email__submit" id="email-submit">
              <span>Join the Disciplined Few</span>
              <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                <path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
          </form>

          <p class="email__disclaimer">No spam. Unsubscribe anytime. Your data stays yours.</p>
        </div>
      </div>
    </div>

    <!-- Side text decorations -->
    <div class="email__side-deco email__side-deco--left">WEALTH · STRENGTH · DISCIPLINE</div>
    <div class="email__side-deco email__side-deco--right">WEALTH · STRENGTH · DISCIPLINE</div>
  </section>
</template>

<script setup>
import { ref, onMounted, reactive } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionEl = ref(null)
const innerEl = ref(null)
const headlineEl = ref(null)
const subEl = ref(null)
const trustEl = ref(null)
const formWrapEl = ref(null)

const nameFocused = ref(false)
const emailFocused = ref(false)
const submitted = ref(false)

const form = reactive({ name: '', email: '' })

const handleSubmit = () => {
  if (!form.name || !form.email) return
  submitted.value = true
}

onMounted(() => {
  const lines = headlineEl.value.querySelectorAll('.inner')
  const tl = gsap.timeline({
    scrollTrigger: { trigger: sectionEl.value, start: 'top 70%' }
  })

  tl.from('.email__tag', { opacity: 0, y: 20, duration: 0.7 })
  tl.from(lines, { y: '110%', duration: 1, stagger: 0.1, ease: 'power4.out' }, '-=0.3')
  tl.from(subEl.value, { opacity: 0, y: 30, duration: 0.9, ease: 'power3.out' }, '-=0.4')
  tl.from(trustEl.value.children, {
    opacity: 0, x: -20, duration: 0.6, stagger: 0.1, ease: 'power3.out'
  }, '-=0.3')
  tl.from(formWrapEl.value, {
    opacity: 0, x: 50, duration: 1.1, ease: 'power3.out'
  }, '<-0.6')
})
</script>

<style scoped>
.email {
  position: relative;
  padding: var(--space-2xl) 0;
  background: var(--obsidian);
  overflow: hidden;
}

.email__bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.email__bg-radial {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 70% 80% at 50% 50%, rgba(212, 175, 55, 0.05) 0%, transparent 65%);
}

.email__bg-lines {
  position: absolute;
  inset: 0;
  background-image: linear-gradient(rgba(212, 175, 55, 0.025) 1px, transparent 1px),
                    linear-gradient(90deg, rgba(212, 175, 55, 0.025) 1px, transparent 1px);
  background-size: 60px 60px;
}

.email__inner {
  display: grid;
  grid-template-columns: 1fr 480px;
  gap: 6rem;
  align-items: center;
  position: relative;
  z-index: 1;
}

.email__tag {
  font-size: 0.65rem;
  font-weight: 500;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--gold-pure);
  margin-bottom: 2rem;
}

.email__headline {
  font-family: var(--font-display);
  font-size: clamp(3rem, 6vw, 6.5rem);
  line-height: 0.9;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  color: var(--platinum);
  margin-bottom: 2.5rem;
}

.email__headline .clip-reveal {
  display: block;
  overflow: hidden;
}

.email__headline-gap {
  margin-top: 0.4em;
}

.email__headline--muted {
  color: var(--faded);
}

.email__headline--gold {
  background: linear-gradient(135deg, var(--gold-light), var(--gold-pure));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.email__sub {
  font-family: var(--font-serif);
  font-size: 1rem;
  color: var(--muted);
  line-height: 1.85;
  margin-bottom: 3rem;
  max-width: 440px;
}

.email__trust {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.email__trust-item {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  font-size: 0.78rem;
  color: var(--faded);
  letter-spacing: 0.04em;
}

.email__trust-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--gold-pure);
  flex-shrink: 0;
}

/* Form */
.email__form-wrap {
  background: var(--dark-card);
  border: 1px solid var(--border-subtle);
  padding: 3rem;
  position: relative;
}

.email__form-wrap::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--gold-dim), var(--gold-pure), var(--gold-dim));
}

.email__form-header {
  display: flex;
  align-items: baseline;
  gap: 0.6rem;
  margin-bottom: 2.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--border-subtle);
}

.email__form-count {
  font-family: var(--font-display);
  font-size: 2rem;
  color: var(--gold-pure);
  line-height: 1;
}

.email__form-label {
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--muted);
}

.email__form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.email__field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  position: relative;
}

.email__field::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 1px;
  background: var(--gold-pure);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.3s ease;
}

.email__field--focused::after {
  transform: scaleX(1);
}

.email__label {
  font-size: 0.6rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--muted);
  font-weight: 500;
}

.email__input {
  background: transparent;
  border: none;
  border-bottom: 1px solid var(--border-subtle);
  padding: 0.7rem 0;
  color: var(--platinum);
  font-family: var(--font-body);
  font-size: 0.95rem;
  font-weight: 300;
  outline: none;
  transition: border-color 0.3s ease;
  width: 100%;
}

.email__input::placeholder {
  color: var(--faded);
}

.email__submit {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.8rem;
  background: var(--gold-pure);
  color: var(--void);
  border: none;
  padding: 1.1rem 2rem;
  font-family: var(--font-body);
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  cursor: pointer;
  width: 100%;
  margin-top: 0.5rem;
  transition: all 0.35s var(--ease-power);
  position: relative;
  overflow: hidden;
}

.email__submit::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gold-light);
  transform: translateX(-100%);
  transition: transform 0.4s var(--ease-power);
}

.email__submit:hover::before {
  transform: translateX(0);
}

.email__submit span,
.email__submit svg {
  position: relative;
  z-index: 1;
}

.email__submit:hover {
  box-shadow: 0 15px 40px rgba(212, 175, 55, 0.4);
  transform: translateY(-2px);
}

.email__success {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  color: var(--gold-pure);
  font-size: 0.82rem;
  font-family: var(--font-serif);
  font-style: italic;
  padding: 1.2rem 0;
}

.success-enter-active {
  transition: all 0.6s var(--ease-cinematic);
}

.success-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.email__disclaimer {
  font-size: 0.62rem;
  color: var(--faded);
  text-align: center;
  margin-top: 1.2rem;
  letter-spacing: 0.08em;
}

/* Side decorations */
.email__side-deco {
  position: absolute;
  top: 50%;
  font-size: 0.6rem;
  letter-spacing: 0.4em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.04);
  font-weight: 600;
  white-space: nowrap;
  user-select: none;
}

.email__side-deco--left {
  left: -4rem;
  transform: translateY(-50%) rotate(-90deg);
  transform-origin: center;
}

.email__side-deco--right {
  right: -4rem;
  transform: translateY(-50%) rotate(90deg);
  transform-origin: center;
}

@media (max-width: 1000px) {
  .email__inner {
    grid-template-columns: 1fr;
    gap: 4rem;
  }
  .email__side-deco { display: none; }
}
</style>
