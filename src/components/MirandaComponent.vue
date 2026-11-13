<template>
  <div class="miranda-page">
    <header class="topbar">
      <router-link to="/miranda">
        <img
          class="logo"
          src="../assets/IrisAndLight-logo-white.png"
          alt="Iris & Light"
        >
      </router-link>

      <a
        class="btn btn-ghost"
        href="https://app.acuityscheduling.com/schedule/8b7f3d65"
        target="_blank"
        rel="noopener"
      >
        Book a session
      </a>
    </header>

    <main id="main">
      <!-- Christmas announcement -->
      <div class="xmas-banner">
        Back at Westfield Miranda for a limited time only · Book before the Christmas rush
      </div>

      <!-- Hero -->
      <section class="hero">
        <div class="hero-content">
          <p class="eyebrow">
            Westfield Miranda · Here for a limited time only
          </p>

          <h1 class="hero-title">
            Your eye.<br>
            Turned into art.<br>
            <span class="hero-accent">Just in time for Christmas.</span>
          </h1>

          <p class="hero-sub">
            A unique, personalised artwork made from the one thing that's only ever been yours.
            A gift and a memory no one else can give. We're only in Miranda for a limited time,
            so book before the Christmas rush.
          </p>

          <div class="hero-actions">
            <a
              class="btn btn-primary"
              href="https://app.acuityscheduling.com/schedule/8b7f3d65"
              target="_blank"
              rel="noopener"
            >
              Book your session
            </a>

            <a class="btn btn-ghost" href="#prices">
              See prices
            </a>
          </div>
              <div class="trust-inner">
          <div class="trust-item">
            <p class="trust-figure">★5.0</p>
            <p class="trust-label">Google Rating</p>
          </div>

          <div class="trust-item">
            <p class="trust-figure">1,000+</p>
            <p class="trust-label">irises turned into art</p>
          </div>

          <div class="trust-item">
            <p class="trust-figure">From $79</p>
            <p class="trust-label">sessions from 10 minutes</p>
          </div>
        </div>
        </div>

        <div class="hero-media">
          <img :src="heroImage" alt="Close-up macro photograph of an iris">
        </div>
      </section>

      <!-- Christmas order deadline -->
      <section class="xmas-band">
        <div class="xmas-band-inner">
          <div>
            <h2 class="xmas-band-title">Book before the Xmas rush</h2>
            <p class="xmas-band-body">
              Weekend sessions in December fill fast. Order prints and artwork by
              <strong>22 December</strong> to have them ready to gift.
            </p>
          </div>

          <a
            class="btn btn-primary"
            href="https://app.acuityscheduling.com/schedule/8b7f3d65"
            target="_blank"
            rel="noopener"
          >
            Secure your spot
          </a>
        </div>
      </section>

      <!-- Trust strip -->
      <section class="trust">

      </section>

      <!-- Prices -->
      <section class="pricing" id="prices">
        <p class="section-eyebrow">Prices</p>
        <h2 class="section-title">Choose your experience.</h2>

        <div class="pricing-grid">
          <article class="price-card">
            <img
              :src="singlePortrait"
              alt="Single iris portrait artwork"
              loading="lazy"
            >

            <p class="price-meta">10 minutes</p>
            <h3 class="price-name">Iris Portrait Experience (Single)</h3>
            <p class="price-amount">From just $79</p>

            <p class="price-desc">
              Capture your iris and turn it into a piece of art. Perfect for individuals
              who want a unique portrait or gift.
            </p>

            <p class="price-best">Best for: gifts · socials · jewellery art</p>

            <a
              class="btn btn-ghost price-btn"
              href="https://app.acuityscheduling.com/schedule/8b7f3d65/appointment/90038056/calendar/13690722"
              target="_blank"
              rel="noopener"
            >
              Book Single
            </a>
          </article>

          <article class="price-card price-card--featured">
            <img
              :src="couplesInfinity"
              alt="Couples iris artwork"
              loading="lazy"
            >

            <p class="price-meta">
              20 minutes
              <span class="price-badge">Most popular gift</span>
            </p>

            <h3 class="price-name">Couples Iris Artwork Experience</h3>
            <p class="price-amount">
              From $158
              <span class="price-note">($79 per person)</span>
            </p>

            <p class="price-desc">
              A beautiful way to capture two irises together as a shared artwork.
              Popular with couples and anniversaries.
            </p>

            <p class="price-best">
              Best for: couples · siblings · parent &amp; child · gifts
            </p>

            <a
              class="btn btn-primary price-btn"
              href="https://app.acuityscheduling.com/schedule/8b7f3d65/appointment/90038355/calendar/13690722"
              target="_blank"
              rel="noopener"
            >
              Book Couples
            </a>
          </article>

          <article class="price-card">
            <img
              :src="familyGrid"
              alt="Family iris artwork"
              loading="lazy"
            >

            <p class="price-meta">20 minutes</p>
            <h3 class="price-name">Family Iris Artwork Experience</h3>
            <p class="price-amount">
              $158
              <span class="price-note">first couple + $59 per extra eye</span>
            </p>

            <p class="price-desc">
              A custom artwork featuring the irises of your family.
              Every eye in one piece of art.
            </p>

            <p class="price-best">
              Best for: parents with children · gift purchases · large framed prints
            </p>

            <a
              class="btn btn-ghost price-btn"
              href="https://app.acuityscheduling.com/schedule/8b7f3d65/appointment/90038478/calendar/13690722"
              target="_blank"
              rel="noopener"
            >
              Book Family
            </a>
          </article>
        </div>

        <p class="pricing-extras">
          <strong>Prints, artwork &amp; jewellery</strong> options available ·
          <strong>Bundles &amp; packages</strong> available. Ask us in studio.
        </p>
      </section>

      <!-- Why this is a Christmas gift -->
      <section class="gift">
        <p class="section-eyebrow">Why it's the gift this Christmas</p>
        <h2 class="section-title">No two are ever alike.</h2>

        <div class="gift-grid">
          <div class="gift-item">
            <h3>Unique</h3>
            <p>Your iris pattern is yours alone. No one else on earth has this artwork.</p>
          </div>

          <div class="gift-item">
            <h3>Personalised</h3>
            <p>
              Singles, couples or the whole family, each one hand-edited to bring out
              its true colour.
            </p>
          </div>

          <div class="gift-item">
            <h3>A memory</h3>
            <p>Time together in the studio, captured in a piece you keep for life.</p>
          </div>

          <div class="gift-item">
            <h3>Ready to gift</h3>
            <p>
              Gallery-quality wall art, acrylic pieces or wearable jewellery,
              ready to go under the tree.
            </p>
          </div>
        </div>
      </section>

      <!-- How it works -->
      <section class="process">
        <p class="section-eyebrow">How it works</p>
        <h2 class="section-title">Three steps. One irreplaceable piece.</h2>

        <ol class="process-list">
          <li class="process-item">
            <span class="process-index">1</span>
            <div>
              <h3>Capture</h3>
              <p>
                Specialised macro imaging reveals the incredible detail already living
                in your iris — no two are ever alike.
              </p>
            </div>
          </li>

          <li class="process-item">
            <span class="process-index">2</span>
            <div>
              <h3>Artistic editing</h3>
              <p>
                Each image is carefully refined by hand to bring out its true colour,
                texture and depth.
              </p>
            </div>
          </li>

          <li class="process-item">
            <span class="process-index">3</span>
            <div>
              <h3>Artwork</h3>
              <p>
                Choose how it lives — gallery-quality wall art, an acrylic piece,
                or a wearable you carry with you.
              </p>
            </div>
          </li>
        </ol>
      </section>


      <!-- Final CTA -->
      <section class="final-cta" id="book">
        <div class="final-cta-inner">
          <div class="final-cta-copy">
            <p class="eyebrow">Westfield Miranda · Limited time only</p>

            <h2 class="final-title">
              Your iris won't wait.<br>
              <span class="hero-accent">Neither will Christmas.</span>
            </h2>

            <p class="final-location">
              Find us on Level 1, right below the Apple Store. Follow the stairs down
              to our studio. Once we move on, this is your last chance to capture
              your iris here.
            </p>

            <p class="final-sub">Walk-ins welcome · appointments recommended</p>
          </div>

          <div class="final-cta-action">
            <a
              class="btn btn-primary btn-large"
              href="https://app.acuityscheduling.com/schedule/8b7f3d65"
              target="_blank"
              rel="noopener"
            >
              Book your session
            </a>

            <p class="final-sub">
              Single from $79 · Couples from $158 · Extra eye $59
            </p>
          </div>
        </div>
      </section>
    </main>

    <!-- Original footer retained -->
    <footer class="footer">
      <p>Iris &amp; Light — Miranda Westfield</p>
      <p class="footer-dim">Operated by Sociabl Pty Ltd</p>
    </footer>
  </div>
