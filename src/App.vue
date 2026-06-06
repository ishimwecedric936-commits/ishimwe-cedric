<template>
  <div class="portfolio">
    <nav class="navbar">
      <div class="nav-container">
        <span class="logo">dev__cedric</span>
        <div class="nav-links">
          <a href="#home">Home</a>
          <a href="#about">About</a>
          <a href="#projects">Projects</a>
          <a href="#skills">Skills</a>
          <a href="#contact">Contact</a>
        </div>
      </div>
    </nav>

    <header id="home" class="hero-section">
      <div class="hero-container">
        <div class="hero-content" id="about">
          <h1>Hi, I'm <span class="highlight">Cedric.</span></h1>
          <p class="subtitle">
            A Passionate Frontend Developer building impactful web experiences with 
            <strong>Vue.js, HTML, CSS, and JavaScript.</strong>
          </p>
          <a href="#projects" class="cta-button">Explore My Projects</a>
        </div>
        <div class="hero-avatar">
          <div class="avatar-circle">
            <img src="./assets/pic.jpeg" alt="Cedric Profile" />
            <div class="vue-badge">V</div>
          </div>
        </div>
      </div>
    </header>

    <section id="projects" class="section projects-section">
      <div class="container">
        <h2 class="section-title">Projects</h2>
        <div class="projects-grid">
          <div v-for="(project, index) in projects" :key="index" class="project-card">
            <div class="project-image-placeholder">
              <span>{{ project.title }} Preview</span>
            </div>
            <div class="project-info">
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
              <div class="tech-tags">
                <span v-for="tech in project.technologies" :key="tech" class="tag">
                  {{ tech }}
                </span>
              </div>
              <div class="project-links">
                <a :href="project.liveLink" target="_blank" class="link-btn live">Live Demo</a>
                <a :href="project.repoLink" target="_blank" class="link-btn repo">GitHub</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="skills" class="section skills-section">
      <div class="container">
        <h2 class="section-title">Skills & Tech Stack</h2>
        <div class="skills-grid">
          <div v-for="skill in skills" :key="skill.name" class="skill-card">
            <div class="skill-icon">{{ skill.icon }}</div>
            <h3>{{ skill.name }}</h3>
            <p>{{ skill.level }}</p>
          </div>
        </div>
      </div>
    </section>

    <section id="contact" class="section contact-section">
      <div class="container large-container">
        <h2 class="section-title">Get In Touch</h2>
        <p class="contact-desc">Have a project in mind or want to talk tech? Drop me a message or connect directly!</p>
        
        <div class="contact-split-layout">
          <div class="contact-info-sidebar">
            <a href="tel:0796921323" class="info-card-row">
              <span class="info-icon">📞</span>
              <div class="info-text">
                <span class="info-label">Phone</span>
                <span class="info-value">0796921323</span>
              </div>
            </a>
            <a href="mailto:ishimwecedric936@gmail.com" class="info-card-row">
              <span class="info-icon">✉️</span>
              <div class="info-text">
                <span class="info-label">Email</span>
                <span class="info-value">ishimwecedric936@gmail.com</span>
              </div>
            </a>
            <a href="https://github.com/ishimwecedric936-commits" target="_blank" class="info-card-row">
              <span class="info-icon">🐙</span>
              <div class="info-text">
                <span class="info-label">GitHub</span>
                <span class="info-value">ishimwecedric936-commits</span>
              </div>
            </a>
            <a href="https://instagram.com/dev__cedric" target="_blank" class="info-card-row">
              <span class="info-icon">📸</span>
              <div class="info-text">
                <span class="info-label">Instagram</span>
                <span class="info-value">dev__cedric</span>
              </div>
            </a>
          </div>

          <div class="contact-form-wrapper">
            <form @submit.prevent="handleSubmit" class="contact-form">
              <div class="form-group">
                <label for="name">Name</label>
                <input type="text" id="name" v-model="form.name" required placeholder="Your Name" />
              </div>
              <div class="form-group">
                <label for="email">Email</label>
                <input type="email" id="email" v-model="form.email" required placeholder="your.email@example.com" />
              </div>
              <div class="form-group">
                <label for="message">Message</label>
                <textarea id="message" v-model="form.message" rows="5" required placeholder="Tell me about your project..."></textarea>
              </div>
              <button type="submit" class="submit-button">Send Message</button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <footer class="footer">
      <p>&copy; 2026 dev__cedric. Built with Passion & Vue.js.</p>
    </footer>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'App',
  setup() {
    // Reactive Setup state for submission inputs
    const form = ref({
      name: '',
      email: '',
      message: ''
    });

    // Projects list dynamic catalog dataset
    const projects = ref([
      {
        title: 'E-commerce Dashboard',
        description: 'A clean operational interface displaying complex shop data, sales updates, and system metrics gracefully.',
        technologies: ['Vue.js', 'CSS Grid', 'JavaScript'],
        liveLink: '#',
        repoLink: 'https://github.com/ishimwecedric936-commits'
      },
      {
        title: 'Weather Forecast App',
        description: 'An interactive frontend web application fetching dynamic geolocation details via weather API services.',
        technologies: ['HTML', 'CSS', 'JavaScript'],
        liveLink: '#',
        repoLink: 'https://github.com/ishimwecedric936-commits'
      },
      {
        title: 'Personal Finance Tracker',
        description: 'A simple minimalist utility crafted to easily manage cash-flow calculations and budget items locally.',
        technologies: ['Vue.js', 'Flexbox', 'State Management'],
        liveLink: '#',
        repoLink: 'https://github.com/ishimwecedric936-commits'
      }
    ]);

    // Tech skills set configuration array
    const skills = ref([
      { name: 'HTML5', level: 'Advanced', icon: '🌐' },
      { name: 'CSS3 / Flexbox', level: 'Advanced', icon: '🎨' },
      { name: 'JavaScript', level: 'Intermediate', icon: '⚡' },
      { name: 'Vue.js', level: 'Intermediate', icon: '🟢' }
    ]);

    // Handle form submitting action event simulation
    const handleSubmit = () => {
      alert(`Thank you, ${form.value.name}! Your message was simulated successfully.`);
      form.value.name = '';
      form.value.email = '';
      form.value.message = '';
    };

    return {
      form,
      projects,
      skills,
      handleSubmit
    };
  }
};
</script>

