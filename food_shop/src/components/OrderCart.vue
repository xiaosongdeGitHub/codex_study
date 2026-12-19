<script setup>
defineProps({ items: Array, count: Number, total: Number })
defineEmits(['change', 'checkout'])
const money = n => '¥' + n.toFixed(2)
</script>
<template>
  <aside class="cart">
    <div class="cart-title"><div><span class="eyebrow">YOUR ORDER</span><h2>我的订单</h2></div><span class="badge">{{ count }}</span></div>
    <div v-if="!items.length" class="empty"><span>♧</span>还没有添加菜品</div>
    <div v-for="item in items" :key="item.id" class="cart-item">
      <div><strong>{{ item.name }}</strong><small>{{ money(item.price * item.qty) }}</small></div>
      <div class="qty"><button :aria-label="'减少' + item.name" @click="$emit('change', item.id, -1)">−</button>{{ item.qty }}<button :aria-label="'增加' + item.name" @click="$emit('change', item.id, 1)">+</button></div>
    </div>
    <div class="summary"><div><span>商品合计</span><strong>{{ money(total) }}</strong></div><button id="checkout" :disabled="!count" @click="$emit('checkout')">提交订单 →</button><p>下单后由厨房为您准备</p></div>
  </aside>
</template>
