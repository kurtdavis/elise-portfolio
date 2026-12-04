<script setup>
defineProps({
  msg: { type: String, required: true },
  img: { type: String, required: true },
  thumb: { type: String, required: false },
  date: { type: String, required: false, default: null },
  subMsg: { type: String, required: false, default: null },
  tags: { type: Array, required: false, default: null },
  details: { type: String, required: false, default: null },
})
defineEmits(['showDetails'])
</script>

<template>
  <figure class="art-tile">
    <button
      type="button"
      class="art-tile__btn"
      :aria-label="`View ${msg}`"
      @click="$emit('showDetails')"
    >
      <img
        class="art-tile__img"
        :src="thumb || img"
        :alt="msg"
        loading="lazy"
        decoding="async"
      />
      <figcaption class="art-tile__caption">
        <span class="art-tile__title font-display">{{ msg }}</span>
        <span v-if="subMsg" class="art-tile__sub">{{ subMsg }}</span>
      </figcaption>
    </button>
  </figure>
</template>

<style scoped>
.art-tile {
  margin: 0;
  border-radius: 18px;
  overflow: hidden;
  background: rgb(var(--v-theme-surface));
  box-shadow:
    0 1px 2px rgb(0 0 0 / 0.2),
    0 12px 32px -12px rgb(0 0 0 / 0.45);
  transition: box-shadow 0.3s ease, translate 0.3s ease;
}
.art-tile:hover,
.art-tile:focus-within {
  translate: 0 -4px;
  box-shadow:
    0 1px 2px rgb(0 0 0 / 0.2),
    0 22px 44px -14px rgb(0 0 0 / 0.55);
}

.art-tile__btn {
  all: unset;
  position: relative;
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  cursor: zoom-in;
}
.art-tile__btn:focus-visible {
  outline: 3px solid rgb(var(--v-theme-secondary));
  outline-offset: -3px;
  border-radius: 18px;
}

.art-tile__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.6s cubic-bezier(0.2, 0.7, 0.2, 1);
}
.art-tile:hover .art-tile__img {
  transform: scale(1.06);
}

.art-tile__caption {
  position: absolute;
  inset: auto 0 0 0;
  padding: 2.5rem 1rem 0.9rem;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  color: #fff;
  background: linear-gradient(to top, rgb(0 0 0 / 0.75), rgb(0 0 0 / 0.35) 55%, transparent);
}
.art-tile__title {
  font-size: 1.1rem;
  font-weight: 600;
  line-height: 1.2;
}
.art-tile__sub {
  font-size: 0.8rem;
  opacity: 0.8;
  letter-spacing: 0.02em;
}
</style>
