<script setup>
useHead({ title: 'Список продуктів' })

const { data } = await useFetch('/api/products')
</script>

<template>
  <div>
    <h1>Список продуктів</h1>

    <div v-for="p in data?.products" :key="p.id">
      <img :src="p.thumbnail" width="100" />
      <p>{{ p.title }}</p>
      <p :style="{color: p.rating < 4.5 ? 'red' : 'green'}">
        {{ p.rating }}
      </p>
    </div>
  </div>
</template>