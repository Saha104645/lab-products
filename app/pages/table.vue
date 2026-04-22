<script setup lang="ts">
useHead({
  title: 'Таблиця'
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

const search = ref('')
const page = ref(1)
const pageSize = 10

const sortColumn = ref<keyof Product>('title')
const sortDirection = ref<'asc' | 'desc'>('asc')

const filteredProducts = computed(() => {
  const products = data.value?.products ?? []
  const query = search.value.trim().toLowerCase()

  if (!query) {
    return products
  }

  return products.filter(product =>
      product.title.toLowerCase().includes(query) ||
      product.description.toLowerCase().includes(query) ||
      product.brand.toLowerCase().includes(query) ||
      product.category.toLowerCase().includes(query)
  )
})

const sortedProducts = computed(() => {
  const products = [...filteredProducts.value]

  return products.sort((a, b) => {
    const aValue = a[sortColumn.value]
    const bValue = b[sortColumn.value]

    if (typeof aValue === 'number' && typeof bValue === 'number') {
      return sortDirection.value === 'asc' ? aValue - bValue : bValue - aValue
    }

    return sortDirection.value === 'asc'
        ? String(aValue).localeCompare(String(bValue))
        : String(bValue).localeCompare(String(aValue))
  })
})

const totalPages = computed(() => Math.ceil(sortedProducts.value.length / pageSize))

const paginatedProducts = computed(() => {
  const start = (page.value - 1) * pageSize
  const end = start + pageSize
  return sortedProducts.value.slice(start, end)
})

watch(search, () => {
  page.value = 1
})

function changeSort(column: keyof Product) {
  if (sortColumn.value === column) {
    sortDirection.value = sortDirection.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortColumn.value = column
    sortDirection.value = 'asc'
  }
  page.value = 1
}

function sortIcon(column: keyof Product) {
  if (sortColumn.value !== column) return ''
  return sortDirection.value === 'asc' ? ' ▲' : ' ▼'
}
</script>

<template>
  <div class="container">
    <h1 class="title">Таблиця</h1>

    <div class="top-bar">
      <input
          v-model="search"
          type="text"
          placeholder="Пошук..."
          class="search-input"
      >
    </div>

    <div v-if="pending">Завантаження...</div>
    <div v-else-if="error">Помилка завантаження даних</div>

    <div v-else class="table-wrapper">
      <table class="products-table">
        <thead>
        <tr>
          <th @click="changeSort('title')">Назва{{ sortIcon('title') }}</th>
          <th @click="changeSort('description')">Опис{{ sortIcon('description') }}</th>
          <th @click="changeSort('price')">Ціна{{ sortIcon('price') }}</th>
          <th @click="changeSort('rating')">Оцінка{{ sortIcon('rating') }}</th>
          <th @click="changeSort('brand')">Бренд{{ sortIcon('brand') }}</th>
          <th @click="changeSort('category')">Категорія{{ sortIcon('category') }}</th>
          <th>Фото</th>
        </tr>
        </thead>

        <tbody>
        <tr v-for="product in paginatedProducts" :key="product.id">
          <td>{{ product.title }}</td>
          <td>{{ product.description }}</td>
          <td>${{ product.price }}</td>
          <td :class="product.rating < 4.5 ? 'rating-low' : 'rating-high'">
            {{ product.rating }}
          </td>
          <td>{{ product.brand }}</td>
          <td>{{ product.category }}</td>
          <td>
            <img :src="product.thumbnail" :alt="product.title" class="product-image">
          </td>
        </tr>
        </tbody>
      </table>

      <div class="pagination">
        <button :disabled="page === 1" @click="page--">Назад</button>
        <span>Сторінка {{ page }} з {{ totalPages }}</span>
        <button :disabled="page === totalPages || totalPages === 0" @click="page++">Вперед</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 24px;
}

.title {
  text-align: center;
  font-size: 36px;
  margin-bottom: 24px;
}

.top-bar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 20px;
}

.search-input {
  width: 320px;
  padding: 10px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 16px;
}

.table-wrapper {
  overflow-x: auto;
}

.products-table {
  width: 100%;
  border-collapse: collapse;
  background: white;
}

.products-table th,
.products-table td {
  border: 1px solid #d1d5db;
  padding: 12px;
  text-align: left;
  vertical-align: middle;
}

.products-table th {
  background: #f3f4f6;
  cursor: pointer;
  user-select: none;
}

.products-table tbody tr:hover {
  background: #e5e7eb;
}

.product-image {
  width: 100px;
  height: 100px;
  object-fit: cover;
}

.rating-low {
  color: red;
  font-weight: bold;
}

.rating-high {
  color: green;
  font-weight: bold;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  margin-top: 20px;
}

.pagination button {
  padding: 8px 14px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
  cursor: pointer;
}

.pagination button:disabled {
  background: gray;
  cursor: not-allowed;
}
</style>