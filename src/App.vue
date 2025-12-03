<script setup>
import { computed, ref } from 'vue';

const num1 = ref(0);
const num2 = ref(0);
const operation = ref('+');

const result = computed(() => {
  const n1 = parseFloat(num1.value);
  const n2 = parseFloat(num2.value);

  switch (operation.value) {
    case '+':
      return n1 + n2;
    case '-':
      return n1 - n2;
    case '*':
      return n1 * n2;
    case '/':
    return n2 !== 0 ? n1 / n2 : 'Divisão por zero';
    default:
      return 0;
  }
})
</script>

<template>
  <div class="container" style="max-width: 800px;">
    <header class="p-5 mt-4 bg-success-subtle rounded-top">
      <h1 class="text-center">Calculadora Aritmética</h1>
    </header>
    <form class="p-5 bg-body-secondary rounded-bottom">
      <div class="row g-6 align-items-center">
        <div class="col mb-3">
          <label for="numero1" class="form-label">Número 1</label>
          <input type="number" id="NumberOne" v-model.number="num1" class="form-control" placeholder="Insira um número">
        </div>
        <div class="col mb-3">
          <label for="operation" class="form-label">Operação</label>
          <select id="optionOperation" v-model="operation" class="form-select">
            <option value="+">+ (somar)</option>
            <option value="-">- (subtrair)</option>
            <option value="*">x (multiplicar)</option>
            <option value="/">÷ (dividir)</option>
            </select>
        </div>
        <div class="col mb-3">
          <label for="numberTwo" class="form-label">Número 2</label>
          <input type="number" id="digitarNumberTwo" v-model.number="num2" class="form-control" placeholder="Insira um número">
        </div>
        <div class="row justify-content-center text-center mt-4">
          <div class="col-6">
          <label for="result" class="form-label">Resultado:</label>
          <h2 class="border border-success p-2 mb-2 border-opacity-50 rounded-3"><strong>{{ result }}</strong></h2>
          </div>
        </div>
      </div>
    </form>
  </div>
</template>
