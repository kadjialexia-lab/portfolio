<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <h2 class="section-title">Projects</h2>
      <div class="projects-grid">
        <div v-for="project in projects" :key="project.title" class="project-card">
          <div class="project-image">
            <div class="placeholder-image">{{ project.image }}</div>
          </div>
          <div class="project-content">
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            <div class="project-links">
              <a :href="project.demo" target="_blank" class="project-link">Demo</a>
              <a :href="project.code" target="_blank" class="project-link">Code</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const projects = ref([
  {
    title: 'Agri-Connect',
    description: 'A web application connecting farmers and buyers for seamless agricultural trade.',
    image: '🌾',
    demo: '#',
    code: '#'
  },
  {
    title: 'Online Voting System',
    description: 'A secure and user-friendly platform for conducting online elections.',
    image: '🗳️',
    demo: '#',
    code: '#'
  },
  {
    title: 'Restaurant Website',
    description: 'A simple and elegant website for a restaurant, showcasing menu and services.',
    image: '🍽️',
    demo: '#',
    code: '#'
  }
])
</script>

<style scoped>
.projects-section {
  padding: 5rem 0;
  background: #f8f9fa;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.project-card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
}

.project-image {
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #e0e0e0;
  font-size: 4rem;
}

.project-content {
  padding: 1.5rem;
}

.project-content h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: #333;
}

.project-content p {
  color: #666;
  margin-bottom: 1rem;
  font-size: 0.9rem;
}

.project-links {
  display: flex;
  gap: 1rem;
}

.project-link {
  padding: 0.5rem 1rem;
  background: #ff69b4;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  transition: background 0.3s ease;
}

.project-link:hover {
  background: #8a2be2;
}
</style>