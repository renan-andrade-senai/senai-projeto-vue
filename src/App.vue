<script setup lang="ts">
import { ref } from 'vue';

const texto = ref('')
const valorSelect = ref('1')
const valorTextarea = ref('')
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
       <input type="text" class="form-control" v-model="texto">
       <h1>{{ texto }}</h1>
       <select v-model="valorSelect" class="form-select">
        <option value="1">Opção 1</option>
        <option value="2">Opção 2</option>
        <option value="3">Opção 3</option>
       </select>
       <h1>Opção selecionada é {{ valorSelect }}</h1>
       <textarea rows="5" class="form-control" v-model="valorTextarea"></textarea>
       <h1>Valor textarea: {{ valorTextarea }}</h1>
      </div>
    </div>
  </div>
</template>

<style>

</style>

