<template>
  <v-app>
    <v-app-bar flat class="app-bar" height="68">
      <RouterLink :to="{ name: 'about' }" class="app-bar__brand font-display">
        Elise Davis
      </RouterLink>
      <v-spacer />
      <nav class="app-bar__nav" aria-label="Main">
        <v-btn variant="text" :to="{ name: 'about' }" exact class="app-bar__link">About</v-btn>
        <v-btn variant="text" :to="{ name: 'portfolio' }" class="app-bar__link">Portfolio</v-btn>
        <v-btn variant="text" :to="{ name: 'resume' }" class="app-bar__link">Resume</v-btn>
      </nav>
      <v-btn
        :icon="darkmode ? 'mdi-weather-sunny' : 'mdi-weather-night'"
        variant="text"
        :aria-label="darkmode ? 'Switch to light mode' : 'Switch to dark mode'"
        class="mr-2"
        @click="darkmode = !darkmode"
      />
    </v-app-bar>

    <v-main>
      <RouterView v-slot="{ Component, route }">
        <Transition name="page" mode="out-in">
          <component :is="Component" :key="route.path" />
        </Transition>
      </RouterView>
    </v-main>
  </v-app>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
import { ref, watch } from 'vue'
import { useTheme } from 'vuetify'

const STORAGE_KEY = 'elise-theme'
const theme = useTheme()

function savedPreference() {
  try {
    const v = localStorage.getItem(STORAGE_KEY)
    if (v === 'light') return false
    if (v === 'dark') return true
  } catch (e) { /* storage unavailable */ }
  return true // dark by default
}

const darkmode = ref(savedPreference())
const apply = (dark) => {
  theme.global.name.value = dark ? 'eliseDarkTheme' : 'eliseLightTheme'
}
apply(darkmode.value)

watch(darkmode, (dark) => {
  apply(dark)
  try { localStorage.setItem(STORAGE_KEY, dark ? 'dark' : 'light') } catch (e) { /* ignore */ }
})
</script>

<style scoped>
.app-bar {
  background: rgb(var(--v-theme-background) / 0.72) !important;
  backdrop-filter: saturate(160%) blur(14px);
  -webkit-backdrop-filter: saturate(160%) blur(14px);
  border-bottom: 1px solid rgb(var(--v-theme-on-background) / 0.08);
}
.app-bar__brand {
  margin-left: clamp(1rem, 3vw, 2rem);
  font-size: 1.4rem;
  font-weight: 600;
  color: inherit;
  text-decoration: none;
  white-space: nowrap;
}
.app-bar__nav {
  display: flex;
  gap: 0.25rem;
}
.app-bar__link {
  text-transform: none;
  letter-spacing: 0;
  font-weight: 500;
}
.app-bar__link.v-btn--active {
  color: rgb(var(--v-theme-secondary));
}
.app-bar__link.v-btn--active :deep(.v-btn__overlay) {
  opacity: 0;
}
@media (max-width: 520px) {
  .app-bar__brand { font-size: 1.1rem; }
  .app-bar__link { padding: 0 0.5rem; min-width: 0; }
}
</style>
