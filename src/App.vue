<script setup lang="ts">
import { ref } from 'vue';

const temp = ref(0)
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <div class="mb-3">
          <label class="form-label">Temperatura</label>
          <input v-model="temp" type="number" class="form-control">
        </div>
        <h1 v-if="temp < 10">🥶Muito frio, se agasalhe 🧥</h1>
        <h1 v-else-if="temp >=10 && temp <= 25">😀Temperatura agradável</h1>
        <h1 v-else-if="temp > 25 && temp <= 35">🥵Calor, beba água 🚰</h1>
        <h1 v-else>🔥Calor extremo🔥</h1>
      </div>
    </div>
  </div>
</template>

<style>

</style>

