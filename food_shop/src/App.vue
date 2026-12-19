<script setup>
import { computed, reactive, ref } from 'vue'
import { menu, categories } from './menu.js'
import DishCard from './components/DishCard.vue'
import OrderCart from './components/OrderCart.vue'

const selected = ref('全部')
const search = ref('')
const order = reactive(new Map())
const about = ref(null)
const receipt = ref(null)
const matches = computed(() => {
  const query = search.value.trim().toLowerCase()
  return menu.filter(d => (selected.value === '全部' || d.category === selected.value) && (d.name + d.desc).toLowerCase().includes(query))
})
const items = computed(() => Array.from(order, ([id, qty]) => ({ ...menu.find(d => d.id === id), qty })))
const count = computed(() => items.value.reduce((sum, item) => sum + item.qty, 0))
const total = computed(() => items.value.reduce((sum, item) => sum + item.price * item.qty, 0))
function change(id, delta) {
  const qty = (order.get(id) || 0) + delta
  if (qty > 0) order.set(id, qty)
  else order.delete(id)
}
function checkout() {
  if (!count.value) return
  receipt.value.showModal()
  order.clear()
}
function closeAboutOutside(event) {
  if (event.target !== about.value) return
  const r = about.value.getBoundingClientRect()
  if (event.clientX < r.left || event.clientX > r.right || event.clientY < r.top || event.clientY > r.bottom) about.value.close()
}
</script>
<template>
  <header class="top">
    <div class="brand"><span class="logo">✳</span><div>拾味 <small>SHI WEI KITCHEN</small></div></div>
    <div class="header-actions"><button class="about-button" aria-haspopup="dialog" @click="about.showModal()">餐馆介绍</button><span class="open"><i></i> 营业中</span></div>
  </header>
  <main>
    <section class="hero"><div class="hero-copy"><span class="eyebrow">FRESH FROM THE KITCHEN</span><h1>好好吃饭，<br>从这一餐开始。</h1><p>新鲜食材，现点现做。发现今天的美味。</p></div></section>
    <div class="layout">
      <section class="menu">
        <div class="section-head"><div><span class="eyebrow">OUR MENU</span><h2>今日菜单</h2></div><input v-model="search" type="search" placeholder="搜索菜品" aria-label="搜索菜品"></div>
        <nav aria-label="菜品分类"><button v-for="category in categories" :key="category" :class="{ active: selected === category }" :aria-pressed="selected === category" @click="selected = category">{{ category }}</button></nav>
        <div class="dishes">
          <DishCard v-for="dish in matches" :key="dish.id" :dish="dish" @add="change($event, 1)" />
          <p v-if="!matches.length" class="empty">没有找到相关菜品</p>
        </div>
      </section>
      <OrderCart :items="items" :count="count" :total="total" @change="change" @checkout="checkout" />
    </div>
  </main>
  <dialog ref="about" id="about" aria-labelledby="about-title" @click="closeAboutOutside">
    <div class="about-content"><button class="about-close" aria-label="关闭餐馆介绍" @click="about.close()">×</button><span class="eyebrow">ABOUT SHI WEI</span><h2 id="about-title">关于拾味</h2><p>拾味是一家以家常菜为主的餐馆。我们选用新鲜食材，做熟悉的家常热菜和可口的主食，讲究锅气与滋味。无论是日常便饭还是亲友小聚，都欢迎来这里吃上一顿热乎饭。</p><div class="about-details"><div><strong>家常特色</strong><span>家常热菜 · 现点现做 · 时令食材</span></div><div><strong>用餐方式</strong><span>堂食点餐</span></div></div></div>
  </dialog>
  <dialog ref="receipt" aria-labelledby="receipt-title"><h2 id="receipt-title">订单已提交</h2><p>厨房已收到您的订单，请耐心等待。</p><button id="close" @click="receipt.close()">完成</button></dialog>
</template>
