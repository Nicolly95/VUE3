<template>
  
  <Navbar :logo="logo_src" :alt="app_name"/>

  <router-view/>   <!-- isso é o que vai mudar na pagina, as rotas renderizadas -->

  <MyFooter />
</template>

<script>
import MyFooter from './components/MyFooter.vue';
import Navbar from './components/Navbar.vue';

export default {
  name: "App",
  components: {
    Navbar,
    MyFooter
  },
  data() {
    return {
      logo_src: "/img/logo.png",
      app_name: "Make Your Burger"
    }
  }
}


</script>


<style>
  * {
    font-family: Helvetica, Arial, sans-serif;
    padding: 0px;
    margin: 0px;
    box-sizing: border-box;
  }
  .main-container {
    margin: 50px;
    min-height: 300px;
  }
  h1 {
    text-align: center;
    font-size: 42px;
    margin-bottom: 30px;
    color: #222;
  }

</style>






































