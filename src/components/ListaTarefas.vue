<script>
export default {
  data() {
    return {
      lista: [],
      tarefa: "",
      placeholder: "Insira aqui a sua tarefa...",
      mensagem: "Sem tarefas por enquanto..."
    }
  },
  methods: {
    adicionarTarefa: function() {
        if (this.tarefa) {
            this.lista.push(this.tarefa);
            this.limparTarefa();
        }
    },
    removerTarefa: function() {
        if (this.lista.length != 0) {
            this.lista.pop();
        }
    },
    confirmarLimpeza: function() {
        return window.confirm("Você confirma a limpeza da lista?");
    },
    limparLista: function() {
        if (this.confirmarLimpeza()) {
            this.lista = [];
        }
    },
    limparTarefa: function() {
        this.tarefa = ""
    }
  },
  watch: {
    lista: {
        handler(newList) {
            if (newList.length < 5)
                this.mensagem = "Ufa, você tem poucas tarefas pra hoje!";
            else if (newList.length < 10)
                this.mensagem = "Eita, quantas tarefas! Mas você consegue lidar com todas!";
            else
                this.mensagem = "MEU DEUS, QUANTAS TAREFAS!!!! ";
        },
        deep: true
    }
  }
}
</script>

<template>
    <section class="flex flex-col justify-center p-10">
        <div class="flex flex-col w-fit">
            <h1 class="font-bold text-5xl text-sky-500">Lista de Tarefas</h1>
            <p class="text-center">Bem vindo à sua lista de tarefas!</p>
        </div>
    
        <ul class="flex flex-col space-y-2 px-15 py-5">
            <li v-for="item in lista" class="flex space-x-5">
                <input type="checkbox" name="task" class="w-[20px]">
                <span>{{ item }}</span>
            </li>
        </ul>
    
        <div class="flex w-fit flex-col gap-5">
            <div class="flex flex-col">
                <label for="tarefa" class="text-sky-700">Tarefa</label>
                <input v-model="tarefa" v-bind:placeholder="placeholder" name="tarefa" type="text" class="border-1 border-sky-600 p-2 text-base rounded-md text-sky-600">
            </div>
            <span class="text-center">{{ mensagem }}</span>
            <div class="flex text-center space-x-5 text-sm">
                <button v-on:click="adicionarTarefa()" class="p-2 rounded-md bg-sky-500 text-white hover:bg-sky-700 hover:cursor-pointer">Adicionar Tarefa</button>
                <button v-on:click="removerTarefa()" class="p-2 rounded-md bg-red-500 text-white hover:bg-red-700 hover:cursor-pointer">Remover Tarefa</button>
                <button v-on:click="limparLista()" class="p-2 rounded-md bg-gray-500 text-white hover:bg-gray-700 hover:cursor-pointer">Limpar Lista</button>
            </div>
        </div>
    </section>
</template>