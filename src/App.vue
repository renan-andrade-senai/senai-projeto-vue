<script setup lang="ts">
import { ref } from 'vue';
import type Produto from './models/Produto';

const produto = ref({} as Produto)
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
       <form>
        <div class="mb-3">
          <label class="form-label">Nome</label>
          <input v-model="produto.nome" class="form-control" type="text">
        </div>
        <div class="mb-3">
          <label class="form-label">Descrição</label>
          <input v-model="produto.descricao" class="form-control" type="text">
        </div>
        <div class="mb-3">
          <label class="form-label">Preço</label>
          <input v-model="produto.preco" class="form-control" type="number">
        </div>
       </form>
      </div>
    </div>
  </div>
</template>

<style>

</style>

