<script setup lang="ts">
  import Header from './components/Header.vue';
  import LanguagesList from './components/LanguagesList.vue';
</script>


<template>
  <main>
    <Header></Header>
    <LanguagesList />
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

    font-family: Roboto, sans-serif;
    color: rgba(245, 245, 245, 0.899)
  }
</style>
