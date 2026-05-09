<script setup lang="ts">
  import Header from './components/Header.vue';
  import LanguagesList from './components/LanguagesList.vue';
  import Letters from './components/Letters.vue';
  import Keyboard from './components/Keyboard.vue';
  import { words } from './utils/words';
  import { computed, ref } from 'vue';

  const word = ref<string>(getNewWord())
  const guessedLetters = ref<string[]>([])
  const wrongGuesses = computed<number>(() => {
    return guessedLetters.value.filter(letter => !word.value.includes(letter)).length
  })
  
  const isGameWon = computed<boolean>(() => (word.value.split('').every(letter => guessedLetters.value.includes(letter))))
  const isGameLost = computed<boolean>(() => (wrongGuesses.value == 8))
  const isGameOver = computed<boolean>(() => (isGameLost.value || isGameWon.value))

  function getNewWord(): string {
    return words[Math.floor(Math.random() * words.length)] as string
  }

  const handleGuess = (letter: string) => {
    if (!guessedLetters.value.includes(letter)) {
      guessedLetters.value.push(letter)
    }
  }

  const handleNewGame = () => {
    word.value = getNewWord();
    guessedLetters.value = []
  }

  console.log(isGameWon.value, word.value, guessedLetters.value)

</script>


<template>
  <main>
    <Header />
    <LanguagesList :wrongGuesses="wrongGuesses"/>
    <Letters :word="word" :guessedLetters="guessedLetters" :isGameOver="isGameOver" :isGameLost="isGameLost"/>
    <Keyboard 
      :guessedLetters="guessedLetters" 
      :wrongGuesses="wrongGuesses" 
      :isGameOver="isGameOver"
      @guess-letter="handleGuess"
    />
    <button class="new-game-button" v-show="isGameOver" @click="handleNewGame">NewGame</button>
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

  .new-game-button {
    border: none;
    font-family: Roboto, sans-serif;
    font-size: 1.5rem;
    padding: 1rem;
    border-radius: 1rem;
    cursor: pointer;
    background-color: rgba(79, 248, 127, 0.864);
    font-weight: 500;
  }
</style>
