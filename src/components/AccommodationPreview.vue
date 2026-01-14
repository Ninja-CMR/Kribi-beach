<script setup>
const accommodations = [
  {
    name: 'Villa Royale',
    price: '150.000 FCFA / nuit',
    image: 'https://images.unsplash.com/photo-1499793983690-e29da59ef1c2?auto=format&fit=crop&q=80&w=800',
    tags: ['Vue Mer', 'Piscine Privée']
  },
  {
    name: 'Bungalow Tropical',
    price: '85.000 FCFA / nuit',
    image: 'https://images.unsplash.com/photo-1590523277543-a94d2e4eb00b?auto=format&fit=crop&q=80&w=800',
    tags: ['Jardin', 'Accès Plage']
  },
  {
    name: 'Suite Panoramique',
    price: '110.000 FCFA / nuit',
    image: 'https://images.unsplash.com/photo-1610641818989-c2051b5e2cfd?auto=format&fit=crop&q=80&w=800',
    tags: ['Terrasse', 'King Size']
  }
]
</script>

<template>
  <section class="py-24 bg-white">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-8 text-center md:text-left">
        <div class="max-w-xl">
          <h2 class="text-coral uppercase tracking-widest text-sm font-bold mb-4">Votre Refuge</h2>
          <h3 class="text-4xl text-gray-900">Un Sommeil Bercé par l'Océan</h3>
        </div>
        <router-link to="/accommodation" class="btn-secondary">
          Voir Toutes Nos Options
        </router-link>
      </div>

      <div class="grid md:grid-cols-3 gap-10">
        <div 
          v-for="item in accommodations" 
          :key="item.name"
          class="group cursor-pointer"
        >
          <div class="relative overflow-hidden rounded-3xl mb-6 shadow-xl aspect-[4/5]">
            <img 
              :src="item.image" 
              :alt="item.name"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
            />
            <div class="absolute top-4 left-4 flex gap-2">
              <span v-for="tag in item.tags" :key="tag" class="bg-white/90 backdrop-blur-md px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-wider text-turquoise">
                {{ tag }}
              </span>
            </div>
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-end p-8">
              <button class="w-full btn-primary text-sm py-2">Réserver cet hébergement</button>
            </div>
          </div>
          <div class="flex justify-between items-center">
            <h4 class="text-2xl font-bold text-gray-900 group-hover:text-turquoise transition-colors">{{ item.name }}</h4>
            <p class="text-coral font-bold">{{ item.price }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
