<script setup>
import { ref, computed } from 'vue'

const categories = ['Tous', 'Plage', 'Gastronomie', 'Fête']
const activeCategory = ref('Tous')

const galleryItems = [
  { id: 1, category: 'Plage', title: 'Coucher de soleil', url: 'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&q=80&w=800' },
  { id: 2, category: 'Gastronomie', title: 'Crevettes de Kribi', url: 'https://images.unsplash.com/photo-1544144433-d50aff500b91?auto=format&fit=crop&q=80&w=800' },
  { id: 3, category: 'Fête', title: 'Pool Party', url: 'https://images.unsplash.com/photo-1519671482749-fd09be7ccebf?auto=format&fit=crop&q=80&w=800' },
  { id: 4, category: 'Plage', title: 'Palmiers', url: 'https://images.unsplash.com/photo-1540541338287-41700207dee6?auto=format&fit=crop&q=80&w=800' },
  { id: 5, category: 'Gastronomie', title: 'Cocktails', url: 'https://images.unsplash.com/photo-1536935338218-d41364c0149d?auto=format&fit=crop&q=80&w=800' },
  { id: 6, category: 'Fête', title: 'Beach Bonfire', url: 'https://images.unsplash.com/photo-1496333036608-aa0db1307222?auto=format&fit=crop&q=80&w=800' },
]

const filteredItems = computed(() => {
  if (activeCategory.value === 'Tous') return galleryItems
  return galleryItems.filter(item => item.category === activeCategory.value)
})
</script>

<template>
  <div class="py-12">
    <!-- Filters -->
    <div class="flex flex-wrap justify-center gap-4 mb-12">
      <button 
        v-for="cat in categories" 
        :key="cat"
        @click="activeCategory = cat"
        :class="[
          'px-6 py-2 rounded-full font-bold transition-all border-2',
          activeCategory === cat 
            ? 'bg-turquoise border-turquoise text-white' 
            : 'border-turquoise/30 text-turquoise hover:bg-turquoise/10'
        ]"
      >
        {{ cat }}
      </button>
    </div>

    <!-- Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <transition-group 
        name="gallery" 
        tag="div" 
        class="contents"
      >
        <div 
          v-for="item in filteredItems" 
          :key="item.id"
          class="relative group overflow-hidden rounded-2xl aspect-square shadow-lg"
        >
          <img 
            :src="item.url" 
            :alt="item.title"
            class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
          />
          <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-center justify-center p-6 text-center">
            <div>
              <p class="text-white text-sm font-bold uppercase tracking-widest mb-2">{{ item.category }}</p>
              <h4 class="text-white text-xl font-display font-bold">{{ item.title }}</h4>
            </div>
          </div>
        </div>
      </transition-group>
    </div>
  </div>
</template>

<style scoped>
.gallery-enter-active,
.gallery-leave-active {
  transition: all 0.5s ease;
}
.gallery-enter-from,
.gallery-leave-to {
  opacity: 0;
  transform: scale(0.9);
}
.gallery-move {
  transition: transform 0.5s ease;
}
</style>
