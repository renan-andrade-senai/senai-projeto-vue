<script setup lang="ts">
const nome = 'Renan'
const idade = 28
const filme1 = 'Interestelar'
const filme2 = 'Parasita'
const filme3 = 'Sinners'

function desabilitado() {
  return idade < 18;
}

function mostraAlert() {
  alert('Clicou no botão')
}

function mudouSelect(event: Event) {
  alert((event.target as HTMLSelectElement).value)
}
</script>

<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <button @click="mostraAlert" :disabled="desabilitado()" class="btn btn-primary">Teste habilitado</button>
        <select @change="mudouSelect($event)" class="form-select" name="teste" id="teste">
          <option value="1">Valor 1</option>
          <option value="2">Valor 2</option>
          <option value="3">Valor 3</option>
        </select>
        <h1>Sou {{ nome }}, {{ idade - 1}} anos</h1>
        <ol>
          <li>{{ filme1.toLowerCase() }}</li>
          <li>{{ filme2.toLowerCase() }}</li>
          <li>{{ filme3.toUpperCase() }}</li>
        </ol>
      </div>
    </div>
  </div>
</template>

<style>
h1 {
  color: red;
}

p {
  font-size: 30px;
}
</style>

