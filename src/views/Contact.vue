<script setup>
import { Mail, Phone, MapPin, Send } from 'lucide-vue-next'
</script>

<template>
  <div class="pt-20">
    <!-- Header -->
    <section class="bg-sandy-yellow py-24 text-white">
      <div class="container mx-auto px-6 text-center">
        <h1 class="text-5xl md:text-7xl mb-6 text-gray-900">Contactez-nous</h1>
        <p class="text-xl max-w-2xl mx-auto text-gray-800 font-body">
          Des questions sur nos services ou envie de personnaliser votre séjour ? Notre équipe est à votre écoute.
        </p>
      </div>
    </section>

    <section class="py-24 bg-white">
      <div class="container mx-auto px-6">
        <div class="grid lg:grid-cols-2 gap-16">
          <!-- Form -->
          <div class="glass-card p-10 md:p-16">
            <h3 class="text-3xl mb-8">Envoyez un Message</h3>
            <form class="space-y-6">
              <div class="grid md:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label class="font-bold text-sm text-gray-700">Nom Complet</label>
                  <input type="text" class="w-full bg-off-white border border-gray-100 rounded-xl px-5 py-3 focus:outline-none focus:border-turquoise" placeholder="John Doe" />
                </div>
                <div class="space-y-2">
                  <label class="font-bold text-sm text-gray-700">Email</label>
                  <input type="email" class="w-full bg-off-white border border-gray-100 rounded-xl px-5 py-3 focus:outline-none focus:border-turquoise" placeholder="john@example.com" />
                </div>
              </div>
              <div class="space-y-2">
                <label class="font-bold text-sm text-gray-700">Sujet</label>
                <select class="w-full bg-off-white border border-gray-100 rounded-xl px-5 py-3 focus:outline-none focus:border-turquoise appearance-none">
                  <option>Réservation</option>
                  <option>Activités de Groupe</option>
                  <option>Événement/Mariage</option>
                  <option>Autre</option>
                </select>
              </div>
              <div class="space-y-2">
                <label class="font-bold text-sm text-gray-700">Message</label>
                <textarea rows="6" class="w-full bg-off-white border border-gray-100 rounded-xl px-5 py-3 focus:outline-none focus:border-turquoise" placeholder="Dites-nous tout..."></textarea>
              </div>
              <button class="w-full btn-primary py-4 flex items-center justify-center gap-3">
                Envoyer le Message <Send class="w-5 h-5" />
              </button>
            </form>
          </div>

          <!-- Info & Map -->
          <div class="space-y-12">
            <div class="grid sm:grid-cols-2 gap-8">
              <div class="p-8 bg-turquoise/5 rounded-3xl">
                <Mail class="text-turquoise w-8 h-8 mb-4" />
                <h4 class="font-bold text-gray-900 mb-2">Email</h4>
                <p class="text-gray-600">contact@kribibeach.cm</p>
              </div>
              <div class="p-8 bg-coral/5 rounded-3xl">
                <Phone class="text-coral w-8 h-8 mb-4" />
                <h4 class="font-bold text-gray-900 mb-2">Téléphone</h4>
                <p class="text-gray-600">+237 6XX XXX XXX</p>
              </div>
            </div>

            <div class="space-y-4">
              <div class="flex items-center gap-4 mb-4">
                <MapPin class="text-sandy-yellow w-8 h-8" />
                <h4 class="text-2xl font-bold">Kribi, Cameroun</h4>
              </div>
              <p class="text-gray-600 mb-8">Nous sommes situés le long de la côte, à quelques minutes des chutes de la Lobé. L'accès est fléché depuis le centre-ville.</p>
              
              <!-- Map Placeholder/Iframe -->
              <div class="rounded-3xl overflow-hidden shadow-2xl h-[400px] bg-gray-100 relative grayscale hover:grayscale-0 transition-all duration-700">
                <iframe 
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d15949.743778546115!2d9.9073!3d2.9377!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x1064000000000001%3A0x0!2zMsKwNTYnMjUuNyJOIDnCsDU0JzI2LjMiRQ!5e0!3m2!1sfr!2scm!4v1234567890" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
