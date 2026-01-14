<script setup>
import { Instagram, Facebook, Twitter, Mail, Phone, MapPin } from 'lucide-vue-next'
</script>

<template>
  <footer class="bg-gray-900 text-white pt-24 pb-12 overflow-hidden relative">
    <!-- Abstract Decoration -->
    <div class="absolute top-0 right-0 w-96 h-96 bg-turquoise/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
    
    <div class="container mx-auto px-6 relative z-10">
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20 border-b border-white/10 pb-20 font-body">
        <!-- Logo & About -->
        <div class="space-y-6">
          <router-link to="/" class="text-3xl font-display font-bold">
            Kribi <span class="text-coral">Beach</span>
          </router-link>
          <p class="text-gray-400 leading-relaxed">
            Le fleuron de l'hôtellerie balnéaire au Cameroun. Une invitation permanente à la fête, à la détente et à la découverte tropicale.
          </p>
          <div class="flex gap-4">
            <a href="#" class="bg-white/10 p-3 rounded-full hover:bg-turquoise transition-colors"><Instagram class="w-5 h-5" /></a>
            <a href="#" class="bg-white/10 p-3 rounded-full hover:bg-turquoise transition-colors"><Facebook class="w-5 h-5" /></a>
            <a href="#" class="bg-white/10 p-3 rounded-full hover:bg-turquoise transition-colors"><Twitter class="w-5 h-5" /></a>
          </div>
        </div>

        <!-- Links -->
        <div>
          <h4 class="text-xl font-bold mb-8">Navigation</h4>
          <ul class="space-y-4">
            <li><router-link to="/" class="text-gray-400 hover:text-white transition-colors">Accueil</router-link></li>
            <li><router-link to="/activities" class="text-gray-400 hover:text-white transition-colors">Activités</router-link></li>
            <li><router-link to="/accommodation" class="text-gray-400 hover:text-white transition-colors">Hébergement</router-link></li>
            <li><router-link to="/contact" class="text-gray-400 hover:text-white transition-colors">Contact</router-link></li>
          </ul>
        </div>

        <!-- Contact -->
        <div>
          <h4 class="text-xl font-bold mb-8">Nous Trouver</h4>
          <ul class="space-y-6">
            <li class="flex items-start gap-4">
              <MapPin class="text-coral w-6 h-6 shrink-0" />
              <span class="text-gray-400">Route des Chutes de la Lobé, Kribi, Cameroun</span>
            </li>
            <li class="flex items-center gap-4">
              <Phone class="text-coral w-5 h-5 shrink-0" />
              <span class="text-gray-400">+237 6XX XXX XXX</span>
            </li>
            <li class="flex items-center gap-4">
              <Mail class="text-coral w-5 h-5 shrink-0" />
              <span class="text-gray-400">hi@kribibeach.cm</span>
            </li>
          </ul>
        </div>

        <!-- Newsletter -->
        <div>
          <h4 class="text-xl font-bold mb-8">Newsletter</h4>
          <p class="text-gray-400 mb-6">Restez informé de nos prochaines soirées et offres spéciales.</p>
          <div class="flex flex-col gap-3">
            <input 
              type="email" 
              placeholder="Votre email" 
              class="bg-white/10 border border-white/20 rounded-xl px-4 py-3 focus:outline-none focus:border-turquoise transition-colors transition-all"
            />
            <button class="btn-primary w-full py-3">S'inscrire</button>
          </div>
        </div>
      </div>

      <div class="text-center text-gray-500 text-sm">
        <p>&copy; 2026 Kribi Beach Website. Tous droits réservés.</p>
      </div>
    </div>
  </footer>
</template>
