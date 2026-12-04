<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import ViewHeader from '@/components/ViewHeader.vue'

// Reveal the pointing hand once the visitor scrolls a little (then keep it).
const showFinger = ref(false)
const REVEAL_AT = 60 // px scrolled
function onScroll() {
  if (window.scrollY > REVEAL_AT) {
    showFinger.value = true
    window.removeEventListener('scroll', onScroll)
  }
}

// Keep the hand pinned to the photo, not the page: v-parallax moves its
// image with an inline translateY on scroll, so mirror that offset onto the
// hand whenever Vuetify updates it.
const finger = ref(null)
let observer = null
function syncToPhoto() {
  const hand = finger.value
  const img = hand?.closest('.v-parallax')?.querySelector('.v-img__img')
  if (!hand || !img) return
  const tf = getComputedStyle(img).transform
  const t = tf && tf !== 'none' ? new DOMMatrixReadOnly(tf).m42 : 0
  hand.style.translate = `0 ${t}px`
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
  const parallax = finger.value?.closest('.v-parallax')
  if (parallax) {
    observer = new MutationObserver(syncToPhoto)
    observer.observe(parallax, { subtree: true, childList: true, attributes: true, attributeFilter: ['style'] })
    syncToPhoto()
  }
})
onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  observer?.disconnect()
})
</script>

<template>
  <ViewHeader bgSrc="imgs/elise-baking.jpg" height="calc(125svh - 68px)">
    <section class="masthead" aria-label="Introduction">
      <span ref="finger" class="finger" :class="{ 'finger--shown': showFinger }" aria-hidden="true"><img class="finger__bounce" src="imgs/pointing-hand.png" alt="" /></span>
      <h1 class="font-display enter">Elise Davis</h1>
      <p class="about__tagline enter enter-2">Artist &middot; Baker</p>
      <p class="about__intro enter enter-3">
        I am a FULL stack baker and artist in my spare time. Check out my
        <RouterLink :to="{ name: 'portfolio' }">portfolio</RouterLink>
        and
        <RouterLink :to="{ name: 'resume' }">resume</RouterLink>.
      </p>
      <v-btn
        class="enter enter-3 mt-8"
        href="https://www.instagram.com/elise.davis.arts/"
        target="_blank"
        rel="noopener"
        prepend-icon="mdi-instagram"
        variant="outlined"
        rounded="pill"
        color="white"
      >
        @elise.davis.arts
      </v-btn>
    </section>
  </ViewHeader>
</template>

<style>
/* The vignette covers the whole hero, so no un-shaded strip slides up
   from the bottom while scrolling. The hero is a bit taller than the
   screen to leave room to scroll; the text stays centred in the first screen. */
.hero .masthead {
  position: relative;
  height: 100%;
  justify-content: flex-start;
  padding-top: max(3rem, calc((100svh - 68px - 26rem) / 2));
}

/* Finger pointing at Elise's face. Tune --finger-x / --finger-y to aim. */
.finger {
  --finger-x: 63%;
  --finger-y: 15%;
  position: absolute;
  left: var(--finger-x);
  top: var(--finger-y);
  width: clamp(8rem, 16vw, 15rem);
  /* Public-domain engraved hand (publicdomainpictures.net), mirrored; light sepia to sit in the photo */
  filter: sepia(0.3) drop-shadow(0 4px 10px rgb(0 0 0 / 0.5));
  pointer-events: none;
  opacity: 0;
}
.finger--shown {
  animation: finger-in 0.7s ease-out both;
}
.finger__bounce {
  display: block;
  width: 100%;
  height: auto;
}
.finger--shown .finger__bounce {
  animation: finger-bounce 1.1s ease-in-out 0.7s infinite;
}
@keyframes finger-in {
  from { opacity: 0; transform: translateX(24px); }
  to   { opacity: 1; transform: none; }
}
@keyframes finger-bounce {
  0%, 100% { transform: translateX(0); }
  40%      { transform: translateX(-22px); }
  60%      { transform: translateX(-14px); }
}
/* On tall/narrow screens the photo is cropped from the sides and the face moves,
   so only show the finger where it reliably lands next to her. */
@media (max-aspect-ratio: 4/3) {
  .finger { display: none; }
}
@media (prefers-reduced-motion: reduce) {
  .finger--shown { animation: none; opacity: 1; }
  .finger--shown .finger__bounce { animation: none; }
}
.about__tagline {
  text-transform: uppercase;
  letter-spacing: 0.3em;
  font-size: 0.85rem;
  color: #eee;
  text-shadow: 0 1px 4px rgb(0 0 0 / 0.7);
}
.about__intro {
  margin-top: 2.5rem;
  max-width: 34rem;
  padding: 0 1.25rem;
  font-size: 1.1rem;
  line-height: 1.6;
  color: #f3f3f3;
  text-shadow: 0 1px 4px rgb(0 0 0 / 0.8);
}
.about__intro a {
  color: #fff;
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
}
</style>
