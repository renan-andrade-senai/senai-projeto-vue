<script setup lang="ts">
import { ref } from 'vue';

const nome = ref('')
const salario = ref(0)
const reajuste = ref(0)

function validaMaximo() {
  if (reajuste.value > 100) {
    reajuste.value = 100
  } else if (reajuste.value < 0) {
    reajuste.value = 0
  }
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
       <div class="mb-3">
        <label>Nome</label>
        <input v-model="nome" type="text" class="form-control">
       </div>
       <div class="mb-3">
        <label>Salário</label>
        <input v-model="salario" type="number" class="form-control">
       </div>
       <div class="mb-3">
        <label>Reajuste</label>
        <input v-model="reajuste" type="number" class="form-control">
        <h2 v-show="reajuste > 100 || reajuste < 0" style="color: red;">
          O reajuste passou do limite
        </h2>
       </div>
       <h1>{{ nome }}</h1>
       <h1>Reajustado {{ salario * (1 + reajuste/100) }}</h1>
      </div>
    </div>
  </div>
</template>

<style>

</style>

