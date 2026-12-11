<template>
  <footer class="footer">
    <div class="container footer-inner">
      <p class="footer-brand">Doeung Sreypy</p>
      <p class="footer-sub">Full-Stack & Cross-Platform Mobile Developer</p>
      <p class="footer-tag">Building thoughtful web and mobile experiences, from idea to deployment.</p>
      <nav class="footer-links" aria-label="Footer navigation">
        <a href="#about">About</a>
        <a href="#experience">Experience</a>
        <a href="#skills">Skills</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#contact">Contact</a>
      </nav>
      <p class="footer-copy">© {{ year }} Doeung Sreypy</p>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  padding: 48px 0;
  border-top: 1px solid var(--border);
  text-align: center;
}
.footer-brand {
  font-family: 'DM Serif Display', serif;
  font-size: 20px;
  color: var(--text-primary);
  margin-bottom: 4px;
}
.footer-sub {
  font-size: 13px;
  color: var(--purple-500);
  margin-bottom: 12px;
  font-weight: 500;
}
.footer-tag {
  font-size: 13px;
  color: var(--text-muted);
  font-weight: 300;
  margin-bottom: 8px;
}
.footer-links {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 18px;
  margin: 20px 0;
}
.footer-links a {
  font-size: 12px;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.2s;
}
.footer-links a:hover { color: var(--purple-500); }
.footer-copy { font-size: 12px; color: var(--text-muted); }
</style>
