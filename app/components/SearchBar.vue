<script setup>
const city = defineModel({ type: String })
const props = defineProps({
    variant: {
        type: String,
        default: 'md',
        validator: (value) => ['sm', 'md', 'lg'].includes(value)
    }
})

const variantClasses = computed(() => {
    const baseClasses = 'flex items-center border border-gray-300 rounded-lg focus-within:border-blue-500 focus-within:ring-2 focus-within:ring-blue-200 transition-all'

    const sizeClasses = {
        sm: 'px-3 py-1.5 space-x-2',
        md: 'px-4 py-2 space-x-3',
        lg: 'px-6 py-3 space-x-4'
    }

    const iconSizes = {
        sm: 'text-sm',
        md: 'text-base',
        lg: 'text-lg'
    }

    const inputSizes = {
        sm: 'text-sm',
        md: 'text-base',
        lg: 'text-lg'
    }

    return {
        container: `${baseClasses} ${sizeClasses[props.variant]}`,
        icon: iconSizes[props.variant],
        input: inputSizes[props.variant]
    }
})
</script>

<template>
    <div class="w-full max-w-md">
        <div class="relative">
            <div :class="variantClasses.container">
                <label for="search-input" class="border-r border-gray-300 pr-3 cursor-pointer flex items-center">
                    <Icon variant="bi-search" :class="[variantClasses.icon, 'text-gray-400']" />
                </label>
                <input id="search-input" v-model="city"
                    :class="[variantClasses.input, 'flex-1 outline-none bg-transparent placeholder-gray-400']"
                    :placeholder="city ? '' : 'Rechercher une ville...'" type="text" />
            </div>
        </div>
    </div>
</template>
<style scoped></style>