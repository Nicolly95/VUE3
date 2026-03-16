//UM COMPONENTE
//o "v-bind", ou ": " (Via única) -> Ele apenas "pega" o valor do seu data() e joga no input, a variável no JavaScript não muda sozinha na renderização. Você teria que criar uma função extra (@input) para capturar o que foi digitado.
//o "v-model" (Mão dupla) -> É um atalho inteligente. Ele faz o v-bind:value (mostra o dado) E o @input (atualiza o dado) ao mesmo tempo.
  Se 'name' mudar no código, o input muda. Se você digitar no input, 'name' muda no código instantaneamente.
//o 'data: ' é o estado do componente, tudo que eu colocar lá dentro se torna reativo, e é onde declaro todas as variáveis utilizadas na View
//o "() => ({ ... })" É a Arrow Function do JavaScript que retorna um objeto
//o " v-bind:style="{...}" " É o CSS inline dinâmico, utilizamos desta forma quando o valor do CSS vem diretamente de uma variável que muda o tempo todo, no caso 'decoration' está dentro de 'data' (local onde contem as propriedades reativas).
//Para elementos com estilo fixos e permanentes, colocamos a estilização dento da tag <style></style>!
//o 'escoped' está dizendo que o estilo estará sendo aplicado a todos elementos que pertencem a este componente, sem vazar para outros componentes da aplicação.
//o {{}} é a interpolação, é uma forma de trazer o valor de uma propriedade / variavel para a renderização.

<template>       <!--  template é o html, o "view" -->
  <h1 v-bind:style="{textDecoration: decoration}">Olá {{ name }}!</h1>
  <input type="text" v-model="name"></input>
  <br>

  <a v-bind:href="link">Link do curso de Vue do Igor</a>
</template>

<script>   //script é o JavaScript, ou "modulo, lógica modular"
  export default {
    name: introducao,
    data: () => ({  
      name: "Nicolly",
      link: "https://igorhalfeld.teachable.com/l/dashboard",
      decoration: "underline"
    })
  }
</script>

<style scoped>
/* CSS fixo fica aqui! */
.texto-azul {
  color: blue;
  font-weight: bold;
}
</style>







