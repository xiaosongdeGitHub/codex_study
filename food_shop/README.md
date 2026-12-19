# 拾味餐厅点餐

使用 Vue 3、Composition API 和 Vite 构建的餐厅点餐页面。

## 启动

安装 Node.js 20.19+ 或 22.12+，然后运行

```bash
npm install
npm run dev
```

生产构建和本地预览

```bash
npm run build
npm run preview
```

## 目录

- src/App.vue 管理菜单筛选、订单状态和对话框
- src/components/DishCard.vue 展示菜品
- src/components/OrderCart.vue 展示订单并触发数量修改和提交事件
- src/menu.js 存放菜单数据
- style.css 存放页面样式

订单保存在页面内存中。提交会显示确认对话框并清空订单，目前未连接后端。菜品图片使用 Unsplash 在线资源。
