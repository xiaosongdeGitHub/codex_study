<script setup>
defineProps({ dish: { type: Object, required: true } })
defineEmits(['add'])
</script>
<template>
  <article class="dish">
    <div class="photo" role="img" :aria-label="dish.name" :style="{ backgroundImage: 'url(https://images.unsplash.com/' + dish.image + '?auto=format&fit=crop&w=650&q=80)' }">
      <span v-if="dish.tag" class="tag">{{ dish.tag }}</span>
    </div>
    <div class="dish-info">
      <h3>{{ dish.name }}</h3><p>{{ dish.desc }}</p>
      <div class="price-row"><span class="price">¥{{ dish.price }}</span><button class="add" :aria-label="'添加' + dish.name" @click="$emit('add', dish.id)">+</button></div>
    </div>
  </article>
</template>
