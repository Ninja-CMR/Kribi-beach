<script setup>
import Hero from '../components/Hero.vue'
import About from '../components/About.vue'
import ActivitiesPreview from '../components/ActivitiesPreview.vue'
import AccommodationPreview from '../components/AccommodationPreview.vue'
import DiningPreview from '../components/DiningPreview.vue'
import Testimonials from '../components/Testimonials.vue'
</script>

<template>
  <div>
    <Hero />
    <About id="about" />
    <ActivitiesPreview id="activities" />
    <AccommodationPreview id="accommodation" />
    <DiningPreview id="dining" />
    <Testimonials />
  </div>
</template>
