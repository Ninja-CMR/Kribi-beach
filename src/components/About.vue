<script setup>
</script>

<template>
  <section class="py-24 bg-white relative overflow-hidden">
    <!-- Tropical Decoration -->
    <div class="absolute top-0 right-0 w-64 h-64 bg-mint-green/10 rounded-full -translate-y-1/2 translate-x-1/2 blur-3xl"></div>
    <div class="absolute bottom-0 left-0 w-96 h-96 bg-turquoise/5 rounded-full translate-y-1/2 -translate-x-1/2 blur-3xl"></div>

    <div class="container mx-auto px-6 grid md:grid-cols-2 gap-16 items-center">
      <div class="relative">
        <div class="absolute inset-0 bg-turquoise rounded-3xl rotate-3 -z-10 opacity-20"></div>
        <img 
          src="https://images.unsplash.com/photo-1540541338287-41700207dee6?auto=format&fit=crop&q=80&w=1200" 
          alt="Détente à Kribi"
          class="rounded-3xl shadow-2xl transform transition-transform hover:scale-105 duration-500"
        />
        <div class="absolute -bottom-8 -right-8 bg-coral text-white p-8 rounded-2xl shadow-xl hidden lg:block">
          <p class="text-3xl font-bold">100%</p>
          <p class="text-sm font-semibold uppercase tracking-wider">Bonheur Tropical</p>
        </div>
      </div>

      <div>
        <h2 class="text-coral uppercase tracking-widest text-sm font-bold mb-4">À Propos de Kribi Beach</h2>
        <h3 class="text-4xl md:text-5xl text-gray-900 mb-6 leading-tight">
          L'Élégance Sauvage Rencontre la <span class="text-turquoise">Fête Tropicale</span>
        </h3>
        <p class="text-lg text-gray-600 mb-8 leading-relaxed">
          Kribi Beach n'est pas seulement une destination, c'est un état d'esprit. Niché entre la forêt équatoriale et l'immensité de l'Océan Atlantique, notre domaine vous offre une expérience unique au Cameroun.
        </p>
        <ul class="space-y-4 mb-10">
          <li class="flex items-center gap-3 font-semibold text-gray-800">
            <span class="w-2 h-2 bg-turquoise rounded-full"></span>
            Plages de sable fin et eaux turquoise
          </li>
          <li class="flex items-center gap-3 font-semibold text-gray-800">
            <span class="w-2 h-2 bg-coral rounded-full"></span>
            Soirées festives et ambiance branchée
          </li>
          <li class="flex items-center gap-3 font-semibold text-gray-800">
            <span class="w-2 h-2 bg-mint-green rounded-full"></span>
            Cuisine locale raffinée et cocktails maison
          </li>
        </ul>
        <router-link to="/activities" class="text-turquoise font-bold flex items-center gap-2 group underline decoration-2 underline-offset-8 decoration-turquoise/30 hover:decoration-turquoise transition-all">
          En savoir plus sur nos activités
          <span class="group-hover:translate-x-2 transition-transform">→</span>
        </router-link>
      </div>
    </div>
  </section>
</template>
