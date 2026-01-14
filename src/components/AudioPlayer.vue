<script setup>
import { ref } from 'vue'
import { Volume2, VolumeX, Music } from 'lucide-vue-next'

const isPlaying = ref(false)
const audioRef = ref(null)

const togglePlay = () => {
  if (!audioRef.value) return
  
  if (isPlaying.value) {
    audioRef.value.pause()
  } else {
    audioRef.value.play()
  }
  isPlaying.value = !isPlaying.value
}
</script>

<template>
  <div class="fixed bottom-6 left-6 z-50 flex items-center gap-3">
    <button 
      @click="togglePlay"
      class="bg-white/80 backdrop-blur-md p-4 rounded-full shadow-xl hover:bg-white transition-all transform hover:scale-110 group border border-turquoise/20"
      title="Musique Lo-Fi Kribi"
    >
      <Volume2 v-if="isPlaying" class="text-turquoise w-6 h-6 animate-pulse" />
      <VolumeX v-else class="text-gray-400 w-6 h-6" />
    </button>
    
    <div 
      v-if="isPlaying"
      class="bg-white/80 backdrop-blur-md px-4 py-2 rounded-2xl shadow-lg border border-turquoise/20 flex items-center gap-3 animate-in fade-in slide-in-from-left duration-500"
    >
      <Music class="text-coral w-4 h-4" />
      <span class="text-xs font-semibold text-gray-700 whitespace-nowrap">Kribi Lo-Fi Beats</span>
    </div>

    <!-- Background Audio (Example Lo-Fi Stream/File) -->
    <!-- Using a royalty-free lo-fi track placeholder -->
    <audio 
      ref="audioRef" 
      loop 
      src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"
    ></audio>
  </div>
</template>
