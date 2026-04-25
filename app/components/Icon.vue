<template>
    <i :class="'bi ' + props.variant" />
</template>
<script setup>
const props = defineProps({
    variant: {
        default: 'bi-question',
        type: String
    }
})
defineOptions({
    name: 'AppIcon'
})
</script>