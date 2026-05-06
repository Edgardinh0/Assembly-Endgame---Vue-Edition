<script setup lang="ts">
    import { Languages } from '@/utils/language';

    const {wrongGuesses} = defineProps<{wrongGuesses: number}>()
</script>


<template>
    <div class="language-list">
        <span v-for="(lang, index) in Languages" :style="{backgroundColor: lang.backgroundColor, color: lang.color}"
        :class="{dead: wrongGuesses > index }">
            {{ lang.name }}
        </span>
    </div>
    
</template>


<style scoped>
    .language-list {
        display: flex;
        align-items: center;
        justify-content: center;

        flex-wrap: wrap;
        gap: 10px;

        width: 400px;

        margin: 1rem;
    }

    span {
        font-size: 1.3rem;
        padding: 0.3rem;
        border-radius: 10px;
        position: relative;
    }

    .dead::before {
        content: "💀";
        position: absolute;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 10px;
        border: none;
        height: 100%;
        width: 100%;
        font-size: 0.85rem;
        top: 0;
        left: 0;
        background-color: rgba(0, 0, 0, 0.7);
    }
</style>