<style>
/* --- Premium Modern Studio Dark Mode Palette Config --- */
:root {
  --bg-main: #0B132B;        /* Midnight Blue/Black Base */
  --bg-secondary: #1C2541;   /* Studio Navy Block Backgrounds */
  --text-main: #F8FAFC;      /* Crisp Off-White Titles */
  --text-muted: #94A3B8;     /* Soft Muted Slate Text */
  --accent: #C5A065;         /* Elegant Matte Warm Gold */
  --accent-light: #2A3454;   /* Translucent Accent Selection Box */
  --border-color: #334155;   /* Dark clean border separations */
}

/* --- Global Layout Structural Overrides --- */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  color: var(--text-main);
  background-color: var(--bg-main);
}

body {
  line-height: 1.6;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px;
}

.large-container {
  max-width: 1000px;
}

.section {
  padding: 100px 0;
}

.section-title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 40px;
  text-align: center;
  letter-spacing: -0.04em;
  color: var(--text-main);
}

/* --- Fixed Top Navbar Component Rules --- */
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  background: rgba(11, 19, 43, 0.9);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border-color);
  z-index: 1000;
}

.nav-container {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
}

.logo {
  font-weight: 700;
  font-size: 1.2rem;
  letter-spacing: -0.03em;
  color: var(--text-main);
}

.nav-links a {
  text-decoration: none;
  color: var(--text-muted);
  margin-left: 24px;
  font-weight: 500;
  font-size: 0.95rem;
  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: var(--accent);
}

/* --- Profile Hero Presentation --- */
.hero-section {
  padding: 180px 0 100px 0;
  background-color: var(--bg-main);
}

.hero-container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
}

.hero-content {
  max-width: 600px;
}

.hero-content h1 {
  font-size: 3.5rem;
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.04em;
  margin-bottom: 20px;
  color: var(--text-main);
}

.highlight {
  color: var(--accent);
}

.subtitle {
  font-size: 1.25rem;
  color: var(--text-muted);
  margin-bottom: 35px;
}

