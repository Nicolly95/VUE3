//diretiva v-for: é o laço de repetição do vue
//v-for="(task, index) in tasks" -> Percorra cada item de tasks, cada item atual será chamado de 'task' e terá o seu próprio index (posiçao do item atual no array de tasks).
//:key="`${task} - ${index}`" está criando uma CHAVE ÚNICA para cada item task da iteração
//v-bind:key="index" está apassando o valor do index ao valor de key 
//@click="() => showList = !showList" ação de clique, se showList for true, muda para false, e vice versa ao clicar no botão.
//a diretiva 'v-focus' não existe, estou criando ela no script, e usando no input. Diretivas contem nome, são objetos com propriedades (hooks).
//Diretivas personalizadas ensinam ao HTML um novo comportamento que ele não tem nativamente.

<template>
  <div class="container">
    <h1>Aula de Diretivas</h1>
    <h2>Lista de tarefas: </h2>

    <div class="c-row">
        <button @click="() => showList = !showList">
        Ver a lista!
        </button>

        <input type="text" 
            v-focus
            placeholder="Um input com autofocus criado de forma personalizada"
        />
    </div>
    

    <br>

    <ul v-if="showList">
        <li v-for="(task, index) in tasks"
            v-bind:key="index"
        >
            {{  task.name  }}   <!--  retorna o name de cada task iterada -->
        </li>
    </ul>

    
  </div>
</template>

<script >
const focus = {                 //criação de diretiva personalizada
    mounted: (el) => {
        el.focus()
    }
}

export default {
  name: "Diretivas",        //isso é o nome do proprio componente
  directives: {
    focus: focus 
  },
  data: () => ({
    showList: false,
    tasks: [
        { name: "Fazer a aula de diretivas", isDone: false}
    ]
  })
}
</script>

<style scoped>

    .container {
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        margin: auto;
    }
    .c-row {
        display: flex;
        flex-direction: column;
        gap: 10px;
        width: 50vw;
        margin: auto;
    }
    button {
        width: 400px;
        padding: 10px;
        background-color: rgb(58, 143, 255);
        border-radius: 5px;
        border: none;
        margin: auto;
        transition: all ease 0.3s;
    }
    button:hover {
        opacity: 0.5;
        transition: all ease 0.3s;
    }
    input {
        width: auto;
        height: 40px;
        padding: 0 10px;
    }
</style>


































