<script setup>

defineProps({
  title: {
    type: String,
    required: false
  },
  description: {
    type: String,
    required: false
  },
  bgSrc: {
    type: String,
    required: true
  },
  height: {
    type: String,
    default: 'calc(100svh - 68px)'
  },
})
</script>

<template>
  <v-parallax
      scale=.3
      :src="bgSrc"
      :height="height"
      class="hero">

    <slot name="default"/>

	</v-parallax>
</template>

<style>
.v-responsive__content {
	z-index: 10;
}
.masthead {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  text-align: center;
  width: 100%;
  height: 100vh; /* if you don't want it to take up the full screen, reduce this number */
  overflow: hidden;
  background-size: cover !important;
  background: radial-gradient(ellipse at center, rgba(0,0,0,0) 0%, rgba(0,0,0,0) 37%, rgba(0,0,0,0.65) 100%), no-repeat center center scroll;
}

.masthead h1 {
  font-style: normal;
  font-weight: 600;
  color: #eee;
  font-size: 11vmin;
  letter-spacing: 0.03em;
  line-height: 1;
  text-shadow: 1px 2px 4px rgba(0, 0, 0, 0.8);
  margin-bottom: 40px;
}


.masthead > button {
  background: #098191;
  transition: background ease .25s;
  border-radius: 5px;
  display: inline-block;
  border: none;
  padding: 0.75rem 1.5rem;
  margin: 0;
  text-decoration: none;
  color: #ffffff;
  font-size: 1.2rem;
  cursor: pointer;
  text-align: center;
  -webkit-appearance: none;
  -moz-appearance: none;
}
.masthead > button:hover {
  background: #63b6b8
}
.masthead > button:focus {
  outline: 1px solid #fff;
  outline-offset: -4px;
}

</style>