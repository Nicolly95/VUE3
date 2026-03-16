<template>
  <div>
    
    <button @click="ativar">
        Clique Aqui!
    </button>
    <span v-show="ativou">      <!--  só vai aparecer se a prop 'ativou' for true -->
        Ativado!
    </span>
    
  </div>
</template>

<script>
export default {
  data: () => ({
    ativou: false
  }),
  methods: {
    ativar() {
        this.ativou = !this.ativou  //muda o valor logico de 'ativou'
    }
  }
}
</script>

<style scoped>

</style>