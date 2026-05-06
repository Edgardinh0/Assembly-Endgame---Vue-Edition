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
        gap: 10px;
        margin: 3rem;
    }

    .letter-container > div {
        background-color: #3d3d3d;
        border-bottom: solid 2px white;
        padding: 10px;
        font-size: 2rem;
    }
</style>