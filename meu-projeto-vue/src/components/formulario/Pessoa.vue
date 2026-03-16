<template>
  <div>
    <h1>Esta é a descrição da pessoa: {{ nome }} </h1>
    <Info />
    <MyForm />
  </div>
</template>

<script>
import MyForm from './MyForm.vue';
import Info from './Info.vue';

export default {
  components: {   //da a autorização ao componente Pessoa de usar os componentes importados
    MyForm,
    Info
  },
  data: () => ({
    nome: "Nicolly"
  })
}
</script>

<style scoped>

</style>