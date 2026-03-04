<template>
  <div class="card h-100 shadow-sm border-0 bg-white">
    <div class="position-relative overflow-hidden" style="height: 200px">
      <img
        :src="product.thumbnail"
        class="card-img-top w-100 h-100 object-fit-contain p-3"
        :alt="product.title"
      />
      <span class="position-absolute top-0 end-0 badge bg-primary m-2">{{
        product.brand || "Genérico"
      }}</span>
    </div>

    <div class="card-body d-flex flex-column">
      <h5 class="card-title text-truncate fw-bold">{{ product.title }}</h5>

      <p
        class="card-text text-muted small flex-grow-1"
        style="
          display: -webkit-box;
          -webkit-line-clamp: 3;
          line-clamp: 3;
          -webkit-box-orient: vertical;
          overflow: hidden;
        "
      >
        {{ product.description }}
      </p>
      <div class="d-flex justify-content-between align-items-center mt-3 mb-2">
        <span class="fs-4 fw-bold text-success">${{ product.price }}</span>
        <span class="text-muted small">SKU: {{ product.sku }}</span>
      </div>

      <button class="btn btn-outline-primary w-100 fw-bold mt-auto">
        <i class="bi bi-cart-plus me-2"></i>Añadir/Ver más
      </button>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from "vue";

defineProps({
  product: {
    type: Object,
    required: true,
  },
});
</script>

<style lang="css" scoped>
.card {
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
  border-radius: 12px;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1) !important;
}

.object-fit-contain {
  object-fit: contain;
}
</style>
