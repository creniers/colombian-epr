<script setup>
import { ref } from "vue";
import { onSlideEnter } from "@slidev/client";

const props = defineProps({
    to: Number,
    decimals: { type: Number, default: 0 },
    duration: { type: Number, default: 1200 },
});
const value = ref(0);

onSlideEnter(() => {
    value.value = 0;
    let start;
    const step = (t) => {
        start ??= t;
        const p = Math.min((t - start) / props.duration, 1);
        value.value = props.to * p;
        if (p < 1) requestAnimationFrame(step);
    };
    requestAnimationFrame(step);
});
</script>

<template>
    <span>{{
        value.toLocaleString("fr-FR", {
            minimumFractionDigits: decimals,
            maximumFractionDigits: decimals,
        })
    }}</span>
</template>