</template>


<script setup>
import { onMounted, onUnmounted } from 'vue'

import heroImage from '@/images/hero-dust-dissolve.jpg'
import singlePortrait from '@/images/single-portrait.jpg'
import diagonalDuo from '@/images/diagonal-duo.jpg'
import couplesInfinity from '@/images/couples-infinity.jpg'
import familyGrid from '@/images/family-grid.jpg'

// ResizeObserver — adjusts the topbar position dynamically
let bannerObserver

onMounted(() => {
  const banner = document.querySelector('.miranda-page .xmas-banner')

  if (banner) {
    const updateBannerHeight = () => {
      document.documentElement.style.setProperty(
        '--xmas-banner-height',
        `${banner.getBoundingClientRect().height}px`
      )
    }

    bannerObserver = new ResizeObserver(updateBannerHeight)
    bannerObserver.observe(banner)

    updateBannerHeight()
  }

  // TikTok Pixel — original implementation retained
  if (window.ttq) {
    window.ttq.page()
    return
  }

  window.TiktokAnalyticsObject = 'ttq'

  const ttq = window.ttq = window.ttq || []

  ttq.methods = [
    'page',
    'track',
    'identify',
    'instances',
    'debug',
    'on',
    'off',
    'once',
    'ready',
    'alias',
    'group',
    'enableCookie',
    'disableCookie',
    'holdConsent',
    'revokeConsent',
    'grantConsent'
  ]

  ttq.setAndDefer = function (t, e) {
    t[e] = function () {
      t.push([e].concat(Array.prototype.slice.call(arguments, 0)))
    }
  }

  for (let i = 0; i < ttq.methods.length; i++) {
    ttq.setAndDefer(ttq, ttq.methods[i])
  }

  ttq.instance = function (t) {
    const e = ttq._i[t] || []

    for (let n = 0; n < ttq.methods.length; n++) {
      ttq.setAndDefer(e, ttq.methods[n])
    }

    return e
  }

  ttq.load = function (e, n) {
    const r = 'https://analytics.tiktok.com/i18n/pixel/events.js'

    ttq._i = ttq._i || {}
    ttq._i[e] = []
    ttq._i[e]._u = r

    ttq._t = ttq._t || {}
    ttq._t[e] = +new Date()

    ttq._o = ttq._o || {}
    ttq._o[e] = n || {}

    const script = document.createElement('script')
    script.type = 'text/javascript'
    script.async = true
    script.src = `${r}?sdkid=${e}&lib=ttq`

    const firstScript = document.getElementsByTagName('script')[0]
    firstScript.parentNode.insertBefore(script, firstScript)
  }

  ttq.load('D98HBDRC77UBS5FS8LLG')
  ttq.page()
})

