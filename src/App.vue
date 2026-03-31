<script setup lang="ts">
import { ref } from 'vue';

const produtoTxt = ref('')
const ordenacao = ref('C')
const produtos = ref(['Monitor', 'Mouse', 'Teclado'])

function adicionarProduto() {
  produtos.value.push(produtoTxt.value)
  produtoTxt.value = ''
  ordenaLista()
}

function ordenaLista() {
  if (ordenacao.value == 'C') {
    produtos.value.sort((a, b) => a.localeCompare(b))
  } else {
    produtos.value.sort((a, b) => b.localeCompare(a))
  }
}

function excluir(nome: string) {
  // exemplo splice
  const index = produtos.value.indexOf(nome)
  if (index > -1) {
    produtos.value.splice(index, 1)
  }
  // exemplo filter
  // produtos.value = produtos.value.filter(prod => prod !== nome)
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <div class="mb-3">
          <label class="form-label">Produto</label>
          <input type="text" class="form-control" v-model="produtoTxt">
        </div>
        <div>
          <button @click="adicionarProduto" class="btn btn-primary">Inserir</button>
        </div>
      </div>
    </div>
    <div class="row">
      <div class="col">
        <label class="form-label">Ordenação</label>
        <select @change="ordenaLista" class="form-select" v-model="ordenacao">
          <option value="C">Crescente</option>
          <option value="D">Decrescente</option>
        </select>
      </div>
    </div>
    <div class="row">
      <div class="col">
        <table class="table">
          <thead>
            <tr>
              <th colspan="3">Produto</th>
              <th>Ações</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in produtos" :key="item">
              <td colspan="3">{{ item }}</td>
              <td>
                <button @click="excluir(item)" class="btn btn-danger">Excluir</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<style>

</style>

