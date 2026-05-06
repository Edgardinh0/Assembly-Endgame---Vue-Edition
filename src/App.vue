<script setup lang="ts">
  import Header from './components/Header.vue';
  import LanguagesList from './components/LanguagesList.vue';
  import Letters from './components/Letters.vue';
  import Keyboard from './components/Keyboard.vue';
  import { ref } from 'vue';

  const word = ref('vueapp')
</script>


<template>
  <main>
    <Header />
    <LanguagesList />
    <Letters :word="word" />
    <Keyboard />
  </main>
</template>


<style>
  main {
    background-color: #262626;
    width: 100vw;
    height: 100vh;

    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    font-family: Roboto, sans-serif;
    color: rgba(245, 245, 245, 0.899)
  }
</style>