onUnmounted(() => {
  bannerObserver?.disconnect()

  document.documentElement.style.removeProperty('--xmas-banner-height')
})
</script>


<style>
.miranda-page {
  --ground: #080808;
  --ground-2: #191919;
  --ground-3: #241c18;
  --ink: #ffffff;
  --ink-dim: #b3a99c;
  --amber: #dab477;
  --amber-soft: #8c6a46;
  --steel: #7288a8;
  --border: rgba(244, 237, 227, 0.14);
  --radius-pill: 999px;
  --radius-card: 18px;
  --font-display: Helvetica, Arial, sans-serif;
  --font-body: Helvetica, Arial, sans-serif;
  --banner-height: 36px;


  background: var(--ground);
  color: var(--ink);
  font-family: var(--font-body);
  line-height: 1.6;
  overflow-x: hidden;
}

.miranda-page *,
.miranda-page *::before,
.miranda-page *::after {
  box-sizing: border-box;
}

.miranda-page img {
  max-width: 100%;
  display: block;
}

.miranda-page a {
  color: inherit;
}

.miranda-page h1,
.miranda-page h2,
.miranda-page h3 {
  text-wrap: balance;
  margin: 0;
}

.miranda-page p {
  margin: 0;
}

/* Buttons */
.miranda-page .btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-pill);
  padding: 0.85em 1.9em;
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
  border: 1px solid transparent;
  transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
  cursor: pointer;
  background-color: #ffffff;
}

