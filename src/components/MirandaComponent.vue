<template>
  <div class="il">
    <div class="bar">
      Our Miranda pop-up has finished. Next Sydney location coming soon.
    </div>

    <header class="wrap header">
      <a href="https://www.irisandlight.ai/">
        <img
          class="logo"
          src="https://www.irisandlight.ai/assets/IrisAndLight-logo-white-CduCkmal.png"
          alt="Iris & Light"
        >
      </a>

      <a class="btn" href="https://shop.irisandlight.ai">
        Shop prints & frames
      </a>
    </header>

    <main>
      <section class="hero wrap">
        <div class="hero-content">
          <h1>
            THANK YOU,<br>
            <span>MIRANDA.</span>
          </h1>

          <p>
            Our Miranda pop-up has finished. Thank you to everyone
            who visited. Our next Sydney location is coming soon.
            You can still order wall art and jewellery online.
          </p>

          <div class="actions">
            <a class="btn solid" href="https://shop.irisandlight.ai" target="_blank"
>
              Visit the online shop
            </a>

            <a
              class="btn"
              href="https://www.instagram.com/irisandlight.ai/"
              target="_blank"
              rel="noopener noreferrer"
            >
              Follow us on Instagram
            </a>
          </div>
        </div>

        <img
          class="hero-image"
          src="https://www.irisandlight.ai/assets/hero-dust-dissolve-LmATc-lC.jpg"
          alt="Close-up macro photograph of an iris"
        >
      </section>

      <section class="info">
        <div class="wrap info-grid">

          <div>
            <h2>Still waiting on artwork?</h2>
            <p>
              We’re working on it and will be in touch by email.
              You can reach us any time at
              <a href="mailto:hello@irisandlight.ai" target="_blank"
>
                hello@irisandlight.ai
              </a>.
            </p>
          </div>

          <div>
            <h2>Already have your iris photo?</h2>
            <p>
              You can still turn it into wall art.
              Order online at
              <a href="https://shop.irisandlight.ai" target="_blank"
>
                shop.irisandlight.ai
              </a>.
            </p>
          </div>

          <div>
            <h2>Where to next?</h2>
            <p>
              We’ll be popping up somewhere new in Sydney.
              Follow us on
              <a
                href="https://www.instagram.com/irisandlight.ai/"
                target="_blank"
                rel="noopener noreferrer"
              >Instagram</a>
              or
              <a
                href="https://www.facebook.com/people/Iris-Light/61587880435565/"
                target="_blank"
                rel="noopener noreferrer"
              >Facebook</a>
              to find out where.
            </p>
          </div>

        </div>
      </section>
    </main>

    <footer class="wrap footer">
      © Iris & Light. Operated by Sociabl Pty Ltd.
      <a href="https://www.irisandlight.ai/legal">
        Legal Notice & Privacy Policy
      </a>
    </footer>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'

onMounted(() => {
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
</script>



<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800;900&display=swap');

.il {
  --accent: #D9B26F;
  font-family: Inter, 'Helvetica Neue', Arial, sans-serif;
  background: #0B0B0B;
  color: #fff;
  line-height: 1.55;
  min-height: 100vh;
}

.il *,
.il *::before,
.il *::after {
  box-sizing: border-box;
}

.il a {
  color: #fff;
}

.il a:focus-visible {
  outline: 3px solid var(--accent);
  outline-offset: 3px;
}

.il .wrap {
  max-width: 1200px;
  margin: 0 auto;
  padding-left: 24px;
  padding-right: 24px;
}

.il .bar {
  background: var(--accent);
  color: #0B0B0B;
  text-align: center;
  padding: 10px 20px;
  font-size: 14px;
  font-weight: 600;
}

.il .header {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  align-items: center;
  justify-content: space-between;
  padding-top: 24px;
  padding-bottom: 24px;
}

.il .logo {
  display: block;
  height: 48px;
  width: auto;
}

.il .btn {
  display: inline-block;
  padding: 16px 30px;
  border: 1px solid #4A4A4A;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 700;
  font-size: 16px;
  transition: .2s ease;
}

.il .btn:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
}

.il .btn.solid {
  background: #fff;
  border-color: #fff;
  color: #0B0B0B;
}

.il .hero {
  display: flex;
  flex-wrap: wrap;
  gap: 48px;
  align-items: center;
  padding-top: 32px;
  padding-bottom: 72px;
}

.il .hero-content {
  flex: 1 1 440px;
  min-width: 0;
}

.il .hero-image {
  flex: 1 1 360px;
  min-width: 0;
  width: 100%;
  height: clamp(300px, 42vw, 520px);
  object-fit: cover;
  border-radius: 24px;
}

.il h1 {
  margin: 0 0 24px;
  font-size: clamp(40px, 6vw, 72px);
  line-height: 1;
  font-weight: 900;
  letter-spacing: -.02em;
}

.il h1 span {
  color: var(--accent);
}

.il p {
  margin: 0;
  color: #C9C9C9;
  font-size: 18px;
}

.il .actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 28px;
}

.il .info {
  border-top: 1px solid #2B2B2B;
  border-bottom: 1px solid #2B2B2B;
  background: #141414;
}

.il .info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 40px;
  padding-top: 56px;
  padding-bottom: 56px;
}

.il h2 {
  margin: 0 0 10px;
  font-size: 22px;
  font-weight: 800;
  line-height: 1.25;
}

.il .info p {
  font-size: 16px;
}

.il .info a {
  color: var(--accent);
}

.il .footer {
  padding-top: 32px;
  padding-bottom: 40px;
  font-size: 14px;
  color: #B5B5B5;
}

.il .footer a {
  color: #B5B5B5;
}

@media (max-width: 768px) {
  .il .hero {
    gap: 32px;
    padding-top: 24px;
    padding-bottom: 48px;
  }

  .il .hero-image {
    flex-basis: 100%;
    height: 350px;
  }

  .il .actions {
    flex-direction: column;
  }

  .il .actions .btn {
    text-align: center;
  }
}

@media (max-width: 480px) {
  .il .header {
    gap: 20px;
  }

  .il .header .btn {
    padding: 12px 18px;
    font-size: 13px;
  }

  .il .logo {
    height: 40px;
  }

  .il .hero-image {
    height: 280px;
  }
}
</style>

