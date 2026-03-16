<!-- os v-model deste componente estão fazendo com que os valores inseridos nestas propriedades estarao sendo passadas para o data(), para posteriormente irem para o BD. -->
<!-- o uso do '.this' da acesso ao data() !  -->
<!-- Veja que 'pao' é apenas o elemento sendo iterado no array de paes (este sim existe no BD) -->

<template>
  <div >

    <p>Aqui irá um componente de mensagem que avisará quando um pedido for realizado com sucesso</p>

    <div>
        <form id="burger-form" @submit="createBurger">
            <div class="input-container">
                <label for="nome">Nome do Cliente: </label>
                <input type="text" id="nome" name="nome" v-model="nome" placeholder="Digite seu nome">
            </div>
            <div class="input-container">
                <label for="pao">Escolha o seu pão preferido: </label>
                <select id="pao" name="pao" v-model="pao">
                    <option value="">Selecione o seu pão</option>
                    <option v-for="pao in paes" :key="pao.id" :value="pao.tipo"> 
                        {{ pao.tipo }} 
                    </option>
                </select>
            </div>
            <div class="input-container">
                <label for="carne">Escolha sua carne preferida: </label>
                <select id="carne" name="carne" v-model="carne">
                    <option value="">Selecione a carne</option>
                    <option v-for="carne in carnes" :key="carne.id" :value="carne.tipo"> 
                        {{ carne.tipo }} 
                    </option>
                </select>
            </div>
            <div id="opcionais-container" class="input-container">
                <label id="opcionais-title" for="opcionais">Escolha os acompanhamentos: </label>
                <div class="checkbox-container" v-for="opcional in opcionaisdata" :key="opcional.id">
                    <input type="checkbox" name="opcionais" v-model="opcionais" :value="opcional.tipo">
                    <span>{{ opcional.tipo }}</span>
                </div>
            </div>

            <div class="input-container">
                <input type="submit" class="submit-btn" value="Criar meu Burger!">
            </div>

        </form>
    </div>
    
  </div>
</template>

<script>
export default {
  data: () => ({    
    paes: null,            //Dados no plural: São os que vem do servidor, serão preenchidos
    carnes: null,
    opcionaisdata: null,

    nome: null,           //Dados no singular: Serão enviados ao servidor, preenchidos no formulario
    pao: null,
    carne: null,
    opcionais: [],
    msg: null
  }),
    methods: {
        async getIngredientes() {

            //espera a requisição
            const req = await fetch("http://localhost:3000/ingredientes");      
            //espera se transformar em JSON  
            const data = await req.json();                                        

            console.log(data);

            //'data.paes' vem do Backend preenche o valor ao 'this.paes' de 'data()'
            this.paes = data.paes;  
            this.carnes = data.carnes;
            this.opcionaisdata = data.opcionais;
        },
        async createBurger (event) {

            event.preventDefault(); //impede a atualização da pagina qndo a pessoa enviar o formulario

            console.log("Criou o hamburger!");

            //Organiza os dados, em um objeto JSON, para ser enviados ao Backend.
            const data = {
                nome: this.nome,
                carne: this.carne,
                pao: this.pao,
                opcionais: Array.from(this.opcionais),
                status: "Solicitado"
            }

            console.log(data);

            //Transforma os dados em JSON para dados String para que o BackEnd consiga interpretar:
            const dataJson = JSON.stringify(data);

            //Agora sim é feia a requisição para enviar os dados do pedido ao Backend:
            const req = await fetch("http://localhost:3000/burgers", {
                method: "POST",
                headers: { "ContentType" : "application/json" },
                body: dataJson
            });

            //Podemos recuperar a resposta desta requisição:
            const res = await req.json();
            console.log("Resposta da requisição: " + res);

            //Limpa os dados do date() para que a página fique limpa após o envio do pedido
            this.nome = "";
            this.carne = "";
            this.pao = "";
            this.opcionais = "";

        }
    },
    mounted() {     
        //quando o componente for montado, fará a disparada do método getIngredientes
        this.getIngredientes();
    }  
}
</script>

<style scoped>
    
    #burger-form {
        width: 400px;
        margin: 0 auto;
    }
    .input-container {
        display: flex;
        flex-direction: column;
        margin-bottom: 20px;
        align-items: flex-start;
    }
    label {
        font-weight: bold;
        margin-bottom: 15px;
        color: #222;
        padding: 5px 20px;
        border-left: 4px solid #FCBA03;
    }
    input, select {
        padding: 5px 10px;
        width: 300px;
    }
    #opcionais-container {
        flex-direction: row;
        flex-wrap: wrap;
        align-items: flex-start;
    }
    #opcionais-title {
        width: 100%;
    }
    .checkbox-container {
        display: flex;
        align-items: flex-start;
        flex: 1;
        margin-bottom: 20px;
    }
    .checkbox-container span,
    .checkbox-container input {
        width: auto;
    }
    .checkbox-container span {
        margin-left: 6px;
        font-weight: bold;
    }
    .submit-btn {
        background-color: #222;
        color: #FCBA03;
        font-weight: bold;
        border: 2px solid #222;
        padding: 10px;
        font-size: 16px;
        margin: 0px auto;
        cursor: pointer;
        transition: 0.5s;
    }
    .submit-btn:hover {
        background-color: transparent;
        color: #222;
    }

</style>










































