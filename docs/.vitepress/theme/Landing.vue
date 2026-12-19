<script setup>
import { ref, shallowRef } from 'vue'
import { withBase } from 'vitepress'

const repo = 'https://github.com/DigitalFederation/UnderwaterFederationCRM'
const sports = [
  ['Freediving', '/freedivers.webp'],
  ['Finswimming', '/finswimming.webp'],
  ['Scuba diving', '/scuba.webp'],
]
const features = [
  [
    'Members',
    'members',
    'Find athletes, coaches and officials, check their club affiliations and see whose licence needs renewing.',
  ],
  [
    'Clubs',
    'clubs',
    'Manage clubs, schools and dive centres. Give each club access to register athletes and buy licences.',
  ],
  [
    'Events',
    'events',
    'Set registration windows for courses and competitions, then enrol athletes by discipline and age group.',
  ],
  [
    'Public directory',
    'map',
    'Help newcomers find a licensed club on a searchable map and check which licences it holds.',
  ],
]
const slide = ref(0)
const feature = shallowRef(features[0])
const menu = ref(false)
</script>

<template>
  <div class="site" id="top">
    <a class="skip" href="#platform">Skip to platform</a>
    <header class="wrap" @keydown.esc="menu = false">
      <a href="#top"
        ><img class="logo" :src="withBase('/brand/wordmark.svg')" alt="Underwater Federation CRM"
      /></a>
      <nav :class="{ open: menu }" @click="menu = false">
        <a href="#platform">Platform</a>
        <a href="#mission">Our mission</a>
        <a href="#contribute">Get involved</a>
        <a :href="withBase('/documentation')">Documentation</a>
      </nav>
      <a class="pill github" :href="repo">
        <span class="vpi-social-github" aria-hidden="true"></span> GitHub <span aria-hidden="true">↗</span>
      </a>
      <button class="toggle" aria-label="Toggle navigation" :aria-expanded="menu" @click="menu = !menu">
        {{ menu ? '×' : '☰' }}
      </button>
    </header>
    <main>
      <section class="sea">
        <img
          v-for="([sport, url], i) in sports"
          :key="sport"
          :src="withBase(url)"
          alt=""
          :fetchpriority="i ? 'low' : 'high'"
          class="photo"
          :class="{ active: slide === i }"
        />
        <div class="wrap hero">
          <div class="copy">
            <div class="label"><i aria-hidden="true"></i>Open source CRM</div>
            <h1>One ocean.<br /><em>One platform.</em></h1>
            <p>
              Built by divers and sports specialists to help underwater federations worldwide manage members,
              clubs, licences and competitions.
            </p>
            <div class="actions">
              <a class="pill primary" href="#platform"
                >Explore the platform <span aria-hidden="true">↓</span></a
              >
              <a class="pill" href="#contribute">Get involved <span aria-hidden="true">↗</span></a>
            </div>
          </div>
          <div class="controls">
            <div class="meter" aria-hidden="true">
              0{{ slide + 1 }}
              <div><b :style="{ width: ((slide + 1) * 100) / sports.length + '%' }"></b></div>
              0{{ sports.length }}
            </div>
            <span aria-live="polite">{{ sports[slide][0] }}</span>
            <button aria-label="Previous sport" @click="slide = (slide + sports.length - 1) % sports.length">
              ←
            </button>
            <button aria-label="Next sport" @click="slide = (slide + 1) % sports.length">→</button>
          </div>
        </div>
      </section>
      <section id="platform" class="wrap split">
        <div>
          <div class="label">The platform</div>
          <h2>Run your federation<br />in one place.</h2>
          <div class="options">
            <button
              v-for="item in features"
              :key="item[1]"
              :aria-pressed="item === feature"
              @click="feature = item"
            >
              {{ item[0] }}
            </button>
          </div>
          <p aria-live="polite">{{ feature[2] }}</p>
          <a class="link" :href="withBase('/using-the-platform/')">Explore the five portals →</a>
        </div>
        <a
          class="preview"
          :href="withBase('/screenshots/' + feature[1] + '.webp')"
          target="_blank"
          rel="noopener"
        >
          <img
            :src="withBase('/screenshots/' + feature[1] + '.webp')"
            :alt="'Enlarge the ' + feature[0] + ' screen with demo data'"
          />
        </a>
      </section>
      <section id="mission">
        <div class="wrap split">
          <div>
            <div class="label">Our mission</div>
            <h2>Rivals in the water.<br />Teammates on land.</h2>
          </div>
          <div>
            <p>
              From a first dive at a local club to an international championship, someone makes sure every
              athlete is ready to take part. We built Underwater Federation CRM to share that work across
              borders.
            </p>
            <p>
              Your federation can host its own copy, adapt committees and licences to local rules, and share
              improvements with the next team.
            </p>
            <a class="link" :href="withBase('/guides/getting-started')">Get started with self-hosting →</a>
          </div>
        </div>
      </section>
      <section id="contribute" class="wrap">
        <div class="label">Get involved</div>
        <h2>Bring your sport to the project.</h2>
        <p>
          How does your federation register a team or certify a diver? Tell us what’s missing using a
          fictional example, test a release with demo data, or help improve the code and guides.
        </p>
        <div class="actions">
          <a class="pill github" :href="repo + '/issues/new?template=feature_request.yml'"
            >Suggest a feature ↗</a
          >
          <a class="link" :href="repo + '/blob/main/.github/CONTRIBUTING.md'"
            >Read the contribution guide ↗</a
          >
        </div>
      </section>
    </main>
    <footer class="wrap">
      <a href="#top"
        ><img class="logo" :src="withBase('/brand/wordmark.svg')" alt="Underwater Federation CRM"
      /></a>
      <a :href="repo + '/releases'">Releases</a>
      <a :href="repo + '/blob/main/LICENSE'">Apache 2.0</a>
    </footer>
  </div>
</template>

<style scoped src="./landing.css"></style>
