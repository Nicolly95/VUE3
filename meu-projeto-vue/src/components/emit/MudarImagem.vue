//este é o componente filho de Picture e ele emite um evento chamado 'mudarImagem'
//O emit faz com que um elemento pai e um elemento filho possam ambos sofrerem efeitos colaterais ao evento de clique de emit ...

<template>
  <div>
    
    <button @click="$emit('mudarImagem')">  <!--  o 'emit' diz emita essa função ?  -->
        Trocar a imagem do perfil
    </button>
    
  </div>
</template>

<script>
export default {
  emits: ['mudarImagem'],
  data: () => ({
    
  })
}
</script>

<style scoped>

</style>