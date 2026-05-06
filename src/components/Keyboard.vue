<script setup lang="ts">

    const keyboard: string[] = "qwertyuiopasdfghjklzxcvbnm".split("")
</script>


<template>
    <div class="keyboard">
        <button v-for="letter in keyboard" :key="letter">
            {{ letter }}
        </button>
    </div>
</template>


<style scoped>

</style>