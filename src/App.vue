<script setup lang="ts">
import { ref } from 'vue';

const texto = ref("")

</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <div class="mb-3">
          <input type="text" class="form-control" v-model="texto">
          <h1>{{ texto }}</h1>
          <h1>{{ texto.split("").reverse().join("") }}</h1>
        </div>
      </div>
    </div>
  </div>
</template>



