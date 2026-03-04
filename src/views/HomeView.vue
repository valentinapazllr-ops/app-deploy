<template>
  <div class="container my-5">
    <h1 class="text-center mb-5">Nuestros Productos</h1>

    <div v-if="loading" class="text-center">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Cargando...</span>
      </div>
      <p class="mt-2">Cargando productos...</p>
    </div>

    <div v-else class="row g-4">
      <div
        class="col-12 col-md-6 col-lg-4"
        v-for="product in products"
        :key="product.id"
      >
        <CardProduct :product="product" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import useFetch from "@/composables/useFetch";
import CardProduct from "@/components/CardProduct.vue";

const products = ref([]);
const loading = ref(true);

onMounted(async () => {
  let url = "https://dummyjson.com/products";
  let { data, error } = await useFetch(url);

  loading.value = false;

  if (error.value) {
    return alert("Error al intentar conectarse a la api...");
  }

  // DESDE AQUÍ MANIPULAMOS LOS DATOS
  if (data.value && data.value.products) {
    let listProducts = data.value.products;

    products.value = listProducts.map((p) => {
      let { id, title, description, brand, price, sku, thumbnail, images } = p;
      return { id, title, description, brand, price, sku, thumbnail, images };
    });
  }
});
</script>

<style lang="css" scoped>
/* Agrega aquí cualquier estilo extra si lo necesitas */
</style>
