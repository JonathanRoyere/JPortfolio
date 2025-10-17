<template>
  <div class="portfolio-container">
    <header class="portfolio-header">
      <h1>John Doe</h1>
      <p>Full Stack Developer</p>
    </header>

    <main class="portfolio-main">
      <section class="about-section">
        <Card>
          <template #title>About Me</template>
          <template #content>
            <p>Looool This is a brief introduction about me. I'm a passionate full stack developer with expertise in modern web technologies. I love creating intuitive and efficient applications that solve real-world problems.</p>
          </template>
        </Card>
      </section>

      <section class="skills-section">
        <Card>
          <template #title>Skills</template>
          <template #content>
            <div class="skills-grid">
              <div class="skill-item" v-for="skill in skills" :key="skill.name">
                <Chip :label="skill.name" :icon="skill.icon" />
              </div>
            </div>
          </template>
        </Card>
      </section>

      <section class="projects-section">
        <Card>
          <template #title>Projects</template>
          <template #content>
            <div class="projects-grid">
              <div class="project-card" v-for="project in projects" :key="project.title">
                <Panel :header="project.title">
                  <p>{{ project.description }}</p>
                  <div class="project-links">
                    <Button label="View Project" icon="pi pi-external-link" class="p-button-outlined" />
                  </div>
                </Panel>
              </div>
            </div>
          </template>
        </Card>
      </section>

      <section class="contact-section">
        <Card>
          <template #title>Contact Me</template>
          <template #content>
            <p>Feel free to reach out to me for any inquiries or collaboration opportunities.</p>
            <div class="contact-buttons">
              <Button label="Email" icon="pi pi-envelope" class="p-button-outlined" />
              <Button label="LinkedIn" icon="pi pi-linkedin" class="p-button-outlined" />
              <Button label="GitHub" icon="pi pi-github" class="p-button-outlined" />
            </div>
          </template>
        </Card>
      </section>
    </main>

    <footer class="portfolio-footer">
      <p>&copy; {{ new Date().getFullYear() }} John Doe. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
import Card from 'primevue/card';
import Chip from 'primevue/chip';
import Button from 'primevue/button';
import Panel from 'primevue/panel';

export default {
  name: 'App',
  components: {
    Card,
    Chip,
    Button,
    Panel
  },
  data() {
    return {
      skills: [
        { name: 'Vue.js', icon: 'pi pi-check' },
        { name: 'JavaScript', icon: 'pi pi-check' },
        { name: 'HTML/CSS', icon: 'pi pi-check' },
        { name: 'Node.js', icon: 'pi pi-check' },
        { name: 'Python', icon: 'pi pi-check' },
        { name: 'React', icon: 'pi pi-check' }
      ],
      projects: [
        {
          title: 'E-commerce Platform',
          description: 'A full-featured online shopping platform with payment integration.'
        },
        {
          title: 'Task Management App',
          description: 'A productivity application for managing daily tasks and projects.'
        },
        {
          title: 'Weather Dashboard',
          description: 'Real-time weather information with interactive maps and forecasts.'
        }
      ]
    };
  }
}
</script>

<style scoped>
.portfolio-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.portfolio-header {
  text-align: center;
  margin-bottom: 3rem;
}

.portfolio-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  color: var(--primary-color);
}

.portfolio-header p {
  font-size: 1.2rem;
  color: var(--text-color-secondary);
}

.portfolio-main {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
}

.skill-item {
  margin: 0.25rem;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.project-card {
  height: 100%;
}

.project-links {
  margin-top: 1rem;
  text-align: right;
}

.contact-buttons {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
}

.portfolio-footer {
  text-align: center;
  margin-top: 3rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--surface-d);
  color: var(--text-color-secondary);
}

@media (max-width: 768px) {
  .portfolio-container {
    padding: 1rem;
  }
  
  .portfolio-header h1 {
    font-size: 2rem;
  }
  
  .projects-grid {
    grid-template-columns: 1fr;
  }
  
  .contact-buttons {
    flex-direction: column;
    align-items: center;
  }
}
</style>