<script setup>
import { reactive } from 'vue';
import Cabecalho from './components/Cabecalho.vue';
import Formulario from './components/Formulario.vue';
import ListaDeTarefas from './components/ListaDeTarefas.vue';


const estado = reactive({
  filtro: 'todas',

  tarefaTemp: '',

  tarefa: [
    {
      titulo: 'Estudar ES5',
      finalizada: false,
    },
    {
      titulo: 'Estudar SASS',
      finalizada: false,
    },
    {
      titulo: 'Ir para academia',
      finalizada: true,
    }
  ]
})

const getTarefasPendentes = () => {
  return estado.tarefa.filter(tarefa => !tarefa.finalizada)

}

const getTarefasFinzalidas = () => {
  return estado.tarefa.filter(tarefa => tarefa.finalizada)

}

const getTarefasFiltradas = () => {
  const {filtro} = estado;

  switch (filtro) {
    case 'pendentes':
      return getTarefasPendentes();
    case 'finalizadas':
      return getTarefasFinzalidas();
    
      default:
        return estado.tarefa;
  }
}

const cadastraTarefa = () => {
  const tarefaNova = {
    titulo: estado.tarefaTemp,
    finalizada: false, 
  }
  estado.tarefa.push(tarefaNova);
  estado.tarefaTemp = '';

}
</script>

<template>
  <div class="container">
    <Cabecalho :tarefas-pendentes="getTarefasPendentes().length"/>
    <Formulario :trocar-filtro="evento => estado.filtro = evento.target.value" v-model="estado.tarefaTemp" :cadastra-tarefa="cadastraTarefa" />
    <!-- <ListaDeTarefas :tarefas="getTarefasFiltradas()"/> -->
    
  </div>
</template>

<style scoped>
.done {
  text-decoration: line-through;
}
</style>
