<script setup lang="ts">
import SearchBar from '~/components/SearchBar.vue';

</script>

<template>
    <div id="header" class="flex items-center justify-between p-4 bg-white gap-6 shadow shadow-gray-100/70">
        <header class="flex items-center gap-4">
            <h1 class="text-2xl font-bold text-green-500">Meteo App</h1>
            <nav class="space-x-4 hidden md:block">
                <a href="" class="text-gray-700 hover:text-green-500 " active>Dashboard</a>
                <a href="" class="text-gray-700 hover:text-green-500">Forecast</a>
                <a href="" class="text-gray-700 hover:text-green-500">Radar</a>
                <a href="" class="text-gray-700 hover:text-green-500">Settings</a>
            </nav>
        </header>
        <search-bar />
        <main class="p-6">
            <slot />
        </main>
    </div>
</template>
<style scoped>
a[active] {
    color: #10b981;
    border-bottom: 2px solid #10b981;
}
</style>