.miranda-page .btn:hover {
  transform: translateY(-1px);
}

.miranda-page .btn:focus-visible {
  outline: 2px solid var(--amber);
  outline-offset: 3px;
}

.miranda-page .btn-primary {
  background: var(--amber);
  color: var(--ground);
}

.miranda-page .btn-ghost {
  background: transparent;
  color: var(--ink);
  border-color: var(--border);
}

.miranda-page .btn-ghost:hover {
  border-color: var(--ink-dim);
}

.miranda-page .btn-large {
  padding: 1.1em 2.6em;
  font-size: 1.05rem;
}

/* Header */
.miranda-page .topbar {
  position: fixed;
  top: var(--xmas-banner-height, 36px);
  left: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  min-height: 76px;
  padding: 0 clamp(1.25rem, 4vw, 3rem);
  background: rgba(0, 0, 0, 0.4);
  backdrop-filter: blur(10px);
}

.miranda-page .logo {
  height: 52px;
  width: auto;
  z-index: 21;
}

.miranda-page .wordmark {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.15rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.miranda-page .amp {
  color: var(--amber);
  font-weight: 400;
}

/* Announcement banner */
.miranda-page .xmas-banner {
  position: fixed;
  width: 100%;
  top: 0;
  z-index: 30;
  background: var(--amber);
  color: var(--ground);
  text-align: center;
  padding: 0.55rem 1.25rem;
  font-family: var(--font-body);
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.04em;
}

/* Shared headings */
.miranda-page .eyebrow {
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 0.78rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--amber);
}

.miranda-page .section-eyebrow {
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 0.75rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--amber);
  margin-bottom: 0.9rem;
}

.miranda-page .section-title {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(2rem, 5vw, 3.2rem);
  line-height: 1.05;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  color: #ffffff;
}

/* Hero */
.miranda-page .hero {
  position: relative;
  min-height: 650px;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 0.95fr);
  align-items: center;
  gap: clamp(2rem, 5vw, 5rem);
  padding: 145px clamp(1.25rem, 4vw, 3rem) 5rem;
  background: var(--ground);
}

.miranda-page .hero-content {
  position: relative;
  max-width: 650px;
}

.miranda-page .hero-title {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: clamp(2.6rem, 5.5vw, 5rem);
  line-height: 0.98;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  margin: 0.8rem 0 1.1rem;
  color: #ffffff;
}

.miranda-page .hero-accent {
  color: var(--amber);
}

.miranda-page .hero-sub {
  font-size: clamp(1rem, 1.4vw, 1.12rem);
  color: #c4c4c4;
  max-width: 48ch;
  margin-bottom: 1.7rem;
}

.miranda-page .hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.miranda-page .hero-media {
  width: 100%;
  aspect-ratio: 1 / 1;
  overflow: hidden;
  border-radius: 18px;
  border: 1px solid var(--border);
  background: var(--ground-2);
}

.miranda-page .hero-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Original statement */
.miranda-page .statement {
  padding: clamp(3.5rem, 7vw, 5.5rem) clamp(1.25rem, 4vw, 3rem);
  text-align: center;
  border-bottom: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.4rem;
}

.miranda-page .statement-icon {
  color: var(--amber);
}

.miranda-page .statement-text {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  line-height: 1.15;
  text-transform: uppercase;
  max-width: 20ch;
  letter-spacing: -0.005em;
  color: #ffffff;
}

/* Christmas urgency band */
.miranda-page .xmas-band {
  background: var(--ground-2);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  padding: clamp(2.25rem, 5vw, 3rem) clamp(1.25rem, 4vw, 3rem);
}

.miranda-page .xmas-band-inner {
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  align-items: center;
  justify-content: space-between;
}

