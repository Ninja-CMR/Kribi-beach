<script setup>
import { ChevronDown } from 'lucide-vue-next'
</script>

<template>
  <section class="relative h-screen flex items-center justify-center overflow-hidden">
    <!-- Hero Background with Overlay -->
    <div 
      class="absolute inset-0 bg-cover bg-center transition-transform duration-1000 transform scale-105"
      style="background-image: url('https://images.unsplash.com/photo-1544144433-d50aff500b91?auto=format&fit=crop&q=80&w=2070');"
    >
      <div class="absolute inset-0 bg-gradient-to-b from-black/40 via-transparent to-black/20"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 text-center px-4 max-w-4xl">
      <h1 class="text-5xl md:text-8xl text-white mb-6 drop-shadow-xl animate-in fade-in slide-in-from-bottom duration-700">
        Kribi <span class="text-turquoise italic">Beach</span>
      </h1>
      <p class="text-xl md:text-2xl text-white/90 mb-10 font-body drop-shadow-md animate-in fade-in slide-in-from-bottom delay-200 duration-700">
        Votre Paradis Festif et Tropical au Cœur du Cameroun
      </p>
      
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 animate-in fade-in slide-in-from-bottom delay-500 duration-700">
        <router-link to="/accommodation" class="btn-primary text-lg px-10">
          Réservez Votre Séjour
        </router-link>
        <a href="#activities" class="btn-secondary text-lg px-10">
          Découvrez Nos Activités
        </a>
      </div>
    </div>

    <!-- Scroll Down Icon -->
    <div class="absolute bottom-10 left-1/2 -translate-x-1/2 z-10 animate-bounce cursor-pointer">
      <a href="#about">
        <ChevronDown class="text-white w-10 h-10" />
      </a>
    </div>
  </section>
</template>
