//Condicionais:
  v-if="seIssoForTrue", v-else caso valor do v-if for false.
  v-show="seIssoForTrue" exibe, se for false, não exibe.

  v-bind: Associa o VALOR da propriedade chamada em ="prop", à tag que está referenciando ela, v-bind:href="link" joga o valor de link para a tag href

<template>
  <div>
    <h2>Informações pessoais:</h2>

    <p>Este email foi passado via props: {{ email }} </p>
    
    <p v-if="esta_trabalhando">Estou trabalhando no momento.</p>
    <p v-else>Não estou trabalhando no momento.</p>

    <p>Utilizo as seguintes tecnologias para o BackEnd: </p>
    <ul>
        <li v-for="(technology, index) in backend_data" v-bind:key="index">
          {{ technology }}
        </li>
    </ul>

    <br>

    <p>Utilizo as seguintes tecnologias para o FrontEnd: </p>
    <ul>
        <li v-for="technology in frontend_data" v-bind:key="technology.id">
          {{ technology.language }}
        </li>
    </ul>

    <button @click="showEmail"> {{ textoBotao }} </button>
    <p v-show="mostrar_email">Mande uma mensagem para: {{ email }}</p>

    <p>Para acessar meu portfolio acesse <a v-bind:href="link" target="_blank">este link</a> </p>

    <MyPicture />
  </div>
</template>

<script>
import MyPicture from './MyPicture.vue';

export default {
  components: {
    MyPicture
  },
  props: {
    email: String
  },
  data: () => ({                  //os dados iniciais das propriedades do component
    esta_trabalhando: true,
    mostrar_email: false,
    email: "nicolly@email.com",
    link: "https://www.google.com",
    textoBotao: "Mostrar email",
    backend_data: ["Java", "Spring Boot"],
    frontend_data: [
      {id:1, language:"HTML"},
      {id:2, language:"CSS"},
      {id:3, language:"JAVASCRIPT"},
      {id:4, language:"VUE"}
    ]
  }),
  methods: {                //açoes disparadas por eventos de clique
    showEmail() {           //quando o evento de clique disparar este metodo showEmail,
      this.mostrar_email = !this.mostrar_email //mostrar_email irá mudar o valor logico

      if(!this.mostrar_email) {
        this.textoBotao = "Mostrar email"
      } else {
        this.textoBotao = "Esconder email"
      }
    }
  }
}
</script>

<style scoped>

</style>























