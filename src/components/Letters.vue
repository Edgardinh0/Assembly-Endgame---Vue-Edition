<script setup lang="ts">
    const props = defineProps<{
        word: string,
        guessedLetters: string[],
        isGameOver: boolean,
        isGameLost: boolean
    }>()

    function shouldReveal ( letter: string): boolean {
        return props.guessedLetters.includes(letter) || props.isGameOver
    }
</script>


<template>
    <div class="letter-container">
        <div v-for="(letter, index) in word" :key="index" :class="['letter', isGameLost && !guessedLetters.includes(letter) ? 'missed' : '']">{{ shouldReveal(letter) ? letter : '' }}</div>
    </div>
</template>


<style scoped>
    .letter-container {
        display: flex;
        gap: 10px;
        margin: 3rem;
    }

    .letter {
        background-color: #3d3d3d;
        border-bottom: solid 2px white;
        padding: 5px;
        width: 30px;
        height: 50px;
        font-size: 40px;
        font-weight: 500;
        text-align: center;
    }

    .letter.missed {
        color: rgba(253, 47, 47, 0.736)
    }
</style>