<template>
    <div class="card-inner" :class="{ 'flipped': card.flipped }">
        <div class="card-face front">
            {{ card.value }}
        </div>
        <div class="card-face back">
            <img :src="liuhanli" alt="Card Back" class="card-back-img" />
        </div>
    </div>
</template>

<script setup>

const { card } = defineProps({
    card: {
        type: Object,
        required: true
    }
});


</script>