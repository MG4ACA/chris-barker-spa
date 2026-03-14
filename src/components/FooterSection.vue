<template>
  <footer class="footer" ref="footerEl">
    <div class="footer__top">
      <div class="container">
        <div class="footer__grid">
          <!-- Brand -->
          <div class="footer__brand">
            <div class="footer__logo">
              <span class="footer__logo-text">CBA</span>
              <span class="footer__logo-sub">Chris Barker Academy</span>
            </div>
            <p class="footer__tagline">
              Wealth. Strength. Discipline.<br />
              <em>The three pillars of power.</em>
            </p>
            <div class="footer__social">
              <a href="#" class="footer__social-link" aria-label="Instagram">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="2" y="2" width="20" height="20" rx="5"/>
                  <circle cx="12" cy="12" r="4.5"/>
                  <circle cx="17.5" cy="6.5" r="0.5" fill="currentColor"/>
                </svg>
              </a>
              <a href="#" class="footer__social-link" aria-label="YouTube">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M22.54 6.42a2.78 2.78 0 0 0-1.95-1.95C18.88 4 12 4 12 4s-6.88 0-8.59.47A2.78 2.78 0 0 0 1.46 6.42 29 29 0 0 0 1 12a29 29 0 0 0 .46 5.58 2.78 2.78 0 0 0 1.95 1.95C5.12 20 12 20 12 20s6.88 0 8.59-.47a2.78 2.78 0 0 0 1.95-1.95A29 29 0 0 0 23 12a29 29 0 0 0-.46-5.58z"/>
                  <polygon points="9.75,15.02 15.5,12 9.75,8.98 9.75,15.02" fill="currentColor" stroke="none"/>
                </svg>
              </a>
              <a href="#" class="footer__social-link" aria-label="X / Twitter">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
                </svg>
              </a>
            </div>
          </div>

          <!-- Links -->
          <div class="footer__col">
            <h4 class="footer__col-title">Academy</h4>
            <ul class="footer__links">
              <li><a href="#pillars">The Three Pillars</a></li>
              <li><a href="#transformation">Our Philosophy</a></li>
              <li><a href="#education">Programmes</a></li>
              <li><a href="#join">Join Now</a></li>
            </ul>
          </div>

          <div class="footer__col">
            <h4 class="footer__col-title">Pillars</h4>
            <ul class="footer__links">
              <li><a href="#pillars">Build Wealth</a></li>
              <li><a href="#pillars">Build Strength</a></li>
              <li><a href="#pillars">Build Discipline</a></li>
              <li><a href="#education">The Blueprint</a></li>
            </ul>
          </div>

          <div class="footer__col">
            <h4 class="footer__col-title">Manifesto</h4>
            <blockquote class="footer__quote">
              "You don't drift into excellence.<br />
              You build it. Deliberately.<br />
              Relentlessly."
            </blockquote>
            <span class="footer__quote-attr">— Chris Barker</span>
          </div>
        </div>
      </div>
    </div>

    <div class="footer__bottom">
      <div class="container">
        <div class="footer__bottom-inner">
          <span class="footer__copy">© {{ currentYear }} Chris Barker Academy. All rights reserved.</span>
          <div class="footer__legal">
            <a href="#">Privacy Policy</a>
            <span>·</span>
            <a href="#">Terms of Use</a>
          </div>
        </div>
      </div>
    </div>

    <!-- Giant watermark text -->
    <div class="footer__watermark">CBA</div>
  </footer>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const footerEl = ref(null)
const currentYear = new Date().getFullYear()

onMounted(() => {
  gsap.from(footerEl.value, {
    opacity: 0, y: 40, duration: 1.2, ease: 'power3.out',
    scrollTrigger: {
      trigger: footerEl.value,
      start: 'top 90%',
    }
  })
})
</script>

<style scoped>
.footer {
  position: relative;
  background: var(--void);
  overflow: hidden;
}

.footer__top {
  padding: var(--space-xl) 0;
  border-top: 1px solid var(--border-subtle);
}

.footer__grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.footer__logo {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  margin-bottom: 1.5rem;
}

.footer__logo-text {
  font-family: var(--font-display);
  font-size: 2.5rem;
  color: var(--gold-pure);
  letter-spacing: 0.15em;
  line-height: 1;
}

.footer__logo-sub {
  font-size: 0.58rem;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: var(--muted);
}

.footer__tagline {
  font-family: var(--font-serif);
  font-size: 0.9rem;
  color: var(--muted);
  line-height: 1.8;
  margin-bottom: 2rem;
}

.footer__tagline em {
  color: var(--faded);
}

.footer__social {
  display: flex;
  gap: 1rem;
}

.footer__social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 38px;
  height: 38px;
  color: var(--faded);
  border: 1px solid var(--border-subtle);
  transition: all 0.3s ease;
}

.footer__social-link:hover {
  color: var(--gold-pure);
  border-color: var(--border-glow);
  background: var(--gold-ghost);
}

.footer__col-title {
  font-family: var(--font-body);
  font-size: 0.62rem;
  font-weight: 600;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gold-pure);
  margin-bottom: 1.5rem;
}

.footer__links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.footer__links a {
  font-size: 0.82rem;
  color: var(--faded);
  text-decoration: none;
  transition: color 0.3s ease;
  letter-spacing: 0.02em;
}

.footer__links a:hover {
  color: var(--platinum);
}

.footer__quote {
  font-family: var(--font-serif);
  font-size: 0.9rem;
  font-style: italic;
  color: var(--muted);
  line-height: 1.85;
  border-left: 1px solid var(--gold-dim);
  padding-left: 1.2rem;
  margin-bottom: 1rem;
}

.footer__quote-attr {
  font-size: 0.62rem;
  letter-spacing: 0.2em;
  color: var(--faded);
  text-transform: uppercase;
}

.footer__bottom {
  padding: 1.5rem 0;
  border-top: 1px solid var(--border-subtle);
}

.footer__bottom-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.footer__copy {
  font-size: 0.7rem;
  color: var(--faded);
  letter-spacing: 0.05em;
}

.footer__legal {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  font-size: 0.7rem;
  color: var(--faded);
}

.footer__legal a {
  color: var(--faded);
  text-decoration: none;
  transition: color 0.3s ease;
}

.footer__legal a:hover {
  color: var(--muted);
}

.footer__watermark {
  position: absolute;
  bottom: -1rem;
  right: -1rem;
  font-family: var(--font-display);
  font-size: clamp(8rem, 20vw, 22rem);
  color: rgba(255, 255, 255, 0.015);
  line-height: 1;
  pointer-events: none;
  user-select: none;
  letter-spacing: 0.05em;
}

@media (max-width: 1000px) {
  .footer__grid {
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
  }
  .footer__brand {
    grid-column: 1 / -1;
  }
}

@media (max-width: 600px) {
  .footer__grid {
    grid-template-columns: 1fr;
  }
  .footer__bottom-inner {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
}
</style>
