<script setup lang="ts">
import { ref } from 'vue';

const carros = ref(['Audi', 'Corsa', 'Porsche', 'Chevette', 'Uno', 'Argo', 'Gol bolinha'])
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <ul>
          <li v-for="carro in carros" :key="carro">
            {{ carro }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style>

</style>

