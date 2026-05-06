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
    }
</style>