.miranda-page .xmas-band-inner > div {
  flex: 1 1 420px;
  min-width: 0;
}

.miranda-page .xmas-band-title {
  font-family: var(--font-display);
  text-transform: uppercase;
  font-weight: 800;
  font-size: clamp(1.6rem, 3.6vw, 2.4rem);
  line-height: 1.05;
  color: #ffffff;
  margin: 0 0 0.5rem;
}

.miranda-page .xmas-band-body {
  color: #c4c4c4;
  font-size: 1.05rem;
  margin: 0;
}

.miranda-page .xmas-band-body strong {
  color: var(--amber);
}

/* Trust strip */
.miranda-page .trust {
  border-bottom: 1px solid var(--border);
  background: var(--ground-2);
}

.miranda-page .trust-inner {
  margin: 0 auto;
  padding-top: 50px;
  display: flex;
  gap: 30px;
  flex-wrap: wrap;
  text-align: left;
}

.miranda-page .trust-item {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  width: 25%;
}

.miranda-page .trust-stars {
  color: var(--amber);
  font-size: 1.1rem;
  letter-spacing: 0.15em;
}

.miranda-page .trust-figure {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 2rem;
  font-variant-numeric: tabular-nums;
  color: #ffffff;
}

.miranda-page .trust-figure .unit {
  font-size: 1rem;
  color: #ffffff;
  margin-left: 0.2em;
}

.miranda-page .trust-label {
  font-size: 0.82rem;
  color: #9c9c9c;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.miranda-page .trust-divider {
  width: 1px;
  height: 38px;
  background: var(--border);
}

/* Pricing */
.miranda-page .pricing {
  margin: 0 auto;
  padding: clamp(4rem, 9vw, 7rem) clamp(1.25rem, 4vw, 3rem) clamp(2rem, 5vw, 3rem);
}

.miranda-page .pricing-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
  margin-top: 2.5rem;
}

.miranda-page .price-card {
  background: var(--ground-2);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  min-width: 0;
  transition: all 0.3s ease-in-out;
}

.miranda-page .price-card:hover {
  background: rgba(150, 150, 150, 0.18);
}

.miranda-page .price-card > img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 0.5rem;
}

.miranda-page .price-card--featured {
  border: 2px solid var(--amber);
}

.miranda-page .price-meta {
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #9c9c9c;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  align-items: center;
}

.miranda-page .price-badge {
  background: var(--amber);
  color: var(--ground);
  border-radius: var(--radius-pill);
  padding: 0.2rem 0.6rem;
  letter-spacing: 0.06em;
}

.miranda-page .price-name {
  font-size: 1.25rem;
  font-weight: 800;
  color: #ffffff;
  margin: 0;
}

.miranda-page .price-amount {
  font-family: var(--font-display);
  font-size: clamp(1.55rem, 2.3vw, 2rem);
  font-weight: 800;
  color: #ffffff;
  margin: 0;
  line-height: 1.1;
}

.miranda-page .price-note {
  font-family: var(--font-body);
  font-size: 0.88rem;
  font-weight: 500;
  color: #9c9c9c;
}

.miranda-page .price-desc {
  color: #c4c4c4;
  font-size: 0.95rem;
  line-height: 1.5;
  margin: 0;
}

.miranda-page .price-best {
  color: #9c9c9c;
  font-size: 0.85rem;
  margin: 0;
  flex-grow: 1;
}

.miranda-page .price-btn {
  width: 100%;
  margin-top: 0.5rem;
  box-sizing: border-box;
}

.miranda-page .pricing-extras {
  margin: 1.5rem 0 0;
  padding: 1.1rem 1.4rem;
  border: 1px solid var(--border);
  border-radius: 16px;
  color: #c4c4c4;
  font-size: 1rem;
}

.miranda-page .pricing-extras strong {
  color: #ffffff;
}

/* Christmas gift reasons */
.miranda-page .gift {
  margin: 0 auto;
  padding: clamp(2rem, 5vw, 3rem) clamp(1.25rem, 4vw, 3rem) clamp(3rem, 7vw, 5rem);
}

.miranda-page .gift-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 1.25rem;
  margin-top: 2.5rem;
}

.miranda-page .gift-item {
  background: var(--ground-2);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 1.5rem;
}

