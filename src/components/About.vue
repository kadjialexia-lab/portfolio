<template>
  <section id="about" class="about-section">
    <div class="container">
      <h2 class="section-title">About Me</h2>
      <div class="about-content">
        <div class="about-text">
          <p>Hello! I'm KADJI TEKUE ALEXIA BELVA, a passionate web developer based in [Your Location]. I love creating beautiful and functional websites that make a difference.</p>
          <p>With expertise in modern web technologies, I specialize in building responsive and user-friendly applications. I'm always excited to take on new challenges and collaborate on innovative projects.</p>
        </div>
        <div class="about-image">
          <img src="/src/assets/image/alexia.jpg" alt="KADJI TEKUE ALEXIA BELVA" class="profile-image">
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// No script needed for static content
</script>

<style scoped>
.about-section {
  padding: 5rem 0;
  background: #f8f9fa;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.section-title {
  font-size: 2.5rem;
  text-align: center;
  margin-bottom: 3rem;
  color: #333;
}

.about-content {
  display: flex;
  align-items: center;
  gap: 3rem;
}

.about-text p {
  font-size: 1.1rem;
  line-height: 1.6;
  margin-bottom: 1rem;
  color: #555;
}

.placeholder-image {
  width: 300px;
  height: 300px;
  background: #ddd;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  color: #999;
  border-radius: 50%;
}

.profile-image {
  width: 300px;
  height: 300px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  .about-content {
    flex-direction: column;
    text-align: center;
  }
  .placeholder-image {
    width: 200px;
    height: 200px;
  }
}
</style>