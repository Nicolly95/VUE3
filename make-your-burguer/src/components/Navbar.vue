<template>
  <div id="nav">

    <!-- esse router-link tbm manda para home, quando clicar na logo! -->
    <router-link to="/" id="logo_url">  
        <img :src="logo" :alt="alt" id="logo">
    </router-link>
    <router-link to="/">Home</router-link>
    <router-link to="/pedidos">Pedidos</router-link>
  </div>
</template>

<script>
export default {
  props: ["logo", "alt"],
  data: () => ({
    
  })
}
</script>

<style scoped>
    #nav {
      background-color: #222;
      border-bottom: 4px solid #111;
      padding: 15px 50px;
      display: flex;
      justify-content: flex-end;
      align-items: center;
    }
    #nav #logo_url {
      margin: auto;
      margin-left: 0;
    }
    #logo {
      width: 40px;
      height: 40px;
    }
    #nav a {
      color: #FCBA03;
      text-decoration: none;
      margin: 12px;
      transition: 0.5s;
    }
    #nav a:hover {
      color: #FFF;
    }


</style>











































