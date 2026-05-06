<script setup lang="ts">
  import Header from './components/Header.vue';
  import LanguagesList from './components/LanguagesList.vue';
  import Letters from './components/Letters.vue';
  import Keyboard from './components/Keyboard.vue';
  import { computed, ref } from 'vue';

  const word = ref<string>('vueapp')
  const guessedLetters = ref<string[]>([])
  const wrongGuesses = computed<number>(() => {
    return guessedLetters.value.filter(letter => !word.value.includes(letter)).length
  })
  
  const isGameWon = computed<boolean>(() => (guessedLetters.value.filter(letter => word.value.includes(letter)).length === word.value.length))
  const isGameLost = computed<boolean>(() => (wrongGuesses.value == 8))
  const isGameOver = computed<boolean>(() => (isGameLost.value || isGameWon.value))

</script>


<template>
  <main>
    <Header />
    <LanguagesList :wrongGuesses="wrongGuesses"/>
    <Letters :word="word" />
    <Keyboard :guessedLetters="guessedLetters" :wrongGuesses="wrongGuesses" :isGameOver="isGameOver"/>
    <button v-show="isGameOver">NewGame</button>
  </main>
</template>


<style>
  main {
    background-color: #262626;
    width: 100vw;
    height: 80%;

    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    font-family: Roboto, sans-serif;
    color: rgba(245, 245, 245, 0.899)
  }
</style>
