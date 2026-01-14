<script setup>
import { Music, Camera, Compass, Waves } from 'lucide-vue-next'

const activities = [
  {
    title: 'Sports Nautiques',
    description: 'Surfez sur les vagues de l\'Atlantique ou explorez la côte en jet-ski.',
    icon: Waves,
    color: 'bg-turquoise'
  },
  {
    title: 'Excursions Chutes de la Lobé',
    description: 'Une merveille naturelle unique au monde où la rivière se jette dans la mer.',
    icon: Compass,
    color: 'bg-sandy-yellow'
  },
  {
    title: 'Soirées à Thème',
    description: 'DJ sets, feux de joie et cocktails sous les étoiles pour des nuits inoubliables.',
    icon: Music,
    color: 'bg-coral'
  },
  {
    title: 'Safari Photo',
    description: 'Capturez la beauté sauvage de la faune et de la flore équatoriale.',
    icon: Camera,
    color: 'bg-mint-green'
  }
]
</script>

<template>
  <section class="py-24 bg-off-white">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-2xl mx-auto mb-16">
        <h2 class="text-turquoise uppercase tracking-widest text-sm font-bold mb-4">Aventures Infinies</h2>
        <h3 class="text-4xl text-gray-900 mb-6">Explorez l'Énergie de Kribi</h3>
        <p class="text-gray-600">Du frisson des vagues à la détente des couchers de soleil, chaque moment est une nouvelle aventure.</p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div 
          v-for="activity in activities" 
          :key="activity.title"
          class="glass-card p-10 group hover:-translate-y-4 transition-all duration-500"
        >
          <div :class="[activity.color, 'w-16 h-16 rounded-2xl flex items-center justify-center mb-6 shadow-lg group-hover:rotate-6 transition-transform']">
            <component :is="activity.icon" class="text-white w-8 h-8" />
          </div>
          <h4 class="text-xl font-bold mb-4 text-gray-900">{{ activity.title }}</h4>
          <p class="text-gray-600 mb-6 text-sm leading-relaxed">{{ activity.description }}</p>
          <router-link to="/activities" class="text-gray-900 font-bold text-sm flex items-center gap-2 group/btn">
            Découvrir
            <span class="group-hover/btn:translate-x-2 transition-transform">→</span>
          </router-link>
        </div>
      </div>
    </div>
  </section>
</template>
