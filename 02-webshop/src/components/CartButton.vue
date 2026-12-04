<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  stock: {
    type: Number,
    default: 0
  }
});

const darab = ref(0);

function handleDecreaseCount() {
  darab.value = Math.max(0, darab.value - 1);
}

function handleIncreaseCount() {
  darab.value = Math.min(props.stock, darab.value + 1);
}

watch(darab, (value) => {
  darab.value = Math.max(0, Math.min(props.stock, Number(value) || 0));
});

function handleAddToCart() {
  console.log(`Added ${darab.value} items to the cart.`);
}

</script>


<template>
  <div>
    <button  @click="handleDecreaseCount"> - </button>

    <input type="text" v-model="darab">
    <button  @click="handleIncreaseCount"> + </button>
    <button  @click="handleAddToCart"> Add to cart </button>

  </div>
</template>

<style scoped>
button {
    padding: 0.2rem 0.65rem;
    font-size: 0.85rem;
    background: #000;
    color: #fff;
    border: 1px solid #000;
    border-radius: 4px;
    cursor: pointer;
}

input {
    width: 2.25rem;
    box-sizing: border-box;
    text-align: center;
}
</style>