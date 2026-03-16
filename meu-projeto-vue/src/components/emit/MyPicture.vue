<template>
  <div>    
    <img :src="avatar" :alt="descricao">
    <MudarImagem @mudar-imagem="trocarImagem"/>
  </div>
</template>

<script>
import MudarImagem from './MudarImagem.vue';

export default {
  components: {
    MudarImagem
  },
  data: () => ({
    avatar: "../../../public/img/avatar.jpg"
  }),
  methods: {
    trocarImagem() {
      this.avatar = "../../../public/img/avatar2.jpg"
    }
  }
}
</script>

<style scoped>

</style>




























































