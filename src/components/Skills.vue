<template>
  <section id="skills" class="skills-section">
    <div class="container">
      <h2 class="section-title">Skills</h2>
      <div class="skills-grid">
        <div v-for="skill in skills" :key="skill.name" class="skill-item">
          <h3>{{ skill.name }}</h3>
          <p>{{ skill.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const skills = ref([
  { name: 'HTML', description: 'Building semantic web structures' },
  { name: 'CSS', description: 'Styling and responsive design' },
  { name: 'JavaScript', description: 'Interactive web applications' },
  { name: 'PHP', description: 'Server-side scripting' },
  { name: 'SQL', description: 'Database management' },
  { name: 'Cassandra DB', description: 'NoSQL database solutions' },
  { name: 'Python', description: 'Versatile programming' }
])
</script>

<style scoped>
.skills-section {
  padding: 5rem 0;
  background: white;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.skill-item {
  text-align: center;
  padding: 2rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.skill-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.skill-item h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: #8a2be2;
}

.skill-item p {
  color: #666;
  font-size: 0.9rem;
}
</style>