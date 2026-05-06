<script setup lang="ts">
    defineProps({ word: String})
</script>


<template>
    <div class="letter-container">
        <div v-for="letter in word">{{ letter }}</div>
    </div>
</template>


<style scoped>
    .letter-container {
        display: flex;
    }
</style>