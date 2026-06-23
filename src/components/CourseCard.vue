<template>
  <div class="course-card" :class="{ 'is-sold-out': !course.isAvailable }">
    <div class="card-body">
      <span class="skill-level" :class="course.level.toLowerCase()">
        {{ course.level }}
      </span>
      
      <h3 class="course-title">{{ course.title }}</h3>
      <p class="chef-name">👨‍🍳 {{ course.chef }}</p>
      <p class="course-price">R {{ course.price }}</p>

      
      <button 
        v-if="course.isAvailable" 
        @click="notifyParent" 
        class="save-btn"
      >
        Save to Wishlist
      </button>
      <div v-else class="sold-out-badge">
        Sold Out
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CourseCard',
  props: {
    course: {
      type: Object,
      required: true
    }
  },
  methods: {
    notifyParent() {
      this.$emit('add-to-wishlist', this.course.id);
    }
  }
}
</script>

<style scoped>
.course-card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
}
.is-sold-out {
  opacity: 0.6;
  background-color: #f8fafc;
  border-color: #cbd5e1;
}
.card-body {
  padding: 24px;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}
.skill-level {
  align-self: flex-start;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: uppercase;
  margin-bottom: 12px;
}
.beginner { background: #dcfce7; color: #15803d; }
.intermediate { background: #fef9c3; color: #a16207; }
.advanced { background: #fee2e2; color: #b91c1c; }

.course-title {
  font-size: 1.25rem;
  color: #1e293b;
  margin: 0 0 8px 0;
}
.chef-name {
  color: #64748b;
  font-size: 0.9rem;
  margin: 0 0 16px 0;
}
.course-price {
  font-size: 1.5rem;
  font-weight: bold;
  color: #0f172a;
  margin-top: auto;
  margin-bottom: 20px;
}
.save-btn {
  background-color: #4f46e5;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  width: 100%;
}
.save-btn:hover {
  background-color: #4338ca;
}
.sold-out-badge {
  background-color: #cbd5e1;
  color: #64748b;
  text-align: center;
  padding: 12px;
  border-radius: 6px;
  font-weight: bold;
}
</style>
