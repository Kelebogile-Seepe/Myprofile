<template>
  <section class="projects-section" id="projects">
    <div class="content">
      <h1>Jump Into Git</h1>
      <div class="project-cards">
        <div class="project-card" @click="openLink('https://example.com/disaster')">
          <h2>01</h2>
          <p>Disaster Alleviation Foundation</p>
        </div>
        <div class="project-card" @click="openLink('https://example.com/medical')">
          <h2>02</h2>
          <p>Medical file Application</p>
        </div>
        <div class="project-card" @click="openLink('https://example.com/food')">
          <h2>03</h2>
          <p>Food Service</p>
        </div>
        <div class="project-card" @click="openLink('https://example.com/food')">
          <h2>04</h2>
          <p>Ticketing System</p>
        </div>
        <div class="project-card" @click="openLink('https://example.com/food')">
          <h2>05</h2>
          <p>Tshokolibane Primary School</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ProjectsSection',
  methods: {
    openLink(url) {
      window.open(url, '_blank');
    }
  }
}
</script>

<style scoped>
.projects-section {
  background: url('../assets/Background.png'), #001f3f;
  background-blend-mode: overlay;
  background-size: cover;
  color: white;
  padding: 100px 40px;
  font-family: 'Segoe UI', sans-serif;
  min-height: 100vh;
}

.content {
  max-width: 1000px;
  margin: auto;
  text-align: center;
}

h1 {
  font-size: 3rem;
  margin-bottom: 2rem;
}

.project-cards {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  justify-content: center;
}

.project-card {
  background-color: #0891b2;
  color: white;
  border-radius: 10px;
  padding: 2rem;
  width: 230px;
  cursor: pointer;
  transition: transform 0.3s, background-color 0.3s;
  box-shadow: 0 8px 20px rgba(0,0,0,0.3);
}

.project-card:hover {
  transform: scale(1.05);
  background-color: #06b6d4;
}

.project-card h2 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
}

.project-card p {
  font-size: 1.2rem;
}
</style>
