<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Menu, X, Waves } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})

const navLinks = [
  { name: 'Accueil', href: '/' },
  { name: 'Activités', href: '/activities' },
  { name: 'Hébergement', href: '/accommodation' },
  { name: 'Contact', href: '/contact' }
]
</script>

<template>
  <nav 
    :class="[
      'fixed w-full z-50 transition-all duration-300 px-6 py-4',
      isScrolled ? 'bg-white/90 backdrop-blur-md shadow-lg py-3' : 'bg-transparent'
    ]"
  >
    <div class="max-w-7xl mx-auto flex justify-between items-center">
      <router-link to="/" class="flex items-center gap-2 group">
        <div class="bg-turquoise p-2 rounded-lg group-hover:rotate-12 transition-transform">
          <Waves class="text-white w-6 h-6" />
        </div>
        <span :class="['text-2xl font-display font-bold', isScrolled ? 'text-gray-900' : 'text-white drop-shadow-md']">
          Kribi <span class="text-coral">Beach</span>
        </span>
      </router-link>

      <!-- Desktop Links -->
      <div class="hidden md:flex items-center gap-8">
        <router-link 
          v-for="link in navLinks" 
          :key="link.name" 
          :to="link.href"
          :class="[
            'font-semibold hover:text-turquoise transition-colors',
            isScrolled ? 'text-gray-700' : 'text-white'
          ]"
        >
          {{ link.name }}
        </router-link>
        <router-link 
          to="/accommodation" 
          class="btn-primary py-2 px-6 text-sm"
        >
          Réserver
        </router-link>
      </div>

      <!-- Mobile Toggle -->
      <button 
        @click="isMenuOpen = !isMenuOpen"
        :class="['md:hidden p-2 rounded-lg', isScrolled ? 'text-gray-900' : 'text-white']"
      >
        <Menu v-if="!isMenuOpen" />
        <X v-else />
      </button>
    </div>

    <!-- Mobile Menu -->
    <div 
      v-if="isMenuOpen"
      class="md:hidden absolute top-full left-0 w-full bg-white shadow-2xl p-6 flex flex-col gap-4 animate-in slide-in-from-top duration-300"
    >
      <router-link 
        v-for="link in navLinks" 
        :key="link.name" 
        :to="link.href"
        @click="isMenuOpen = false"
        class="text-lg font-semibold text-gray-800 hover:text-turquoise border-b pb-2"
      >
        {{ link.name }}
      </router-link>
      <router-link 
        to="/accommodation" 
        @click="isMenuOpen = false"
        class="btn-secondary text-center py-3"
      >
        Réserver maintenant
      </router-link>
    </div>
  </nav>
</template>
