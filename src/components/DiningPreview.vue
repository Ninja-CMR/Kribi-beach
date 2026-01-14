<template>
  <section class="py-24 bg-sandy-yellow/10">
    <div class="container mx-auto px-6 grid lg:grid-cols-2 gap-16 items-center">
      <div class="order-2 lg:order-1">
        <h2 class="text-sandy-yellow uppercase tracking-widest text-sm font-bold mb-4">Saveurs Tropicales</h2>
        <h3 class="text-4xl text-gray-900 mb-8 leading-tight">La Gastronomie du Littoral dans une <span class="text-coral">Ambiance Festive</span></h3>
        <p class="text-lg text-gray-600 mb-10 leading-relaxed">
          Goûtez aux fameuses crevettes de Kribi, grillées à la perfection avec des épices locales, ou savourez nos cocktails maison les pieds dans le sable devant un coucher de soleil spectaculaire.
        </p>
        
        <div class="flex flex-wrap gap-8 mb-12">
          <div class="flex items-center gap-4">
            <div class="bg-white p-3 rounded-xl shadow-md"><span class="text-2xl">🦐</span></div>
            <div>
              <p class="font-bold text-gray-900">Spécialités de Mer</p>
              <p class="text-sm text-gray-500">Pêche du jour 100% fraîche</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="bg-white p-3 rounded-xl shadow-md"><span class="text-2xl">🍹</span></div>
            <div>
              <p class="font-bold text-gray-900">Beach Bar</p>
              <p class="text-sm text-gray-500">Happy Hours & Sunsets</p>
            </div>
          </div>
        </div>
        
        <div class="grid grid-cols-2 gap-4">
          <img src="https://images.unsplash.com/photo-1544144433-d50aff500b91?auto=format&fit=crop&q=80&w=400" class="rounded-2xl shadow-lg h-48 w-full object-cover" />
          <img src="https://images.unsplash.com/photo-1551024709-8f23befc6f87?auto=format&fit=crop&q=80&w=400" class="rounded-2xl shadow-lg h-48 w-full object-cover mt-8" />
        </div>
      </div>

      <div class="order-1 lg:order-2 relative">
        <div class="absolute -inset-4 bg-coral/20 rounded-[4rem] -rotate-6 scale-105 z-0"></div>
        <img 
          src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&q=80&w=1000" 
          alt="Cuisine de Kribi"
          class="relative z-10 rounded-[3rem] shadow-2xl"
        />
      </div>
    </div>
  </section>
</template>
