<script setup>
const config = useRuntimeConfig()
const API_KEY = config.public.apiKey

const city = ref("Brazzaville")

const { data, pending, error, refresh } = await useFetch(
  () =>
    `https://api.weatherapi.com/v1/current.json?key=${API_KEY}&q=${city.value}`,
  {
    immediate: false
  }
)

const search = () => {
  console.log('API_KEY:', API_KEY)
  console.log('City:', city.value)
  console.log('URL complète:', `https://api.weatherapi.com/v1/current.json?key=${API_KEY}&q=${city.value}`)
  refresh()
}
</script>

<template>
  <div>
    <Header />
    <main class="min-h-screen bg-gradient-to-br from-blue-50 to-blue-100 flex items-center justify-center p-6">
      <div class="w-full max-w-4xl flex flex-col items-center space-y-10">
        <!-- Section de recherche -->
        <div class="text-center space-y-6 w-full max-w-2xl">
          <div class="space-y-4">
            <h1 class="text-5xl font-bold text-gray-800">Météo App</h1>
            <p class="text-xl text-gray-600">Consultez la météo de n'importe quelle ville</p>
          </div>
          <SearchBar v-model="city" variant="lg" @change="search" />
        </div>

        <!-- Section d'état -->
        <div class="flex justify-center w-full">
          <div v-if="pending" class="flex items-center gap-3 text-blue-600 bg-white px-6 py-3 rounded-lg shadow-md">
            <div class="animate-spin rounded-full h-6 w-6 border-b-2 border-blue-600"></div>
            <span class="font-medium">Chargement...</span>
          </div>
          <div v-else-if="error" class="bg-red-50 border border-red-200 rounded-xl p-4 text-red-700 shadow-md">
            <i class="bi bi-exclamation-triangle-fill mr-2"></i>
            Erreur lors de la récupération des données
          </div>
        </div>

        <!-- Section des données -->
        <div class="flex justify-center w-full">
          <WeatherCard v-if="data" :data="data" />
          <div v-else class="w-full max-w-2xl">
            <div class="bg-white rounded-3xl shadow-xl p-12 text-center border-2 border-dashed border-gray-300">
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
        </div>
      </div>
    </main>
  </div>
</template>