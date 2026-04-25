<script setup>
defineProps({
  data: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="w-full max-w-2xl mx-auto">
    <div v-if="data"
      class="bg-gradient-to-br from-blue-400 via-blue-500 to-blue-600 rounded-3xl shadow-2xl p-8 text-white transform hover:scale-105 transition-transform duration-300">
      <!-- En-tête avec ville et Pays -->
      <div class="text-center mb-8">
        <h2 class="text-4xl font-bold mb-2">{{ data?.location?.name }}</h2>
        <p class="text-blue-100 text-lg">{{ data?.location?.country }}</p>
      </div>

      <!-- Température principale -->
      <div class="text-center mb-8">
        <div class="flex items-center justify-center gap-6">
          <img v-if="data?.current?.condition?.icon" :src="'https:' + data?.current?.condition?.icon"
            :alt="data?.current?.condition?.text" class="w-24 h-24" />
          <div>
            <p v-if="data?.current?.temp_c" class="text-6xl font-bold">{{ Math.round(data?.current?.temp_c) }}°C</p>
            <p class="text-blue-100 text-lg mt-1">{{ data?.current?.condition?.text }}</p>
          </div>
        </div>
      </div>

      <!-- Ressenti -->
      <div class="text-center mb-8">
        <p v-if="data?.current?.feelslike_c" class="text-blue-100 text-lg">Ressenti {{
          Math.round(data?.current?.feelslike_c) }}°C</p>
      </div>

      <!-- Détails supplémentaires -->
      <div class="grid grid-cols-3 gap-6 bg-white/20 backdrop-blur-sm rounded-2xl p-6">
        <div class="text-center">
          <i class="bi bi-droplet-fill text-3xl mb-2"></i>
          <p class="text-sm text-blue-100">Humidité</p>
          <p class="font-semibold text-lg">{{ data?.current?.humidity }}%</p>
        </div>
        <div class="text-center">
          <i class="bi bi-wind text-3xl mb-2"></i>
          <p class="text-sm text-blue-100">Vent</p>
          <p class="font-semibold text-lg">{{ data?.current?.wind_kph }} km/h</p>
        </div>
        <div class="text-center">
          <i class="bi bi-sun text-3xl mb-2"></i>
          <p class="text-sm text-blue-100">UV</p>
          <p class="font-semibold text-lg">{{ data?.current?.uv }}</p>
        </div>
      </div>

      <!-- Informations supplémentaires -->
      <div class="grid grid-cols-2 gap-4 mt-6">
        <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 text-center">
          <i class="bi bi-thermometer-half text-2xl mb-1"></i>
          <p class="text-xs text-blue-100">Pression</p>
          <p class="font-semibold">{{ data?.current?.pressure_mb }} mb</p>
        </div>
        <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 text-center">
          <i class="bi bi-eye text-2xl mb-1"></i>
          <p class="text-xs text-blue-100">Visibilité</p>
          <p class="font-semibold">{{ data?.current?.vis_km }} km</p>
        </div>
      </div>

      <!-- Heure de mise à jour -->
      <div class="text-center mt-6">
        <p v-if="data?.current?.last_updated" class="text-sm text-blue-100">Dernière mise à jour: {{
          data?.current?.last_updated }}</p>
      </div>
    </div>

    <!-- État vide -->
    <div v-else class="bg-white rounded-3xl shadow-xl p-12 text-center border-2 border-dashed border-gray-300">
      <i class="bi bi-cloud-sun text-8xl text-gray-300 mb-6"></i>
      <h3 class="text-2xl font-semibold text-gray-700 mb-3">Aucune donnée météo</h3>
      <p class="text-gray-500 mb-6">Entrez le nom d'une ville pour voir la météo</p>
      <div class="flex justify-center gap-3 text-sm text-gray-400">
        <span class="px-3 py-2 bg-gray-100 rounded-lg">Ex: Paris</span>
        <span class="px-3 py-2 bg-gray-100 rounded-lg">Ex: London</span>
        <span class="px-3 py-2 bg-gray-100 rounded-lg">Ex: Tokyo</span>
      </div>
    </div>
  </div>
</template>