.cta-button {
  display: inline-block;
  background-color: var(--accent);
  color: #0B132B;
  text-decoration: none;
  padding: 14px 28px;
  border-radius: 4px;
  font-weight: 600;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.cta-button:hover {
  background-color: var(--text-main);
  color: #0B132B;
  transform: translateY(-2px);
}

.hero-avatar {
  flex-shrink: 0;
}

.avatar-circle {
  position: relative;
  width: 260px;
  height: 260px;
  border-radius: 50%;
  padding: 8px;
  border: 2px solid var(--border-color);
  background-color: var(--bg-secondary);
}

.avatar-circle img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.vue-badge {
  position: absolute;
  bottom: 15px;
  right: 15px;
  background: var(--bg-secondary);
  color: var(--accent);
  font-weight: 800;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 3px solid var(--bg-main);
  font-size: 1.1rem;
}

/* --- Projects Catalog Grid Section --- */
.projects-section {
  background-color: var(--bg-secondary);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
}

.project-card {
  background: var(--bg-main);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  overflow: hidden;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.project-card:hover {
  transform: translateY(-4px);
  border-color: var(--accent);
}

.project-image-placeholder {
  background: #111A36;
  height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  font-weight: 500;
  font-size: 0.9rem;
  letter-spacing: 0.05em;
  border-bottom: 1px solid var(--border-color);
}

.project-info {
  padding: 24px;
}

.project-info h3 {
  margin-bottom: 10px;
  font-size: 1.3rem;
  letter-spacing: -0.02em;
  color: var(--text-main);
}

.project-info p {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-bottom: 20px;
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 24px;
}

.tag {
  background: var(--accent-light);
  color: #FFFFFF;
  font-size: 0.8rem;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 4px;
  border: 1px solid var(--border-color);
}

.project-links {
  display: flex;
  gap: 12px;
}

.link-btn {
  flex: 1;
  text-align: center;
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 600;
  padding: 10px 0;
  border-radius: 4px;
  transition: background 0.2s ease, color 0.2s ease;
}

.link-btn.live {
  background: var(--accent);
  color: #0B132B;
}

.link-btn.live:hover {
  background: var(--text-main);
}

.link-btn.repo {
  background: transparent;
  color: var(--text-main);
  border: 1px solid var(--border-color);
}

.link-btn.repo:hover {
  background: var(--bg-secondary);
}

/* --- Skills Layout Elements --- */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.skill-card {
  background: var(--bg-main);
  border: 1px solid var(--border-color);
  padding: 30px 20px;
  text-align: center;
  border-radius: 6px;
  transition: border-color 0.2s ease;
}

.skill-card:hover {
  border-color: var(--accent);
}

.skill-icon {
  font-size: 2.5rem;
  margin-bottom: 15px;
}

.skill-card h3 {
  font-size: 1.1rem;
  margin-bottom: 5px;
  color: var(--text-main);
}

.skill-card p {
  color: var(--text-muted);
  font-size: 0.85rem;
}

/* --- Contact Section Modern Split Layout Config --- */
.contact-section {
  background-color: var(--bg-secondary);
}

.contact-desc {
  text-align: center;
  color: var(--text-muted);
  margin-bottom: 50px;
}

.contact-split-layout {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 40px;
  align-items: start;
}

/* Left Column Panel Sidebar Styles */
.contact-info-sidebar {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.info-card-row {
  background: var(--bg-main);
  border: 1px solid var(--border-color);
  padding: 20px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  gap: 20px;
  text-decoration: none;
  color: inherit;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.info-card-row:hover {
  transform: translateX(4px);
  border-color: var(--accent);
}

.info-icon {
  font-size: 2rem;
  background: var(--bg-secondary);
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  border: 1px solid var(--border-color);
  flex-shrink: 0;
}

.info-text {
  display: flex;
  flex-direction: column;
}

.info-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--accent);
  font-weight: 700;
  margin-bottom: 2px;
}

.info-value {
  font-size: 1rem;
  color: var(--text-main);
  font-weight: 500;
  word-break: break-all;
}

/* Right Column Panel Message Form Box Styles */
.contact-form-wrapper {
  width: 100%;
}

.contact-form {
  background: var(--bg-main);
  padding: 40px;
  border-radius: 6px;
  border: 1px solid var(--border-color);
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 8px;
  color: var(--text-main);
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
  border-radius: 4px;
  font-family: inherit;
  color: #FFFFFF;
  transition: border-color 0.2s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--accent);
  background: var(--bg-main);
}

.submit-button {
  width: 100%;
  background: var(--accent);
  color: #0B132B;
  border: none;
  padding: 14px;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.submit-button:hover {
  background: var(--text-main);
}

/* --- Footer Elements --- */
.footer {
  text-align: center;
  padding: 40px 20px;
  font-size: 0.9rem;
  color: var(--text-muted);
  border-top: 1px solid var(--border-color);
  background: var(--bg-main);
}

/* --- Media Queries Responsive Structural Breakpoints --- */
@media (max-width: 868px) {
  .contact-split-layout {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .info-card-row:hover {
    transform: translateY(-2px);
  }
}

@media (max-width: 768px) {
  .hero-container {
    flex-direction: column-reverse;
    text-align: center;
    padding-top: 40px;
  }
  
  .hero-content h1 {
    font-size: 2.5rem;
  }
  
  .nav-links {
    display: none;
  }
}
</style>