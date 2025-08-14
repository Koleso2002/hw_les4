<script setup>
import {onMounted, ref} from "vue"
import card from './components/Card.vue'

const products = ref([])

onMounted(() => {
    fetch('/src/assets/products.json')
    .then(res=>res.json())
    .then(data=>{products.value=data});
  })
</script>

<template>
  <card v-for="product in products" :product="product"></card>
</template>

<style scoped>

</style>
