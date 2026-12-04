<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import PortfolioItem from '@/components/PortfolioItem.vue'
import { items, cardItems, projItems } from '../data/portfolio.js'

const sections = [
  {
    id: 'art',
    title: 'Art Projects & Doodles',
    blurb: 'Watercolor, oil, charcoal and ink.',
    items,
  },
  {
    id: 'cards',
    title: 'Cards',
    blurb: 'Birthday, thank-you and holiday cards.',
    items: cardItems,
  },
  {
    id: 'hamlet',
    title: 'The Hamlet Project',
    blurb: 'A watercolor series of the play’s characters.',
    items: projItems,
  },
]

// ---- Strip scrolling (arrow buttons) --------------------------------------
const strips = {}
function setStrip(id, el) {
  if (el) strips[id] = el
}
function scrollStrip(id, dir) {
  const el = strips[id]
  if (!el) return
  el.scrollBy({ left: dir * el.clientWidth * 0.8, behavior: 'smooth' })
}

// ---- Lightbox -------------------------------------------------------------
const showDialog = ref(false)
const active = ref({ section: 0, index: 0 })

const activeList = computed(() => sections[active.value.section].items)
const dialogItem = computed(() => activeList.value[active.value.index])

function openDetailDialog(sectionIdx, index) {
  active.value = { section: sectionIdx, index }
  showDialog.value = true
}
function step(dir) {
  const len = activeList.value.length
  active.value = {
    ...active.value,
    index: (active.value.index + dir + len) % len,
  }
}
function onKey(e) {
  if (!showDialog.value) return
  if (e.key === 'ArrowRight') step(1)
  else if (e.key === 'ArrowLeft') step(-1)
}
onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <div class="portfolio">
    <header class="portfolio__hero">
      <p class="portfolio__eyebrow enter">Portfolio</p>
      <h1 class="portfolio__title font-display enter enter-2">
        Paint, ink &amp; <em>the occasional doodle</em>
      </h1>
      <nav class="portfolio__jump enter enter-3" aria-label="Portfolio sections">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="portfolio__chip">
          {{ s.title }}
          <span class="portfolio__count">{{ s.items.length }}</span>
        </a>
      </nav>
    </header>

    <section
      v-for="(s, sIdx) in sections"
      :key="s.id"
      :id="s.id"
      class="gallery reveal"
    >
      <div class="gallery__head">
        <div>
          <h2 class="gallery__title font-display">{{ s.title }}</h2>
          <p class="gallery__blurb">{{ s.blurb }}</p>
        </div>
        <div class="gallery__nav">
          <v-btn
            icon="mdi-chevron-left"
            variant="tonal"
            size="small"
            :aria-label="`Scroll ${s.title} left`"
            @click="scrollStrip(s.id, -1)"
          />
          <v-btn
            icon="mdi-chevron-right"
            variant="tonal"
            size="small"
            :aria-label="`Scroll ${s.title} right`"
            @click="scrollStrip(s.id, 1)"
          />
        </div>
      </div>

      <div
        :ref="(el) => setStrip(s.id, el)"
        class="gallery__strip fade-x fade-lg"
        tabindex="0"
        :aria-label="`${s.title} gallery`"
      >
        <PortfolioItem
          v-for="(i, idx) in s.items"
          :key="i.img"
          class="gallery__item reveal-inline"
          v-bind="i"
          @showDetails="openDetailDialog(sIdx, idx)"
        />
      </div>
    </section>

    <v-dialog v-model="showDialog" max-width="1100" scrim="black">
      <v-card v-if="dialogItem" class="lightbox" rounded="xl">
        <div class="lightbox__stage">
          <Transition name="page" mode="out-in">
            <img
              :key="dialogItem.img"
              :src="dialogItem.img"
              :alt="dialogItem.msg"
              class="lightbox__img"
            />
          </Transition>
          <v-btn
            class="lightbox__arrow lightbox__arrow--prev"
            icon="mdi-chevron-left"
            variant="flat"
            aria-label="Previous"
            @click="step(-1)"
          />
          <v-btn
            class="lightbox__arrow lightbox__arrow--next"
            icon="mdi-chevron-right"
            variant="flat"
            aria-label="Next"
            @click="step(1)"
          />
        </div>
        <div class="lightbox__meta">
          <div>
            <h3 class="font-display lightbox__title">{{ dialogItem.msg }}</h3>
            <p v-if="dialogItem.subMsg" class="lightbox__sub">
              {{ dialogItem.subMsg }}<span v-if="dialogItem.date"> · {{ dialogItem.date }}</span>
            </p>
            <p v-if="dialogItem.details" class="lightbox__details">{{ dialogItem.details }}</p>
          </div>
          <div class="lightbox__actions">
            <span class="lightbox__counter">
              {{ active.index + 1 }} / {{ activeList.length }}
            </span>
            <v-btn variant="text" @click="showDialog = false">Close</v-btn>
          </div>
        </div>
      </v-card>
    </v-dialog>
  </div>
