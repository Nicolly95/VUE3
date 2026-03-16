//@click="() => showList = !showList" ação de clique que chama metodo 


<template>
  <div class="container">
    <h1>Aula de Eventos e Metodos</h1>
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

<script>
const focus = {                 //criação de diretiva personalizada
    mounted: (el) => {
        el.focus()
    }
}

export default {
  name: "eventos-e-metodos",
  directives: {
    focus: focus 
  },
  data: () => ({
    showList: false,
    tasks: [
        { name: "Fazer a aula de diretivas", isDone: false}
    ]
  }),
  methods: {
    handleShowList () {     
        this.showList = !this.showList          //se showList for true, muda para false
    },
    remove (task) {
        //retorna lista de array sem o elemento cujo nome seja igual ao nome da tasks
        this.tasks = this.tasks.filter(t => t.name !== task.name)   
    }
  }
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























