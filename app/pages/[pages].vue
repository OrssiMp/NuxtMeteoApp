<template>
    <div class="min-h-screen flex items-center justify-center flex-col space-y-6">
        <div>
            <i class="bi bi-exclamation-triangle-fill text-6xl" />
        </div>
        <p class="text-2xl font-bold">pages: /{{ $route.params.pages }} en développement</p>
        <NuxtLink to="/" class="underline underline-offset-4 text-md font-semibold">Retour à l'accueil</NuxtLink>
    </div>
</template>
<style scoped>
* {
    background-color: #020420;
    color: white;
}
</style>