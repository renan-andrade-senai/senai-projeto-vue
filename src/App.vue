<script setup lang="ts">
import { ref } from 'vue';
import type Produto from './models/Produto';

const produtos = ref([
  {
    id: 1,
    nome: "Notebook Dell Inspiron",
    preco: 3499.90,
    descricao: "Notebook com 8GB de RAM, SSD 256GB e tela de 15.6 polegadas",
    peso: 1.8
  },
  {
    id: 2,
    nome: "Smartphone Samsung Galaxy S23",
    preco: 4299.00,
    descricao: "Celular com 128GB de armazenamento, câmera de alta resolução",
    peso: 0.168
  },
  {
    id: 3,
    nome: "Fone de Ouvido Bluetooth JBL",
    preco: 299.90,
    descricao: "Fone sem fio com cancelamento de ruído e bateria de longa duração",
    peso: 0.25
  }
] as Produto[])
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
       <table class="table">
        <thead>
          <tr>
            <th>Nome</th>
            <th>Preço</th>
            <th>Descrição</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="prod in produtos" :key="prod.id">
            <td>{{ prod.nome }}</td>
            <td>{{ prod.preco }}</td>
            <td>{{ prod.descricao }}</td>
          </tr>
        </tbody>
       </table>
      </div>
    </div>
  </div>
</template>

<style>

</style>

