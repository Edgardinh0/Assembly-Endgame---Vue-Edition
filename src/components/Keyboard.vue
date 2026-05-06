<script setup lang="ts">

    const keyboard: string[] = "qwertyuiopasdfghjklzxcvbnm".split("")

    const {guessedLetters, wrongGuesses, isGameOver} = defineProps<{guessedLetters: string[]; wrongGuesses: number; isGameOver: boolean}>()

    const guessLetter = (letter: string) => {
        !guessedLetters.includes(letter) ? guessedLetters.push(letter) : null
        console.log(wrongGuesses)
    }
</script>


<template>
    <div class="keyboard" :style="isGameOver ? {pointerEvents: 'none' , opacity: 0.4} : {}">
        <button v-for="letter in keyboard" :key="letter" @click="() => guessLetter(letter)">
            {{ letter }}
        </button>
    </div>
</template>


<style scoped>
    .keyboard {
        margin: 2rem;
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 10px;
        width: 600px;
    }

    .keyboard > button {
        font-size: 2.5rem;
        width: 50px;
        height: 70px;
        border: none;
        background-color: rgba(240, 248, 255, 0.902);
    }

    .keyboard > button:hover {
        cursor: pointer;
    }
</style>