.miranda-page .gift-item h3 {
  color: #ffffff;
  font-size: 1.25rem;
  font-weight: 800;
  margin: 0 0 0.5rem;
}

.miranda-page .gift-item p {
  color: #c4c4c4;
  font-size: 1rem;
  line-height: 1.5;
  margin: 0;
}

/* How it works */
.miranda-page .process {
  padding: clamp(4rem, 9vw, 7rem) clamp(1.25rem, 4vw, 3rem);
  margin: 0 auto;
}

.miranda-page .process-list {
  list-style: none;
  margin: 2.6rem 0 0;
  padding: 0;
  display: grid;
  gap: 2.4rem;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.miranda-page .process-item {
  display: flex;
  gap: 1.1rem;
  align-items: flex-start;
}

.miranda-page .process-index {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.3rem;
  color: var(--ground);
  background-color: var(--amber);
  border: 1px solid var(--border);
  border-radius: 50%;
  width: 2.4rem;
  height: 2.4rem;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.miranda-page .process-item h3 {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.05rem;
  text-transform: uppercase;
  letter-spacing: 0.02em;
  margin-bottom: 0.5rem;
  color: #ffffff;
}

.miranda-page .process-item p {
  color: #9c9c9c;
  font-size: 0.94rem;
}

/* Testimonials */
.miranda-page .testimonials-section {
  background: var(--ground-2);
  padding: clamp(2.5rem, 5vw, 4rem) clamp(1.25rem, 4vw, 3rem);
}

.miranda-page .testimonials-section > .section-eyebrow {
  margin: 0 auto 1.5rem;
}

.miranda-page .testimonials {
  margin: 0 auto;
  display: grid;
  gap: 60px;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.miranda-page .testimonial {
  margin: 0;
}

.miranda-page .testimonial p {
  font-size: 1rem;
  color: var(--ink);
  font-style: normal;
  margin-bottom: 0.7rem;
}

.miranda-page .testimonial cite {
  font-style: normal;
  font-size: 0.8rem;
  color: #9c9c9c;
  letter-spacing: 0.03em;
}

/* Original gallery retained */
.miranda-page .gallery {
  padding: clamp(4rem, 9vw, 7rem) clamp(1.25rem, 4vw, 3rem);
  background: var(--ground);
}

.miranda-page .gallery > .section-eyebrow,
.miranda-page .gallery > .section-title {
  max-width: 1040px;
  margin-left: auto;
  margin-right: auto;
}

.miranda-page .gallery-grid {
  max-width: 1180px;
  margin: 2.6rem auto 0;
  display: grid;
  gap: 1.1rem;
  grid-template-columns: repeat(6, 1fr);
  grid-template-areas:
    "single single single duo duo duo"
    "family family infinity infinity infinity infinity";
}

.miranda-page .g-single {
  grid-area: single;
}

.miranda-page .g-duo {
  grid-area: duo;
}

.miranda-page .g-infinity {
  grid-area: infinity;
}

.miranda-page .g-family {
  grid-area: family;
}

.miranda-page .g-item {
  position: relative;
  margin: 0;
  border-radius: var(--radius-card);
  overflow: hidden;
  border: 1px solid var(--border);
  aspect-ratio: 4 / 3;
}

.miranda-page .g-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.miranda-page .g-item:hover img {
  transform: scale(1.04);
}

.miranda-page .g-item figcaption {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 1.1rem 1.2rem;
  font-size: 0.82rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  background: linear-gradient(180deg, transparent, rgba(17, 13, 11, 0.85));
  color: #ffffff;
}

/* Original Miranda urgency section retained */
.miranda-page .urgency {
  padding: clamp(4.5rem, 10vw, 8rem) clamp(1.25rem, 4vw, 3rem);
  background:
    radial-gradient(ellipse 120% 80% at 20% 0%, rgba(206, 138, 70, 0.10), transparent 60%),
    radial-gradient(ellipse 120% 80% at 100% 100%, rgba(114, 136, 168, 0.10), transparent 60%);
}

.miranda-page .urgency-inner {
  max-width: 640px;
  margin: 0 auto;
  text-align: center;
}

.miranda-page .urgency-body {
  color: #9c9c9c;
  font-size: 1.05rem;
  margin: 1.5rem auto 2.2rem;
  max-width: 52ch;
}

/* Final CTA */
.miranda-page .final-cta {
  padding: clamp(4rem, 9vw, 7rem) clamp(1.25rem, 4vw, 3rem);
  border-top: 1px solid var(--border);
}

.miranda-page .final-cta-inner {
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(260px, 0.7fr);
  align-items: center;
  gap: 3rem;
}

.miranda-page .final-title {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: clamp(2.6rem, 6vw, 4.6rem);
  line-height: 0.98;
  text-transform: uppercase;
  margin: 0.9rem 0 1.5rem;
  color: #ffffff;
}

.miranda-page .final-location {
  color: #c4c4c4;
  max-width: 58ch;
  font-size: 0.95rem;
}

.miranda-page .final-sub {
  margin-top: 1.1rem;
  color: #9c9c9c;
  font-size: 0.85rem;
  letter-spacing: 0.03em;
}

.miranda-page .final-cta-action {
  text-align: center;
}

.miranda-page .final-cta-action .btn {
  width: 100%;
}

/* Footer — original content and styling retained */
.miranda-page .footer {
  padding: 2.4rem clamp(1.25rem, 4vw, 3rem) 3rem;
  text-align: center;
  color: #9c9c9c;
  font-size: 0.82rem;
  border-top: 1px solid var(--border);
}

.miranda-page .footer p {
  margin: 0.2rem 0;
}

.miranda-page .footer-dim {
  opacity: 0.7;
}

/* Responsive */
@media (max-width: 900px) {
  .miranda-page .pricing-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .miranda-page .price-card--featured {
    grid-column: span 2;
  }

  .miranda-page .gift-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .miranda-page .hero {
    gap: 2rem;
  }

  .miranda-page .hero-title {
    font-size: clamp(2.5rem, 6vw, 4rem);
  }
}

@media (max-width: 768px) {
  .miranda-page .topbar {
    top: var(--xmas-banner-height, 36px);
    min-height: 68px;
  }

  .miranda-page .logo {
    height: 44px;
  }

  .miranda-page .hero {
    grid-template-columns: 1fr;
    min-height: auto;
    padding-top: 130px;
    padding-bottom: 3rem;
    gap: 2rem;
  }

  .miranda-page .hero-title {
    font-size: clamp(2.5rem, 10vw, 4rem);
  }

  .miranda-page .hero-media {
    aspect-ratio: 4 / 3;
  }

  .miranda-page .hero-actions {
    width: 100%;
  }

  .miranda-page .hero-actions .btn {
    flex: 1;
  }

  .miranda-page .trust-item {
    width: 100%;
  }

  .miranda-page .trust-divider {
    display: none;
  }

  .miranda-page .pricing-grid {
    grid-template-columns: 1fr;
  }

  .miranda-page .price-card--featured {
    grid-column: auto;
  }

  .miranda-page .gift-grid {
    grid-template-columns: 1fr 1fr;
  }

  .miranda-page .process-list {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .miranda-page .testimonials {
    grid-template-columns: 1fr;
    gap: 1.75rem;
  }

  .miranda-page .gallery-grid {
    grid-template-columns: 1fr;
    grid-template-areas:
      "single"
      "duo"
      "infinity"
      "family";
  }

  .miranda-page .final-cta-inner {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .miranda-page .final-cta-action {
    text-align: left;
  }
}

@media (max-width: 480px) {
  .miranda-page .xmas-banner {
    font-size: 0.68rem;
    padding: 0.55rem 0.75rem;
  }

  .miranda-page .topbar .btn {
    padding: 0.7em 1.1em;
    font-size: 0.82rem;
  }

  .miranda-page .hero-actions {
    flex-direction: column;
  }

  .miranda-page .hero-actions .btn {
    width: 100%;
  }

  .miranda-page .gift-grid {
    grid-template-columns: 1fr;
  }

  .miranda-page .xmas-band-inner > div {
    flex-basis: 100%;
  }

  .miranda-page .xmas-band-inner > .btn {
    width: 100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .miranda-page .btn,
  .miranda-page .g-item img {
    transition: none;
  }
}
</style>
