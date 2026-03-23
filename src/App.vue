<script setup lang="ts">
import { ref } from 'vue';

const valor = ref("")
const visivel = true
const invisivel = false

const visivelLegal = ref(true)
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <div class="mb-3 form-check">
          <input v-model="visivelLegal" type="checkbox" class="form-check-input">
          <label class="form-check-label">Visivel com v-show</label>
        </div>
        <h1 v-show="visivelLegal">Visivel só quando check é marcado</h1>

        <input type="text" class="form-control" v-model="valor">
        <h1 v-if="visivel">{{ valor }}</h1>
        <h1 v-else-if="visivel">{{ valor.split("").reverse().join("") }}</h1>
        <h1 v-else>Mostra somente se tudo for false antes</h1>
      </div>
    </div>
  </div>
</template>

<style>

</style>

