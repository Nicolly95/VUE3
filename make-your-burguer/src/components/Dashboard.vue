<template>
  <div class="burger-table">
   
    <div>
        <div class="burger-table-heading">
            <div class="order-id">#: </div>
            <div >Cliente: </div>
            <div >Pão: </div>
            <div >Carne: </div>
            <div >Opcionais: </div>
            <div >Açoes: </div>
        </div>
    </div>
    
    <div class="burger-table-rows">
        <div class="burger-table-row">
            <div class="order-number"> 1 </div>
            <div > Joao </div>
            <div > Pão de Trigo </div>
            <div > Alcatra </div>
            <div>
                <ul>
                    <li>Salame</li>
                    <li>Tomate</li>
                </ul>
            </div>

            <div>
                <select name="status" class="status">
                    <option value="">Selecione o status do hamburger</option>
                </select>
                <button class="delete-btn">Cancelar</button>
            </div>
        </div>
    </div>

  </div>
</template>

<script>
export default {
  data: () => ({
    
  })
}
</script>

<style scoped>
    #burger-table {
        max-width: 1200px;
        margin: 0px auto;
    }
    #burger-table-heading, 
    #burger-table-rows,
    #burger-table-rows {
        display: flex;
        flex-wrap: wrap;
    }
    #burger-table-heading {
        font-weight: bold;
        padding: 12px;
        border-bottom: 3px solid #333;
    }
    #burger-table-heading div,
    #burger-table-row div {
        width: 19%;
    }
    #burger-table-row {
        width: 100%;
        padding: 12px;
        border-bottom: 1px solid #CCC;
    }
    #burger-table-heading .order-id,
    #burger-table-row .order-number {
        width: 5%;
    }
    select {
        padding: 12px 6px;
        margin-right: 12px;
    }
    .delete-btn {
        background-color: #222;
        color: #FCBA03;
        font-weight: bold;
        border: 2px solid #222;
        padding: 10px;
        transition: 0.5s;
    }
    .delete-btn:hover {
        background-color: transparent;
        color: #222;
    }
    
</style>


























