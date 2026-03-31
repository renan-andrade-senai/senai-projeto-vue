<script setup lang="ts">
import { ref } from 'vue';
import type Produto from './models/Produto';

const produto = ref({} as Produto)
const lista = ref([] as Produto[])

function salvaProduto() {
  lista.value.push(produto.value)
  produto.value = {} as Produto
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="salvaProduto">
          <div class="mb-3">
            <label for="nome" class="form-label">Nome</label>
            <input v-model="produto.nome" type="text" class="form-control" id="nome">
          </div>
          <div class="mb-3">
            <label for="preco" class="form-label">Preço</label>
            <input v-model="produto.preco" type="number" class="form-control" id="preco">
          </div>
          <div class="mb-3">
            <label for="desc" class="form-label">Descrição</label>
            <input v-model="produto.descricao" type="text" class="form-control" id="desc">
          </div>
          <button type="submit" class="btn btn-primary">Enviar</button>
        </form>
        <ol>
          <li v-for="item in lista" :key="item.nome">
            {{ item.nome }} - R$ {{ item.preco }} - {{ item.descricao }}
          </li>
        </ol>
      </div>
    </div>
  </div>
</template>

<style>

</style>

