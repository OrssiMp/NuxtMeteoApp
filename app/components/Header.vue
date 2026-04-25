<template>
    <header class="bg-white flex justify-between items-center p-4 shadow">

        <h1 class="text-2xl font-bold text-green-400">Metéo App</h1>
        <nav class="flex gap-4">
            <NuxtLink to="/" class=" hover:text-green-300 transition-colors border-b-2 border-green-400 text-green-400">
                <i class=" bi-house-door text-3xl sm:text-2xl" /> <span class="hidden md:inline">Dashboard</span>
            </NuxtLink>
            <NuxtLink to="/forecast" class=" hover:text-green-300 transition-colors border-b-2 border-transparent">
                <i class="bi bi-cloud-sun text-3xl sm:text-2xl" /> <span class="hidden md:inline">Forecast</span>
            </NuxtLink>
            <NuxtLink to="/radar" class=" hover:text-green-300 transition-colors border-b-2 border-transparent">
                <i class="bi bi-map text-3xl sm:text-2xl md:text-3xl" /> <span class="hidden md:inline">Radar</span>
            </NuxtLink>
            <NuxtLink to="/settings" class=" hover:text-green-300 transition-colors border-b-2 border-transparent">
                <i class="bi bi-gear text-3xl md:text-2xl md:text-3xl" /> <span class="hidden md:inline">Settings</span>
            </NuxtLink>
            <Icon name="bi-bell-fill" class="text-3xl md:text-2xl md:text-3xl" />
        </nav>
    </header>
</template>

<script setup>
defineOptions({
    name: 'AppHeader'
})
</script>