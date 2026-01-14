<script setup>
import { RouterView } from 'vue-router'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
import AudioPlayer from './components/AudioPlayer.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <Navbar />
    <main class="flex-grow">
      <RouterView />
    </main>
    <Footer />
    <AudioPlayer />
  </div>
</template>

<style>
/* Global transitions or styles if needed */
</style>
