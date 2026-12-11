<template>
  <section id="experience" class="experience-section">
    <div class="container">
      <div class="section-header">
        <p class="section-eyebrow">Where I've Worked</p>
        <h2 class="section-title">My <em>Experience</em></h2>
      </div>

      <article class="experience-card">
        <div class="experience-heading">
          <div>
            <h3 class="role-title">Mobile &amp; Full-Stack Developer Intern</h3>
            <p class="company-name">J&amp;JP Global Co., Ltd.</p>
          </div>
          <p class="duration">3 Months (2026)</p>
        </div>
        <ul class="highlights">
          <li>Engineered <strong>VacTracker</strong>, a cross-platform poultry vaccination tracking mobile and web application using <strong>Flutter</strong>, <strong>NestJS</strong>, and <strong>PostgreSQL</strong>.</li>
          <li>Built core features including flock management, batch vaccination schedules, automated reminders, sick-chicken reporting, and veterinarian-farmer communication workflows.</li>
          <li>Developed RESTful APIs, integrated <strong>Cloudinary</strong> for media storage, and deployed the backend and database on <strong>Render</strong>.</li>
          <li>Conducted field visits with local poultry farmers and collaborated with stakeholders to refine user requirements and UX.</li>
        </ul>
      </article>
    </div>
  </section>
</template>

<style scoped>
.experience-section {
  padding: 100px 0;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
}
.section-eyebrow {
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--purple-500);
  margin-bottom: 10px;
}
.section-title {
  font-size: clamp(28px, 4vw, 42px);
  color: var(--text-primary);
  margin-bottom: 40px;
  letter-spacing: -0.03em;
}
.section-title em { color: var(--purple-500); font-style: italic; }
.experience-card {
  padding: 32px;
  border-radius: var(--radius-lg);
  border: 1px solid var(--border);
  background: var(--surface);
}
.experience-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 20px;
  padding-bottom: 22px;
  margin-bottom: 22px;
  border-bottom: 1px solid var(--border);
}
.role-title {
  font-size: 18px;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: 6px;
  font-family: 'DM Sans', sans-serif;
}
.company-name { font-size: 14px; color: var(--purple-500); }
.duration {
  flex-shrink: 0;
  font-size: 13px;
  color: var(--text-muted);
}
.highlights {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding-left: 20px;
  color: var(--text-secondary);
}
.highlights li {
  padding-left: 4px;
  font-size: 14px;
  line-height: 1.8;
  font-weight: 300;
}
.highlights li::marker { color: var(--purple-500); }
.highlights strong { color: var(--text-primary); font-weight: 500; }

@media (max-width: 600px) {
  .experience-card { padding: 24px 20px; }
  .experience-heading { flex-direction: column; gap: 8px; }
}
</style>
