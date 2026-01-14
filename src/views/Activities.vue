<script setup>
import ImageGallery from '../components/ImageGallery.vue'
import { Waves, Music, Compass, Camera, Heart, Navigation } from 'lucide-vue-next'

const activityDetails = [
  { title: 'Surf & Jet-Ski', icon: Waves, desc: 'Domptez les vagues de l\'Atlantique.' },
  { title: 'Night Life', icon: Music, desc: 'Les meilleures soirées de Kribi.' },
  { title: 'Excursions', icon: Compass, desc: 'Découvrez les trésors cachés.' },
  { title: 'Photo Tour', icon: Camera, desc: 'Souvenirs inoubliables.' }
]
</script>

<template>
  <div class="pt-20">
    <!-- Header Hero -->
    <section class="bg-turquoise py-24 text-white">
      <div class="container mx-auto px-6 text-center">
        <h1 class="text-5xl md:text-7xl mb-6">Nos Activités</h1>
        <p class="text-xl max-w-2xl mx-auto opacity-90 font-body">
          Vivez l'expérience Kribi à fond. Entre adrénaline et sérénité, choisissez votre rythme.
        </p>
      </div>
    </section>

    <!-- Detailed List -->
    <section class="py-24 bg-white">
      <div class="container mx-auto px-6">
        <div class="grid md:grid-cols-2 gap-12">
          <div v-for="act in activityDetails" :key="act.title" class="flex gap-8 items-start p-8 rounded-3xl bg-off-white hover:bg-white hover:shadow-2xl transition-all group">
            <div class="bg-turquoise/10 p-4 rounded-2xl group-hover:bg-turquoise group-hover:text-white transition-colors text-turquoise">
              <component :is="act.icon" class="w-8 h-8" />
            </div>
            <div>
              <h3 class="text-2xl mb-2">{{ act.title }}</h3>
              <p class="text-gray-600 mb-4">{{ act.desc }}</p>
              <button class="text-turquoise font-bold flex items-center gap-2">
                En savoir plus <Navigation class="w-4 h-4" />
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Gallery Section -->
    <section class="py-24 bg-off-white">
      <div class="container mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-5xl mb-4">Instantannés de Bonheur</h2>
          <p class="text-gray-600">Un aperçu de ce qui vous attend à Kribi Beach.</p>
        </div>
        <ImageGallery />
      </div>
    </section>
  </div>
</template>
