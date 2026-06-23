<template>
  <div class="app-container">
    <HeaderComponent :wishlistCount="wishlist.length" />

    <main class="content-wrapper">
      <h2 class="section-title">Available Masterclasses</h2>
      
      <div class="catalogue-grid">
        <CourseCard 
          v-for="item in coursesData" 
          :key="item.id" 
          :course="item"
          @add-to-wishlist="addToWishlist"
        />
      </div>
    </main>
  </div>
</template>

<script>
import HeaderComponent from './components/HeaderComponent.vue';
import CourseCard from './components/CourseCard.vue';

import localCourses from './courses.json';

export default {
  name: 'App',
  components: {
    HeaderComponent,
    CourseCard
  },
  data() {
    return {
      coursesData: localCourses,
      wishlist: []
    }
  },
  methods: {
    addToWishlist(courseId) {
      if (!this.wishlist.includes(courseId)) {
        this.wishlist.push(courseId);
      }
    }
  }
}
</script>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f1f5f9;
}
.app-container {
  min-height: 100vh;
}
.content-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
}
.section-title {
  font-size: 1.75rem;
  color: #0f172a;
  margin-bottom: 24px;
}
.catalogue-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
}
</style>
