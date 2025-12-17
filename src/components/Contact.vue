<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <h2 class="section-title">Contact Me</h2>
      <div class="contact-content">
        <div class="contact-info">
          <p>Let's work together! Feel free to reach out.</p>
          <div class="contact-details">
            <p><strong>Email:</strong> kadjialexia@gmail.com</p>
            <p><strong>Location:</strong> Carrier Monti (KOULOU)</p>
          </div>
          <div class="social-links">
            <a href="https://www.linkedin.com/in/alexia-kadji-b166b8" target="_blank" class="social-link">LinkedIn</a>
            <a href="https://github.com/kadjialexia-lab" target="_blank" class="social-link">GitHub</a>
          </div>
        </div>
        <form class="contact-form" @submit.prevent="submitForm">
          <div class="form-group">
            <label for="name">Name</label>
            <input type="text" id="name" v-model="form.name" required>
          </div>
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" v-model="form.email" required>
          </div>
          <div class="form-group">
            <label for="message">Message</label>
            <textarea id="message" v-model="form.message" required></textarea>
          </div>
          <button type="submit" class="submit-button">Send Message</button>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: ''
})

const submitForm = () => {
  // Handle form submission (e.g., send to backend or email service)
  alert('Form submitted! (This is a placeholder)')
  form.value = { name: '', email: '', message: '' }
}
</script>

<style scoped>
.contact-section {
  padding: 5rem 0;
  background: white;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

.contact-info p {
  font-size: 1.1rem;
  margin-bottom: 1rem;
  color: #555;
}

.contact-details p {
  margin-bottom: 0.5rem;
  color: #333;
}

.social-links {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.social-link {
  padding: 0.5rem 1rem;
  background: #ff69b4;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  transition: background 0.3s ease;
}

.social-link:hover {
  background: #8a2be2;
}

.contact-form {
  display: flex;
  flex-direction: column;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #333;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.submit-button {
  padding: 0.75rem 1.5rem;
  background: #ff69b4;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.3s ease;
}

.submit-button:hover {
  background: #8a2be2;
}

@media (max-width: 768px) {
  .contact-content {
    grid-template-columns: 1fr;
  }
}
</style>