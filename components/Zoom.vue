<script setup>
import { ref } from "vue";
defineProps({ src: String, alt: String });
const open = ref(false);
</script>

<template>
    <img
        :src="src"
        :alt="alt"
        class="w-16 h-16 object-cover rounded-lg cursor-zoom-in"
        @click.stop="open = true"
    />
    <Teleport to="body">
        <div
            v-if="open"
            class="fixed inset-0 z-100 bg-black/85 flex items-center justify-center cursor-zoom-out"
            @click.stop="open = false"
        >
            <img
                :src="src"
                :alt="alt"
                class="max-w-[90vw] max-h-[90vh] rounded-lg"
            />
        </div>
    </Teleport>
</template>
