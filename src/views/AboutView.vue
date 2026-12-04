<script setup>
import ViewHeader from '@/components/ViewHeader.vue'
</script>

<template>
  <ViewHeader bgSrc="imgs/elise-baking.jpg">
    <section class="masthead" aria-label="Introduction">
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
.masthead {
  height: 100vh;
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
