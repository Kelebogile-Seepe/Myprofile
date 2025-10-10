<template>
  <div class="hero-section">
    <div class="main-content">
      <div class="image-container">
        <img src="../assets/kele.jpg" alt="Profile" class="profile-image" />
      </div>

      <div class="text-container">
        <h1><span class="highlight">HI</span> There!</h1>
        <p>Welcome to my digital space — a place where creativity meets code.</p>
        <p>I'm a passionate and driven software developer who thrives on turning complex problems into simple, elegant solutions.</p>
        <p>Whether you're building something new or enhancing what already exists, I’m excited about the opportunity to help bring ideas to life through technology.</p>
        <p>If you're a recruiter or hiring manager, I’d love to connect and explore how I can add value to your team.</p>
        <p>Lets take you through my profile</p>
        
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomePage'
}
</script>

<style scoped>
.hero-section {
  font-family: 'Segoe UI', sans-serif;
    background: url('../assets/Background.png'), #001f3f;
  background-blend-mode: overlay;
  background-size: cover;
  color: white;
  min-height: 100vh;
  padding-top: 80px;
}

.main-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 3rem;
  background: linear-gradient(to right, rgba(255,255,255,0.05), rgba(0,0,50,0.5));
}

.image-container {
  flex: 1;
  display: flex;
  justify-content: center;
}

.profile-image {
  width: 70%;
  border-radius: 10px;
  mix-blend-mode: lighten;
}

.text-container {
  flex: 1;
  color: white;
  padding-left: 2rem;
}

.text-container h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.text-container .highlight {
  font-weight: bold;
  color: #ffffff;
  font-size: 3.2rem;
}

.text-container p {
  font-size: 1.4rem;
  margin-top: 0.5rem;
}
</style>
