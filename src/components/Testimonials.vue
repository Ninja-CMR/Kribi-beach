<script setup>
const testimonials = [
  {
    name: 'Samuel M.',
    role: 'Voyageur passionné',
    content: 'Une expérience incroyable ! L\'ambiance est vraiment jeune et dynamique. Les pieds dans l\'eau avec un bon cocktail, c\'est le paradis.',
    rating: 5
  },
  {
    name: 'Arlette B.',
    role: 'Digital Nomad',
    content: 'Le meilleur spot de Kribi pour se détendre tout en profitant de soirées mémorables. Le personnel est aux petits soins.',
    rating: 5
  },
  {
    name: 'Jean-Paul E.',
    role: 'Amateur de surf',
    content: 'Superbes vagues et ambiance chill le soir. Je reviendrai sans hésiter.',
    rating: 5
  }
]
</script>

<template>
  <section class="py-24 bg-white overflow-hidden">
    <div class="container mx-auto px-6">
      <h2 class="text-center text-turquoise uppercase tracking-widest text-sm font-bold mb-4">Ils ont Adoré</h2>
      <h3 class="text-center text-4xl text-gray-900 mb-16 italic font-display underline decoration-mint-green decoration-4 underline-offset-8">Témoignages de nos Clients</h3>

      <div class="flex flex-wrap lg:flex-nowrap gap-8">
        <div 
          v-for="t in testimonials" 
          :key="t.name"
          class="flex-1 min-w-[300px] bg-off-white p-10 rounded-3xl border-2 border-transparent hover:border-turquoise/30 transition-all group"
        >
          <div class="flex text-sandy-yellow mb-6">
            <span v-for="i in t.rating" :key="i" class="text-xl">★</span>
          </div>
          <p class="text-lg text-gray-700 leading-relaxed mb-8 italic">"{{ t.content }}"</p>
          <div class="flex items-center gap-4">
            <div class="w-12 h-12 bg-coral rounded-full flex items-center justify-center text-white font-bold text-xl shadow-lg group-hover:scale-110 transition-transform">
              {{ t.name[0] }}
            </div>
            <div>
              <p class="font-bold text-gray-900">{{ t.name }}</p>
              <p class="text-xs text-turquoise font-semibold uppercase tracking-widest">{{ t.role }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
