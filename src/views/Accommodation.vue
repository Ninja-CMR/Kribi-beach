<script setup>
import { Check, Star } from 'lucide-vue-next'

const rooms = [
  {
    name: 'Penthouse Océan',
    desc: 'La perle de notre établissement avec une vue à 180° sur l\'Atlantique.',
    price: '250.000 FCFA',
    image: 'https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?auto=format&fit=crop&q=80&w=1200',
    features: ['Jacuzzi privé', 'Service de majordome', 'Petit-déjeuner inclus', 'Accès VIP Club']
  },
  {
    name: 'Bungalow Garden',
    desc: 'Un havre de paix entouré de fleurs tropicales et de chant d\'oiseaux.',
    price: '95.000 FCFA',
    image: 'https://images.unsplash.com/photo-1445019980597-93fa8acb246c?auto=format&fit=crop&q=80&w=1200',
    features: ['Douche extérieure', 'Terrasse privée', 'Hamac de luxe', 'Climatisation']
  }
]
</script>

<template>
  <div class="pt-20">
    <!-- Header -->
    <section class="bg-coral py-24 text-white">
      <div class="container mx-auto px-6 text-center">
        <h1 class="text-5xl md:text-7xl mb-6">Nos Hébergements</h1>
        <p class="text-xl max-w-2xl mx-auto opacity-90 font-body">
          Du luxe moderne à l'authenticité tropicale, trouvez votre cocon idéal.
        </p>
      </div>
    </section>

    <!-- Rooms List -->
    <section class="py-24 bg-white">
      <div class="container mx-auto px-6 space-y-24">
        <div 
          v-for="(room, index) in rooms" 
          :key="room.name"
          :class="['flex flex-col lg:flex-row gap-16 items-center', index % 2 === 1 ? 'lg:flex-row-reverse' : '']"
        >
          <div class="w-full lg:w-1/2">
            <div class="relative group">
              <div class="absolute -inset-4 bg-coral/10 rounded-3xl -rotate-2 z-0"></div>
              <img :src="room.image" :alt="room.name" class="relative z-10 rounded-2xl shadow-2xl w-full h-[500px] object-cover" />
            </div>
          </div>
          <div class="w-full lg:w-1/2">
            <div class="flex items-center gap-2 mb-4">
              <Star v-for="i in 5" :key="i" class="w-5 h-5 text-sandy-yellow fill-current" />
            </div>
            <h2 class="text-4xl mb-6">{{ room.name }}</h2>
            <p class="text-lg text-gray-600 mb-8">{{ room.desc }}</p>
            <ul class="grid grid-cols-2 gap-4 mb-10">
              <li v-for="feat in room.features" :key="feat" class="flex items-center gap-2 text-gray-700 font-semibold">
                <Check class="text-turquoise w-5 h-5" /> {{ feat }}
              </li>
            </ul>
            <div class="flex items-center justify-between border-t border-gray-100 pt-10">
              <div>
                <p class="text-sm text-gray-400 font-bold uppercase tracking-wider mb-1">À partir de</p>
                <p class="text-3xl font-bold text-coral">{{ room.price }} <span class="text-sm text-gray-400 font-normal">/ nuit</span></p>
              </div>
              <button class="btn-primary">Réserver</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Booking CTA -->
    <section class="py-24 bg-off-white text-center">
      <div class="container mx-auto px-6">
        <div class="glass-card max-w-4xl mx-auto p-12 md:p-20 relative overflow-hidden">
          <div class="absolute top-0 right-0 w-64 h-64 bg-turquoise/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
          <h3 class="text-3xl md:text-5xl mb-8">Envie de Vacances ?</h3>
          <p class="text-lg text-gray-600 mb-10">Planifiez votre séjour de rêve à Kribi dès aujourd'hui.</p>
          <router-link to="/contact" class="btn-secondary text-lg">Envoyer une demande de réservation</router-link>
        </div>
      </div>
    </section>
  </div>
</template>
