<script setup lang="ts">
    import { Languages } from '@/utils/language';
</script>


<template>
    <div class="language-list">
        <span v-for="lang in Languages" :style="{backgroundColor: lang.backgroundColor, color: lang.color}">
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
    }
</style>