<template>
  <header class="main-header">
    <div class="logo">
      <h2>Cooking Masterclass</h2>
    </div>
    <div class="wishlist-badge">
      Saved Sessions <span class="counter-number">{{ wishlistCount }}</span>
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderComponent',
  props: {
    wishlistCount: {
      type: Number,
      required: true
    }
  }
}
</script>

<style scoped>
.main-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background-color: #1e293b;
  color: white;
}
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}
.logo-icon {
  font-size: 1.8rem;
}
.wishlist-badge {
  background-color: #4f46e5;
  padding: 8px 16px;
  border-radius: 20px;
  font-weight: bold;
  font-size: 0.95rem;
}
.counter-number {
  background: white;
  color: #4f46e5;
  padding: 2px 8px;
  border-radius: 50%;
  margin-left: 5px;
}
</style>
