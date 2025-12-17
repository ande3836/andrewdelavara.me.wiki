Welcome to the an/* styles.css */

/* Global reset */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* Page layout */
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background-color: #0f1012;
  color: #f5f5f5;
  line-height: 1.6;
}

/* Top navigation */
header {
  background-color: #1e1e1e;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  position: sticky;
  top: 0;
  z-index: 100;
}

.nav-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0.75rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.site-title {
  font-size: 1.05rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: #cfb87c;
}

nav a {
  margin-left: 1.0rem;
  text-decoration: none;
  font-size: 0.95rem;
  color: #e5e5e5;
  opacity: 0.85;
  transition: opacity 0.2s ease, color 0.2s ease, transform 0.1s ease;
}

nav a:hover {
  opacity: 1;
  color: #ffffff;
  transform: translateY(-1px);
}

/* Main content wrapper */
.main-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 2.5rem 1.5rem 3rem 1.5rem;
}

/* Section headings */
h1, h2, h3 {
  font-weight: 600;
  color: #ffffff;
}

.section-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: #cfb87c;
  margin-bottom: 0.5rem;
}

.section-title {
  font-size: 2rem;
  margin-bottom: 0.75rem;
}

/* Intro / hero section */
.hero {
  display: grid;
  grid-template-columns: minmax(0, 3fr) minmax(0, 2fr);
  gap: 2rem;
  align-items: center;
}

.hero-text p {
  font-size: 1rem;
  color: #d4d4d4;
  max-width: 34rem;
}

.hero-text .name {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 0.2rem;
}

.hero-text .subtitle {
  font-size: 1.1rem;
  color: #cfb87c;
  margin-bottom: 1.25rem;
}

/* Call-to-action buttons */
.btn-row {
  margin-top: 1.75rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.6rem 1.2rem;
  border-radius: 999px;
  border: 1px solid #cfb87c;
  font-size: 0.9rem;
  text-decoration: none;
  cursor: pointer;
  background: transparent;
  color: #cfb87c;
  transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease;
}

.btn-primary {
  background-color: #cfb87c;
  color: #121212;
  border-color: #cfb87c;
}

.btn:hover {
  background-color: #f5f5f5;
  color: #121212;
  border-color: #f5f5f5;
}

/* Headshot card */
.hero-photo {
  display: flex;
  justify-content: flex-end;
}

.photo-card {
  width: 230px;
  aspect-ratio: 3 / 4;
  border-radius: 1.5rem;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: radial-gradient(circle at top, #cfb87c 0, #0f1012 55%);
  box-shadow:
    0 16px 40px rgba(0, 0, 0, 0.52),
    0 0 0 1px rgba(255, 255, 255, 0.02);
  display: flex;
  align-items: flex-end;
  justify-content: center;
}

.photo-card img {
  width: 100%;
  height: auto;
  display: block;
}

/* Resume section */
.resume-section {
  margin-top: 3rem;
  padding: 1.75rem 1.5rem;
  border-radius: 1.5rem;
  background: linear-gradient(135deg, #1a1a1b, #111218);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.resume-grid {
  display: grid;
  grid-template-columns: minmax(0, 3fr) minmax(0, 2fr);
  gap: 1.5rem;
}

.resume-list {
  list-style: none;
}

.resume-list li {
  margin-bottom: 0.4rem;
  color: #dcdcdc;
  font-size: 0.95rem;
}

.resume-download {
  display: flex;
  align-items: center;
  justify-content: flex-start;
}

/* Projects grid */
.projects-intro {
  max-width: 34rem;
  margin-bottom: 1.75rem;
  color: #d4d4d4;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}

.project-card {
  border-radius: 1.25rem;
  background: #18181b;
  border: 1px solid rgba(255, 255, 255, 0.08);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.project-thumb {
  width: 100%;
  height: 160px;
  object-fit: cover;
  background: #0b0b0d;
}

.project-body {
  padding: 1rem 1.1rem 1.1rem 1.1rem;
}

.project-title {
  font-size: 1.05rem;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.project-meta {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: #cfb87c;
  margin-bottom: 0.5rem;
}

.project-desc {
  font-size: 0.9rem;
  color: #d0d0d0;
  margin-bottom: 0.75rem;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
  font-size: 0.75rem;
}

.tag {
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.18);
}

/* Footer / contact */
footer {
  margin-top: 3rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  padding: 1.5rem 0 0.75rem 0;
}

.footer-inner {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 1.5rem 0.75rem 1.5rem;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  font-size: 0.9rem;
  color: #b5b5b5;
}

.footer-links a {
  margin-left: 0.75rem;
  text-decoration: none;
  color: #cfb87c;
  font-size: 0.9rem;
}

.footer-links a:hover {
  color: #ffffff;
}

/* Responsive */
@media (max-width: 720px) {
  .hero,
  .resume-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .hero-photo {
    justify-content: flex-start;
  }

  .photo-card {
    width: 200px;
  }

  .section-title {
    font-size: 1.6rem;
  }
}
drewdelavara.me wiki!
