<template>
  <section class="contact-section" id="contact">
    <div class="container">
      <h1>Contact me</h1>

      <div class="contact-info">
        <div class="contact-item">
          <i class="pi pi-envelope icon"></i>
          <p>kelebogileseepe@gmail.com</p>
        </div>

        <div class="contact-item">
          <i class="pi pi-mobile icon"></i>
          <p>+27 82 066 9203</p>
        </div>

        <div class="contact-item">
          <i class="pi pi-linkedin icon"></i>
          <div>
            <p>Kelebogile Seepe</p>
            <a href="https://www.linkedin.com/in/kelebogile-seepe-3300bb257/" target="_blank">
              View LinkedIn Profile
            </a>
          </div>
        </div>
      </div>

      <div class="download-btn">
        <a href="/Kelebogile.pdf" download>
          Download My CV
        </a>
      </div>
    </div>
  </section>
</template>

<script>
import 'primeicons/primeicons.css';
export default {
  name: "ContactMe",
};
</script>

<style scoped>
.contact-section {
    background: url('../assets/Background.png'), #001f3f;
  background-blend-mode: overlay;
  background-size: cover;
  color: white;
  padding: 80px 20px;
  font-family: 'Segoe UI', sans-serif;
  min-height: 100vh;
}

.container {
  max-width: 1000px;
  margin: auto;
  text-align: center;
}

h1 {
  font-size: 3rem;
  margin-bottom: 2rem;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  align-items: center;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.icon {
  font-size: 2rem;
  color: #06b6d4;
}

.contact-item p {
  font-size: 1.4rem;
  margin: 0;
}

.contact-item a {
  color: #38bdf8;
  text-decoration: underline;
  font-size: 1rem;
}

.download-btn {
  margin-top: 3rem;
}

.download-btn a {
  display: inline-block;
  background-color: #06b6d4;
  color: white;
  padding: 12px 24px;
  border-radius: 25px;
  font-weight: bold;
  transition: background-color 0.3s;
}

.download-btn a:hover {
  background-color: #0891b2;
}
</style>
