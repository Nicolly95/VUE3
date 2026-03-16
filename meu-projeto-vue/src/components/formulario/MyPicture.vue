<template>
  <img :src="avatar" :alt="descricao">
</template>

<script>
export default {
  data: () => ({
    avatar: "../../../public/img/avatar.jpg",
    descricao: "programadora"
  })
}
</script>

<style scoped>

</style>