</template>

<style scoped>
.portfolio {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 0 6rem;
}

/* ---- Hero ---- */
.portfolio__hero {
  padding: clamp(3rem, 9vw, 7rem) clamp(1.25rem, 5vw, 4rem) 2rem;
}
.portfolio__eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.75rem;
  font-weight: 600;
  color: rgb(var(--v-theme-secondary));
  margin-bottom: 0.75rem;
}
.portfolio__title {
  font-size: clamp(2.4rem, 6vw, 4.75rem);
  line-height: 1.02;
  font-weight: 600;
  max-width: 14ch;
  margin: 0;
}
.portfolio__title em {
  font-style: italic;
  font-weight: 400;
  color: rgb(var(--v-theme-secondary));
}
.portfolio__jump {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 2rem;
}
.portfolio__chip {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.45rem 0.9rem;
  border-radius: 999px;
  text-decoration: none;
  color: inherit;
  font-size: 0.9rem;
  border: 1px solid rgb(var(--v-theme-on-background) / 0.18);
  transition: background-color 0.2s ease, border-color 0.2s ease;
}
.portfolio__chip:hover {
  background: rgb(var(--v-theme-on-background) / 0.06);
  border-color: rgb(var(--v-theme-on-background) / 0.35);
}
.portfolio__count {
  font-size: 0.75rem;
  opacity: 0.6;
}

/* ---- Gallery sections ---- */
.gallery {
  margin-top: clamp(2.5rem, 6vw, 4.5rem);
  scroll-margin-top: 80px;
}
.gallery__head {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 1rem;
  padding: 0 clamp(1.25rem, 5vw, 4rem);
  margin-bottom: 1rem;
}
.gallery__title {
  font-size: clamp(1.6rem, 3vw, 2.25rem);
  font-weight: 600;
  margin: 0;
}
.gallery__blurb {
  margin: 0.25rem 0 0;
  opacity: 0.7;
}
.gallery__nav {
  display: flex;
  gap: 0.5rem;
}

.gallery__strip {
  display: flex;
  gap: clamp(0.9rem, 2vw, 1.5rem);
  overflow-x: auto;
  overscroll-behavior-x: contain;
  scroll-snap-type: x mandatory;
  scroll-padding-inline: clamp(1.25rem, 5vw, 4rem);
  padding: 1rem clamp(1.25rem, 5vw, 4rem) 1.75rem;
  scrollbar-width: none;
}
.gallery__strip::-webkit-scrollbar {
  display: none;
}
.gallery__strip:focus-visible {
  outline: 2px solid rgb(var(--v-theme-secondary));
  outline-offset: -2px;
}
.gallery__item {
  flex: 0 0 clamp(220px, 24vw, 300px);
  scroll-snap-align: start;
}

/* ---- Lightbox ---- */
.lightbox {
  overflow: hidden;
}
.lightbox__stage {
  position: relative;
  display: grid;
  place-items: center;
  background: #111;
  min-height: 50vh;
}
.lightbox__img {
  display: block;
  max-width: 100%;
  max-height: 75vh;
  object-fit: contain;
}
.lightbox__arrow {
  position: absolute;
  top: 50%;
  translate: 0 -50%;
  background: rgb(255 255 255 / 0.12) !important;
  color: #fff !important;
  backdrop-filter: blur(8px);
}
.lightbox__arrow--prev { left: 0.75rem; }
.lightbox__arrow--next { right: 0.75rem; }

.lightbox__meta {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
  padding: 1.1rem 1.5rem 1.25rem;
}
.lightbox__title {
  font-size: 1.4rem;
  font-weight: 600;
  margin: 0;
}
.lightbox__sub {
  margin: 0.15rem 0 0;
  opacity: 0.7;
  font-size: 0.9rem;
}
.lightbox__details {
  margin: 0.6rem 0 0;
  max-width: 60ch;
}
.lightbox__actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  white-space: nowrap;
}
.lightbox__counter {
  font-size: 0.8rem;
  opacity: 0.6;
  font-variant-numeric: tabular-nums;
}
</style>
