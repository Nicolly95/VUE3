//PARA RODAR APLICAÇOES VUE:

Baixar: 
NODE                                                           (essencial para rodar aplicações no front-end)
VSCode 
Docker 
Extensão no Vscode Vue Oficial: Vue.volar
Usaremos Vite para motor de desenvolvimento (instalação logo abaixo)

Guia de Inicialização: Vue 3 + Vite (com Vue sozinho deu problemas com a ultima versao do Node)
    terminal:
        npm create vite@latest <nome-do-seu-projeto> -- --template vue          (cria a estrutura do projeto)
        cd <nome-do-seu-projeto>                                           (entra na pasta do projeto criada)
        npm install                                                              (instala bibliotecas do Vue)
        npm run dev                             (roda a aplicação, gera um localhost para abrir no navegador)

    modo desenvolvimento: 
        para testar a aplicação enquanto cria, usamos o comando de CRIAÇÃO 'npm run dev' que gera um localhost

    para fazer o Build (apenas quando o projeto estiver pronto):
        para levar o Vue para dentro do Thymeleaf, usamos o comando de FINALIZAÇÃO 'npm run build' que gera uma pasta chamada 'dist/' com arquivos .js e .css

O que é o Thymeleaf?
    É um Template Engine do lado do Servidor (Backend), criado para Java (Spring Boot).
    É uma biblioteca (dependência) do Java, não precisa ser instalada, mas chamada no pom.xml (local onde colocamos as dependencias utilizadas no projeto).
    Roda no servidor (onde está o seu código Java).
    Para que serve? Insere dados do banco de dados direto no HTML (manipulado pelo vue neste caso).

A estrutura final do seu estudo será assim:
    Pasta Frontend (Vue): Onde você está agora. Aqui você cria a beleza e a interatividade.
    Pasta Backend (Java/Spring): É aqui que o Thymeleaf vai morar. Ele vai servir para "entregar" os arquivos que você gerou na pasta dist/ quando deu build no front, para o navegador do usuário.

O arquivo index.html:
    Se você olhar na sua árvore de arquivos à esquerda (na pasta do seu projeto), verá que o arquivo index.
    O html está na raiz. No Vite, ele é o ponto de entrada. O index.html chamará o Vue para a página. E quando você for para o Java, o conteúdo desse index.html é o que você vai transformar em um template do Thymeleaf ao dar o comando 'npm run build'.

Arquivo single-file-component ("App.vue"):
    Na arvore à esquerda dentro do raiz do projeto tem a pasta src/ e dentro dela haverá um arquivo chamado App.vue .
    Se você olhar ele terá as principais tags: 
        <script >
            Aqui ficará seu codigo JS
        </script>
        <template>
            Aqui ficará o seu HTML
        </template>
        <style>
            Aqui ficará o seu CSS
        </style>

Um Backend falso (simula uma API):
    terminal:
        npm install json-server

    no package.json:
        em <script> acrescentar:
            "backend": "json-server --watch db/db.json".

    na raíz do projeto criar a pasta: db
    dentro da pasta db, criar o arquivo: db.json
    colocar os dados mockados aqui dentro deste arquivo db.json

    terminal:
        npm create vue@latest
        (verificar se ele irá criar as pastas router e views dentro de src, se não, seguir passo seguinte para criação das mesmas)

    terminal:
        npm install vue-router@4    (irá configurar rotas, URL )
    dentro de src, crie a pasta: router
    dentro de router, crie o arquivo: index.js    
    dentro de src, crie a pasta: views  (para colocar seus componentes que servirão de "páginas")
        Obs: certifique-se que o seu arquivo index.js esteja semelhante a este (ele deve conter todas as rotas criadas):
            import { createRouter, createWebHistory } from 'vue-router'
            // Importação do componente da página inicial
            import Home from '../views/Home.vue'

            const routes = [
            {
                path: '/',
                name: 'Home',
                component: Home
            },
            {
                path: '/about',
                name: 'About',
                // Carregamento dinâmico (Lazy Loading) para a página About
                component: () => import('../views/About.vue')
            }
            ]

            const router = createRouter({
            history: createWebHistory(import.meta.env.BASE_URL),
            routes
            })

            export default router       // Isso é o que o main.js está procurando!


    terminal:
        npm run backend     (roda o backend -> irá criar as rotas / endpoints)
        cada rota é referente a um objeto json dentro do db.json

        npm run dev (roda o front-end) , pode dar split no terminal para rodar ambos simultaneamente


Estrutura inicial do App.vue  (deve ficar algo com essa estrutura):
    <template>
        <div id="nav">  //podemos criar um componente Navbar.vue contendo essa div!
            <router-link to="/">Home</router-link>
            <router-link to="/about">About</router-link>
        </div>
        <router-view/>   <!-- isso é o que vai mudar na pagina -->    
    </template>

    <script setup>
    </script>

    <style>
        Aqui fica o CSS Global
    </style>

Ajuste no arq main.js:
    Dentro de src, abra o arquivo main.js, nele, acrescente:
        abaixo dos outros imports:
            import router from './router'  
        substituir pelo existente caso esteja sem o "use(router)":
            createApp(App).use(router).mount('#app')    

Conforme a sua aplicação cresce, o processo de criar uma rota nova para adicionar uma nova página ao site, segue sempre um ciclo de 3 passos. Você precisa apenas "alimentar" o seu mapa de rotas, (o Vue não atualiza sozinho o index.js com as rotas). Por exemplo, se voce for criar uma página que acompanha pedidos:
    1. Crie o arquivo da Página (View):
        Vá na pasta src/views e crie o arquivo Pedidos.vue
    2. Registre no seu "Mapa" (index.js):
        Abra o seu index.js e adicione um novo objeto dentro da lista routes:
            { 
                path: '/pedidos', 
                name: 'Pedidos', 
                component: () => import('../views/Pedidos.vue') 
            }
    3. Crie o link na sua Navbar:
        Agora que o Vue sabe que a URL /pedidos existe, você precisa dar ao usuário uma forma de chegar lá. No seu componente Navbar.vue, adicione o link:
            <router-link to="/pedidos">Meus Pedidos</router-link>

    

📈 E se a aplicação ficar GIGANTE?
    Nesses casos, os desenvolvedores fazem o seguinte:

    1.Lazy Loading (Obrigatório): Use sempre o formato component: () => import(...) para todas as rotas, exceto a Home. Isso evita que o navegador carregue o site inteiro de uma vez.

    2.Modularização: Você pode criar arquivos separados (ex: vendasRoutes.js, usuarioRoutes.js) e depois apenas importar e "somar" todos eles no seu index.js principal.

    3.Rotas Dinâmicas: Se você tiver uma página para detalhes de um hambúrguer específico, você usa parâmetros: path: '/burguer/:id'.










        






























