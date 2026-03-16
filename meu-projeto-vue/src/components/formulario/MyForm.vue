<template>
  <div>
    <h1>Formulario: </h1>

    <form action="" @submit="enviar_formulario($event)">

        <div>
          <input type="text" v-model="name"/>
        </div>
        <div>
          <input type="text" v-model="email"/>
        </div>
        
        <div>
          <Submit />
        </div>
        

    </form>
    
  </div>
</template>

<script>
import Input from './Input.vue';
import Submit from './Submit.vue';

export default {
  components: {
    Input,
    Submit
  },
  data: () => ({      //dados iniciais começam vazios
    name: "",
    email: ""
  }),
  methods: {
    enviar_formulario(event) {

      event.preventDefault();

      //this. acessa o data e atribui o valor a uma nova variavel chamada 'name' que conterá o mesmo valor setado em 'name' no data
      const name = this.name;   
      const email = this.email;

      console.log("Nome: " + name);
      console.log("Email: " + email);

      //O proximo passo seria fazer uma requisição ajax para o servidor para inserir este usuário, enviando dados de 'name' e 'email'
    }
  }

}
</script>































<style scoped>

</style>