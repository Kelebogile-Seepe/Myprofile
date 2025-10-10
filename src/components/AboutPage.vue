<template>
  <section class="about-section" id="about">
    <div class="content">
      <h1>Who Am I?</h1>
      <h3>Kelebogile Prudence Seepe</h3>
      <p class="subtitle">Aspiring Software Developer | Fast Learner | Tech Enthusiast</p>
      <div class="description">
        <p>
          I am a passionate and dedicated software developer who discovered a deep interest in the world of technology — 
          a passion that led me to pursue a Diploma in Information Technology (Software Development).
          Through this qualification, I gained hands-on experience and solid skills in languages and technologies such as 
          C#, PHP, Java, HTML, JavaScript, CSS, SQL, PL/SQL, and Vue.js.
        </p>
        <p>
          To further enhance my knowledge, I’m currently pursuing a BSc in Information Technology, where I’m expanding my 
          expertise and embracing new technologies, including Python.
        </p>
        <p>
          As someone who thrives in fast-paced environments, I take pride in being a fast learner, hard worker, and a professional 
          who embraces pressure and challenges as opportunities to grow. With a few years of practical experience, I’ve learned 
          how to turn code into meaningful, impactful solutions.
        </p>
        <p>
          I'm particularly passionate about solving real-world problems through innovation, and I enjoy collaborating with 
          diverse teams to bring creative ideas to life.
        </p>
        <p>
          I bring energy, commitment, and a problem-solving mindset to every project, always striving to learn, contribute, 
          and grow within the ever-evolving world of software development.
        </p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutPage'
}
</script>

<style scoped>
.about-section {
  background: url('../assets/Background.png'), #001f3f;
  background-blend-mode: overlay;
  background-size: cover;
  color: white;
  padding: 100px 40px;
  font-family: 'Segoe UI', sans-serif;
  min-height: 100vh;
}

.content {
  max-width: 900px;
  margin: auto;
  text-align: center;
}

h1 {
  font-size: 3.5rem;
  margin-bottom: 10px;
}

h3 {
  font-size: 1.8rem;
  margin-bottom: 5px;
}

.subtitle {
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 30px;
}

.description p {
  font-size: 1.1rem;
  margin-bottom: 1.2rem;
  line-height: 1.6;
  text-align: justify;
}
</style>
