<script setup lang="ts">
useHead({
  title: 'Список продуктів'
})

type Product = {
  id: number
  title: string
  description: string
  price: number
  rating: number
  brand: string
  category: string
  thumbnail: string
}

const { data, pending, error } = await useFetch<{ products: Product[] }>('/api/products')
</script>

<template>
  <div class="container">
    <h1 class="page-title">Список продуктів</h1>

    <div v-if="pending" class="message">Завантаження...</div>
    <div v-else-if="error" class="message error">Помилка завантаження</div>

    <div v-else class="cards-grid">
      <div
          v-for="product in data?.products"
          :key="product.id"
          class="product-card"
      >
        <img
            :src="product.thumbnail"
            :alt="product.title"
            class="product-image"
        >

        <div class="product-content">
          <h2 class="product-title">{{ product.title }}</h2>

          <p class="product-description">
            {{ product.description }}
          </p>

          <p class="product-price">Ціна: ${{ product.price }}</p>

          <p
              class="product-rating"
              :class="product.rating < 4.5 ? 'rating-low' : 'rating-high'"
          >
            Оцінка: {{ product.rating }}
          </p>

          <p class="product-meta">Бренд: {{ product.brand }}</p>
          <p class="product-meta">Категорія: {{ product.category }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 24px;
}

.page-title {
  text-align: center;
  font-size: 36px;
  margin-bottom: 24px;
}

.message {
  text-align: center;
  font-size: 18px;
}

.error {
  color: red;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
}

.product-card {
  background: white;
  border: 1px solid #d1d5db;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
  transition: 0.2s ease;
}

.product-card:hover {
  transform: translateY(-4px);
}

.product-image {
  width: 100%;
  height: 220px;
  object-fit: cover;
  background: #f3f4f6;
}

.product-content {
  padding: 16px;
}

.product-title {
  font-size: 22px;
  margin-bottom: 10px;
}

.product-description {
  color: #374151;
  margin-bottom: 10px;
  min-height: 72px;
}

.product-price {
  font-weight: bold;
  margin-bottom: 8px;
}

.product-rating {
  font-weight: bold;
  margin-bottom: 8px;
}

.rating-low {
  color: red;
}

.rating-high {
  color: green;
}

.product-meta {
  margin-bottom: 6px;
}
</style>