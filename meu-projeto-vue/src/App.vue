<!-- a palavra 'setup' faz export deste componente para a web e o import dos componentes  que eu importo dentro do template, de forma automatica -->

<template>
  <main>
    <!-- <Pessoa /> -->
    <!-- <PrimeiroComponente /> -->
     <MyPicture />
    </main>
</template>

<script setup>
// Aqui você importa os componentes criados
import MyPicture from './components/emit/MyPicture.vue';
import Pessoa from './components/formulario/Pessoa.vue';
import PrimeiroComponente from './components/reutilizacao/PrimeiroComponente.vue';
</script>











































