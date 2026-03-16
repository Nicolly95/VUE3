<template>
  <div>
    <h1>Aula de LifeCycle</h1>
    
    <p>Olá, meu nome é {{ name }} </p>
  </div>
</template>

<script>
export default {
  data: () => ({            //data guarda os dados em estado inicial
    name: "Nome ainda não foi definido"
  }),
  created() {             //Aqui solicitamos os dados do BD com fetch() ou axios
    setTimeout(() => {
        this.name = "Cristopher"
    }, 1000);
  },
  mounted() {   //disparado quando o elemento estiver na tela com os valores carregados
    setTimeout(() => {
        this.name = "Nicolly"
    }, 2000);
  }
}
</script>

<style scoped>

</style>