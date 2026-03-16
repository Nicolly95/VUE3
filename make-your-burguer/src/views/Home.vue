<template>
  
  <div class="container-home">

    <Banner />
    <div class="main-container">    
      <h1>Monte o seu burguer:</h1>
      <BurguerForm />
    </div>

  </div>
  
</template>

<script>
import Banner from '../components/Banner.vue';
import BurguerForm from '../components/BurguerForm.vue';

export default {
  components: {
    Banner,
    BurguerForm
  },
  data: () => ({
    
  })
}
</script>

<style scoped>
    .container-home {
      background-color: #EEE;
    }
</style>
















