<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jonathan Rivera Borja | Junior Developer</title>
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Exo+2:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #050a0f;
  --bg2: #0a1520;
  --bg3: #0d1f30;
  --accent: #00d4ff;
  --accent2: #00ff88;
  --accent3: #7c3aed;
  --text: #e2f4ff;
  --text2: #8ab4cc;
  --border: rgba(0,212,255,0.18);
  --glow: 0 0 18px rgba(0,212,255,0.3);
  --mono: 'Share Tech Mono', monospace;
  --body: 'Exo 2', sans-serif;
}
* { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior: smooth; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--body);
  min-height: 100vh;
  overflow-x: hidden;
}

/* ---- GRID BG ---- */
body::before {
  content:'';
  position:fixed; inset:0; z-index:0; pointer-events:none;
  background-image:
    linear-gradient(rgba(0,212,255,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,212,255,0.04) 1px, transparent 1px);
  background-size: 40px 40px;
  animation: gridShift 20s linear infinite;
}
@keyframes gridShift { to { background-position: 40px 40px; } }

/* ---- NAV ---- */
nav {
  position:fixed; top:0; left:0; right:0; z-index:100;
  background: rgba(5,10,15,0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  padding: 0 2rem;
  height: 60px;
  display:flex; align-items:center; justify-content:space-between;
}
.nav-logo {
  font-family: var(--mono);
  color: var(--accent);
  font-size: 1rem;
  letter-spacing: 2px;
}
.nav-logo span { color: var(--accent2); }
.nav-links { display:flex; gap:1.5rem; list-style:none; }
.nav-links a {
  color: var(--text2);
  text-decoration:none;
  font-size:0.85rem;
  letter-spacing:1px;
  text-transform:uppercase;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--accent); }
.btn-admin {
  background: transparent;
  border: 1px solid var(--accent);
  color: var(--accent);
  padding: 6px 16px;
  font-family: var(--mono);
  font-size:0.78rem;
  cursor:pointer;
  letter-spacing:1px;
  transition: all 0.2s;
  border-radius: 3px;
}
.btn-admin:hover { background: var(--accent); color: var(--bg); box-shadow: var(--glow); }

/* ---- SECTIONS ---- */
section { position:relative; z-index:1; }

/* ---- HERO ---- */
#hero {
  min-height: 100vh;
  display:flex; flex-direction:column; align-items:center; justify-content:center;
  text-align:center; padding: 6rem 2rem 4rem;
}
.hero-tag {
  font-family: var(--mono);
  color: var(--accent2);
  font-size:0.82rem;
  letter-spacing:4px;
  text-transform:uppercase;
  margin-bottom:1rem;
  opacity:0; animation: fadeUp 0.6s 0.2s forwards;
}
.hero-name {
  font-size: clamp(2.5rem, 6vw, 5rem);
  font-weight:700;
  line-height:1.1;
  margin-bottom:0.5rem;
  opacity:0; animation: fadeUp 0.6s 0.4s forwards;
}
.hero-name .accent { color: var(--accent); }
.hero-title {
  font-family: var(--mono);
  color: var(--text2);
  font-size: clamp(0.9rem, 2vw, 1.1rem);
  letter-spacing:3px;
  margin-bottom:2rem;
  opacity:0; animation: fadeUp 0.6s 0.6s forwards;
}
.hero-desc {
  max-width:600px;
  color: var(--text2);
  line-height:1.8;
  font-size:1rem;
  margin-bottom:2.5rem;
  opacity:0; animation: fadeUp 0.6s 0.8s forwards;
}
.hero-btns {
  display:flex; gap:1rem; flex-wrap:wrap; justify-content:center;
  opacity:0; animation: fadeUp 0.6s 1s forwards;
}
.btn-primary {
  background: var(--accent);
  color: var(--bg);
  border:none; padding:12px 28px;
  font-family: var(--body);
  font-weight:700; font-size:0.9rem;
  cursor:pointer; border-radius:3px;
  letter-spacing:1px; text-transform:uppercase;
  transition: all 0.2s;
  text-decoration:none; display:inline-block;
}
.btn-primary:hover { box-shadow: var(--glow); transform: translateY(-2px); }
.btn-outline {
  background: transparent;
  color: var(--accent2);
  border:1px solid var(--accent2);
  padding:12px 28px;
  font-family: var(--body);
  font-weight:600; font-size:0.9rem;
  cursor:pointer; border-radius:3px;
  letter-spacing:1px; text-transform:uppercase;
  transition: all 0.2s;
  text-decoration:none; display:inline-block;
}
.btn-outline:hover { background: rgba(0,255,136,0.1); }
.scroll-hint {
  margin-top:4rem;
  color: var(--text2);
  font-family: var(--mono);
  font-size:0.75rem;
  letter-spacing:2px;
  animation: pulse 2s infinite;
}
@keyframes pulse { 0%,100%{opacity:0.4} 50%{opacity:1} }
@keyframes fadeUp { from{opacity:0;transform:translateY(24px)} to{opacity:1;transform:translateY(0)} }

/* ---- SECTION COMMON ---- */
.section-inner { max-width:960px; margin:0 auto; padding:6rem 2rem; }
.section-label {
  font-family: var(--mono);
  color: var(--accent);
  font-size:0.78rem;
  letter-spacing:4px;
  text-transform:uppercase;
  margin-bottom:0.5rem;
}
.section-title {
  font-size: clamp(1.8rem, 4vw, 2.8rem);
  font-weight:700;
  margin-bottom:3rem;
  line-height:1.2;
}
.section-title span { color: var(--accent); }

/* ---- SKILLS ---- */
#skills { background: var(--bg2); }
.skills-grid {
  display:grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap:1rem;
}
.skill-card {
  background: var(--bg3);
  border:1px solid var(--border);
  border-radius:6px;
  padding:1.2rem 1rem;
  text-align:center;
  transition: all 0.25s;
}
.skill-card:hover {
  border-color: var(--accent);
  box-shadow: var(--glow);
  transform: translateY(-4px);
}
.skill-icon {
  font-size:2rem;
  margin-bottom:0.5rem;
  display:block;
}
.skill-name {
  font-family: var(--mono);
  font-size:0.82rem;
  color: var(--text2);
  letter-spacing:1px;
}
.soft-skills { margin-top:2.5rem; }
.soft-skills-title {
  font-family: var(--mono);
  color: var(--accent2);
  font-size:0.8rem;
  letter-spacing:3px;
  margin-bottom:1rem;
}
.tags { display:flex; flex-wrap:wrap; gap:0.6rem; }
.tag {
  background: rgba(0,255,136,0.08);
  border:1px solid rgba(0,255,136,0.2);
  color: var(--accent2);
  padding:5px 14px;
  border-radius:20px;
  font-size:0.82rem;
  font-family: var(--mono);
}

/* ---- PROJECTS ---- */
#projects { background: var(--bg); }
.projects-grid {
  display:grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap:1.5rem;
}
.project-card {
  background: var(--bg2);
  border:1px solid var(--border);
  border-radius:8px;
  padding:1.5rem;
  transition: all 0.25s;
  position:relative; overflow:hidden;
}
.project-card::before {
  content:'';
  position:absolute; top:0; left:0; right:0; height:2px;
  background: linear-gradient(90deg, var(--accent), var(--accent2));
  opacity:0; transition:opacity 0.25s;
}
.project-card:hover { transform: translateY(-4px); border-color:rgba(0,212,255,0.4); }
.project-card:hover::before { opacity:1; }
.project-year {
  font-family: var(--mono);
  color: var(--accent);
  font-size:0.75rem;
  letter-spacing:2px;
  margin-bottom:0.75rem;
}
.project-title {
  font-size:1.1rem;
  font-weight:700;
  margin-bottom:0.75rem;
  color: var(--text);
}
.project-desc {
  color: var(--text2);
  font-size:0.9rem;
  line-height:1.7;
  margin-bottom:1rem;
}
.project-tech { display:flex; flex-wrap:wrap; gap:0.4rem; }
.tech-badge {
  background: rgba(0,212,255,0.1);
  border:1px solid rgba(0,212,255,0.2);
  color: var(--accent);
  padding:3px 10px;
  border-radius:3px;
  font-size:0.75rem;
  font-family: var(--mono);
}

/* ---- EDUCATION ---- */
#education { background: var(--bg2); }
.edu-grid { display:grid; gap:1.5rem; }
.edu-card {
  background: var(--bg3);
  border:1px solid var(--border);
  border-left:3px solid var(--accent);
  border-radius:0 8px 8px 0;
  padding:1.5rem;
  display:flex; gap:1.5rem; align-items:flex-start;
}
.edu-icon {
  width:48px; height:48px; flex-shrink:0;
  background: rgba(0,212,255,0.1);
  border-radius:8px;
  display:flex; align-items:center; justify-content:center;
  font-size:1.5rem;
}
.edu-status {
  display:inline-block;
  font-family: var(--mono);
  font-size:0.72rem;
  padding:3px 10px;
  border-radius:20px;
  margin-top:0.4rem;
}
.edu-status.active {
  background: rgba(0,255,136,0.1);
  border:1px solid rgba(0,255,136,0.3);
  color: var(--accent2);
}
.edu-institution { color: var(--text2); font-size:0.9rem; margin-bottom:0.25rem; }
.edu-degree { font-size:1rem; font-weight:600; }

/* ---- CERTS ---- */
#certifications { background: var(--bg); }
.certs-bar {
  background: var(--bg2);
  border:1px solid var(--border);
  border-radius:8px;
  padding:2rem;
  display:flex; align-items:center; gap:2rem; flex-wrap:wrap;
}
.cert-badge {
  background: linear-gradient(135deg, rgba(0,212,255,0.15), rgba(124,58,237,0.15));
  border:1px solid rgba(0,212,255,0.3);
  border-radius:8px;
  padding:1rem 1.5rem;
  text-align:center;
  min-width:160px;
}
.cert-level {
  font-family: var(--mono);
  color: var(--accent);
  font-size:1.5rem;
  font-weight:700;
}
.cert-label { color: var(--text2); font-size:0.82rem; margin-top:0.25rem; }
.cert-progress { flex:1; min-width:220px; }
.progress-label {
  display:flex; justify-content:space-between;
  font-family: var(--mono); font-size:0.78rem;
  color: var(--text2); margin-bottom:0.5rem;
}
.progress-track {
  background: rgba(255,255,255,0.07);
  border-radius:4px; height:8px; overflow:hidden;
}
.progress-fill {
  height:100%;
  background: linear-gradient(90deg, var(--accent), var(--accent2));
  border-radius:4px;
  animation: growBar 1.5s 0.5s ease-out both;
  width: 15.4%;
}
@keyframes growBar { from{width:0} }

/* ---- CONTACT ---- */
#contact { background: var(--bg2); }
.contact-grid {
  display:grid; grid-template-columns:1fr 1fr; gap:2rem;
}
.contact-item {
  background: var(--bg3);
  border:1px solid var(--border);
  border-radius:8px;
  padding:1.25rem 1.5rem;
  display:flex; align-items:center; gap:1rem;
  transition: all 0.2s;
}
.contact-item:hover { border-color:var(--accent); box-shadow: var(--glow); }
.contact-icon {
  width:40px; height:40px; flex-shrink:0;
  background: rgba(0,212,255,0.1);
  border-radius:6px;
  display:flex; align-items:center; justify-content:center;
  font-size:1.2rem;
}
.contact-label { color: var(--text2); font-size:0.78rem; font-family: var(--mono); letter-spacing:1px; }
.contact-val { font-size:0.95rem; color: var(--text); margin-top:2px; }
.contact-val a { color: var(--accent); text-decoration:none; }
.contact-val a:hover { text-decoration:underline; }

/* ---- FOOTER ---- */
footer {
  position:relative; z-index:1;
  text-align:center; padding:2rem;
  border-top:1px solid var(--border);
  color: var(--text2);
  font-family: var(--mono);
  font-size:0.78rem;
  letter-spacing:1px;
}
footer span { color: var(--accent); }

/* ========== LOGIN MODAL ========== */
#loginModal {
  display:none; position:fixed; inset:0; z-index:200;
  background: rgba(0,0,0,0.85);
  align-items:center; justify-content:center;
}
#loginModal.open { display:flex; }
.modal-box {
  background: var(--bg2);
  border:1px solid var(--border);
  border-radius:10px;
  padding:2.5rem;
  width:100%; max-width:420px;
  box-shadow: 0 0 40px rgba(0,212,255,0.2);
}
.modal-title {
  font-family: var(--mono);
  color: var(--accent);
  font-size:1rem;
  letter-spacing:3px;
  text-align:center;
  margin-bottom:2rem;
  text-transform:uppercase;
}
.field { margin-bottom:1.2rem; }
.field label {
  display:block;
  font-family: var(--mono);
  font-size:0.75rem;
  color: var(--text2);
  letter-spacing:2px;
  margin-bottom:0.4rem;
}
.field input {
  width:100%;
  background: var(--bg3);
  border:1px solid var(--border);
  border-radius:4px;
  padding:10px 14px;
  color: var(--text);
  font-family: var(--mono);
  font-size:0.9rem;
  outline:none;
  transition: border-color 0.2s;
}
.field input:focus { border-color: var(--accent); box-shadow: var(--glow); }
.login-err {
  color: #ff5555;
  font-family: var(--mono);
  font-size:0.78rem;
  margin-bottom:1rem;
  display:none;
}
.btn-full {
  width:100%;
  background: var(--accent);
  color: var(--bg);
  border:none; padding:12px;
  font-family: var(--mono);
  font-weight:700; font-size:0.9rem;
  cursor:pointer; border-radius:4px;
  letter-spacing:2px; text-transform:uppercase;
  transition: all 0.2s;
}
.btn-full:hover { box-shadow: var(--glow); }
.btn-cancel {
  width:100%; background:transparent;
  color: var(--text2); border:1px solid var(--border);
  padding:10px; margin-top:0.75rem;
  font-family: var(--mono); font-size:0.82rem;
  cursor:pointer; border-radius:4px; letter-spacing:1px;
}
.btn-cancel:hover { border-color: var(--text2); color: var(--text); }

/* ========== ADMIN PANEL ========== */
#adminPanel {
  display:none; position:fixed; inset:0; z-index:200;
  background: var(--bg);
  overflow-y:auto;
}
#adminPanel.open { display:block; }
.admin-header {
  background: var(--bg2);
  border-bottom:1px solid var(--border);
  padding:1rem 2rem;
  display:flex; align-items:center; justify-content:space-between;
  position:sticky; top:0; z-index:10;
}
.admin-title {
  font-family: var(--mono);
  color: var(--accent);
  font-size:0.95rem;
  letter-spacing:3px;
}
.btn-logout {
  background:transparent; border:1px solid #ff5555;
  color:#ff5555; padding:6px 16px;
  font-family: var(--mono); font-size:0.78rem;
  cursor:pointer; border-radius:3px; letter-spacing:1px;
}
.btn-logout:hover { background:#ff5555; color:var(--bg); }
.admin-body { max-width:800px; margin:0 auto; padding:2rem; }
.admin-section {
  background: var(--bg2);
  border:1px solid var(--border);
  border-radius:8px;
  padding:1.75rem;
  margin-bottom:1.5rem;
}
.admin-section-title {
  font-family: var(--mono);
  color: var(--accent2);
  font-size:0.8rem;
  letter-spacing:3px;
  text-transform:uppercase;
  margin-bottom:1.25rem;
  padding-bottom:0.75rem;
  border-bottom:1px solid var(--border);
}
.form-row { display:grid; grid-template-columns:1fr 1fr; gap:1rem; }
.form-group { margin-bottom:1rem; }
.form-group label {
  display:block; font-family:var(--mono);
  font-size:0.72rem; color:var(--text2);
  letter-spacing:2px; margin-bottom:0.35rem;
}
.form-group input,
.form-group textarea,
.form-group select {
  width:100%;
  background: var(--bg3);
  border:1px solid var(--border);
  border-radius:4px;
  padding:9px 12px;
  color: var(--text);
  font-family: var(--body);
  font-size:0.9rem;
  outline:none; transition: border-color 0.2s;
  resize: vertical;
}
.form-group input:focus,
.form-group textarea:focus { border-color: var(--accent); }
.admin-save {
  background: var(--accent2);
  color: var(--bg);
  border:none; padding:11px 28px;
  font-family: var(--mono);
  font-weight:700; font-size:0.85rem;
  cursor:pointer; border-radius:4px;
  letter-spacing:2px; text-transform:uppercase;
  transition: all 0.2s;
}
.admin-save:hover { box-shadow: 0 0 18px rgba(0,255,136,0.35); }
.save-confirm {
  display:none; margin-left:1rem;
  font-family:var(--mono); font-size:0.8rem; color:var(--accent2);
}
/* projects list editor */
.project-editor { border:1px solid var(--border); border-radius:6px; padding:1rem; margin-bottom:1rem; }
.project-editor-title {
  font-family:var(--mono); color:var(--accent);
  font-size:0.8rem; letter-spacing:2px; margin-bottom:0.75rem;
}
.btn-add { background:transparent; border:1px dashed var(--accent);
  color:var(--accent); padding:8px 18px; font-family:var(--mono);
  font-size:0.78rem; cursor:pointer; border-radius:4px; width:100%; margin-top:0.5rem;
}
.btn-add:hover { background: rgba(0,212,255,0.08); }
.btn-remove { background:transparent; border:1px solid rgba(255,85,85,0.3);
  color:#ff5555; padding:5px 12px; font-family:var(--mono);
  font-size:0.72rem; cursor:pointer; border-radius:3px; float:right;
}

/* responsive */
@media(max-width:640px) {
  nav { padding:0 1rem; }
  .nav-links { display:none; }
  .contact-grid { grid-template-columns:1fr; }
  .form-row { grid-template-columns:1fr; }
  .certs-bar { flex-direction:column; }
}
</style>
</head>
<body>

<!-- ===== NAV ===== -->
<nav>
  <div class="nav-logo">&lt;<span>JRB</span>/&gt;</div>
  <ul class="nav-links">
    <li><a href="#about">Perfil</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Proyectos</a></li>
    <li><a href="#education">Educación</a></li>
    <li><a href="#contact">Contacto</a></li>
  </ul>
  <button class="btn-admin" onclick="openLogin()">⚙ Admin</button>
</nav>

<!-- ===== HERO ===== -->
<section id="about">
  <div id="hero">
    <p class="hero-tag" id="d-tag">// Junior Developer & Cloud Computing</p>
    <h1 class="hero-name" id="d-name">Jonathan <span class="accent">Rivera</span> Borja</h1>
    <p class="hero-title" id="d-title">JUNIOR DEVELOPER | CLOUD COMPUTING STUDENT</p>
    <p class="hero-desc" id="d-desc">Estudiante de grado 11° del Instituto Educativo Rural El Cerro y aprendiz del programa Técnico en Programación de Aplicaciones y Servicios para la Nube del SENA. Responsable, autodidacta y con gran interés en fortalecer mis habilidades en desarrollo de software.</p>
    <div class="hero-btns">
      <a href="#projects" class="btn-primary">Ver Proyectos</a>
      <a href="#contact" class="btn-outline">Contacto</a>
    </div>
    <p class="scroll-hint">▼ SCROLL</p>
  </div>
</section>

<!-- ===== SKILLS ===== -->
<section id="skills">
  <div class="section-inner">
    <p class="section-label">// stack</p>
    <h2 class="section-title">Tecnologías &amp; <span>Herramientas</span></h2>
    <div class="skills-grid" id="d-skills-grid"></div>
    <div class="soft-skills">
      <p class="soft-skills-title">// habilidades blandas</p>
      <div class="tags" id="d-soft-tags"></div>
    </div>
  </div>
</section>

<!-- ===== PROJECTS ===== -->
<section id="projects">
  <div class="section-inner">
    <p class="section-label">// portafolio</p>
    <h2 class="section-title">Proyectos <span>Académicos</span></h2>
    <div class="projects-grid" id="d-projects-grid"></div>
  </div>
</section>

<!-- ===== EDUCATION ===== -->
<section id="education">
  <div class="section-inner">
    <p class="section-label">// formación</p>
    <h2 class="section-title">Educación &amp; <span>Certificaciones</span></h2>
    <div class="edu-grid" id="d-edu-grid"></div>
  </div>
</section>

<!-- ===== CERTIFICATIONS ===== -->
<section id="certifications">
  <div class="section-inner">
    <p class="section-label">// logros</p>
    <h2 class="section-title">Ruta <span>SENA</span></h2>
    <div class="certs-bar">
      <div class="cert-badge">
        <div class="cert-level" id="d-cert-level">Niv. 2</div>
        <div class="cert-label">En curso</div>
      </div>
      <div class="cert-progress">
        <div class="progress-label">
          <span id="d-cert-progress-label">Progreso en ruta (Niv 2 / 13)</span>
          <span id="d-cert-pct">15%</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" id="d-cert-bar"></div>
        </div>
        <p style="color:var(--text2);font-size:0.82rem;margin-top:0.6rem;" id="d-cert-note">Objetivo: completar la ruta formativa hasta Nivel 13</p>
      </div>
    </div>
  </div>
</section>

<!-- ===== CONTACT ===== -->
<section id="contact">
  <div class="section-inner">
    <p class="section-label">// contacto</p>
    <h2 class="section-title">Hablemos <span>;)</span></h2>
    <div class="contact-grid" id="d-contact-grid"></div>
  </div>
</section>

<!-- ===== FOOTER ===== -->
<footer>
  <span id="d-footer-name">Jonathan Rivera Borja</span> &bull; Junior Developer &bull; Carepa, Antioquia &bull; <span id="d-footer-year">2025</span>
</footer>

<!-- ===== LOGIN MODAL ===== -->
<div id="loginModal">
  <div class="modal-box">
    <p class="modal-title">// Acceso Admin</p>
    <div class="field">
      <label>USUARIO</label>
      <input type="text" id="loginUser" placeholder="usuario" autocomplete="username">
    </div>
    <div class="field">
      <label>CONTRASEÑA</label>
      <input type="password" id="loginPass" placeholder="••••••••" autocomplete="current-password">
    </div>
    <p class="login-err" id="loginErr">⚠ Credenciales incorrectas</p>
    <button class="btn-full" onclick="doLogin()">INGRESAR</button>
    <button class="btn-cancel" onclick="closeLogin()">Cancelar</button>
  </div>
</div>

<!-- ===== ADMIN PANEL ===== -->
<div id="adminPanel">
  <div class="admin-header">
    <span class="admin-title">// PANEL DE ADMINISTRACIÓN</span>
    <button class="btn-logout" onclick="doLogout()">Cerrar sesión</button>
  </div>
  <div class="admin-body">

    <!-- PERFIL -->
    <div class="admin-section">
      <p class="admin-section-title">// Información Personal</p>
      <div class="form-row">
        <div class="form-group">
          <label>NOMBRE COMPLETO</label>
          <input type="text" id="a-name">
        </div>
        <div class="form-group">
          <label>TÍTULO PROFESIONAL</label>
          <input type="text" id="a-title">
        </div>
      </div>
      <div class="form-group">
        <label>DESCRIPCIÓN / PERFIL</label>
        <textarea id="a-desc" rows="4"></textarea>
      </div>
      <button class="admin-save" onclick="saveProfile()">Guardar Perfil</button>
      <span class="save-confirm" id="sc-profile">✓ Guardado</span>
    </div>

    <!-- SKILLS TECNICOS -->
    <div class="admin-section">
      <p class="admin-section-title">// Tecnologías (separadas por coma)</p>
      <div class="form-group">
        <label>TECH SKILLS (nombre,emoji — una por línea)</label>
        <textarea id="a-skills" rows="8" placeholder="JavaScript,⚡&#10;Node.js,🟢&#10;MySQL,🗄️"></textarea>
      </div>
      <div class="form-group">
        <label>HABILIDADES BLANDAS (separadas por coma)</label>
        <input type="text" id="a-soft">
      </div>
      <button class="admin-save" onclick="saveSkills()">Guardar Skills</button>
      <span class="save-confirm" id="sc-skills">✓ Guardado</span>
    </div>

    <!-- PROYECTOS -->
    <div class="admin-section">
      <p class="admin-section-title">// Proyectos</p>
      <div id="a-projects-list"></div>
      <button class="btn-add" onclick="addProject()">+ Agregar Proyecto</button>
      <br><br>
      <button class="admin-save" onclick="saveProjects()">Guardar Proyectos</button>
      <span class="save-confirm" id="sc-projects">✓ Guardado</span>
    </div>

    <!-- EDUCACIÓN -->
    <div class="admin-section">
      <p class="admin-section-title">// Educación</p>
      <div id="a-edu-list"></div>
      <button class="btn-add" onclick="addEdu()">+ Agregar Estudio</button>
      <br><br>
      <button class="admin-save" onclick="saveEdu()">Guardar Educación</button>
      <span class="save-confirm" id="sc-edu">✓ Guardado</span>
    </div>

    <!-- CERTIFICACIONES SENA -->
    <div class="admin-section">
      <p class="admin-section-title">// Certificaciones SENA</p>
      <div class="form-row">
        <div class="form-group">
          <label>NIVEL ACTUAL</label>
          <input type="text" id="a-cert-level" placeholder="Niv. 2">
        </div>
        <div class="form-group">
          <label>NIVEL MÁXIMO</label>
          <input type="number" id="a-cert-max" placeholder="13">
        </div>
      </div>
      <div class="form-group">
        <label>NOTA ADICIONAL</label>
        <input type="text" id="a-cert-note">
      </div>
      <button class="admin-save" onclick="saveCerts()">Guardar Certs</button>
      <span class="save-confirm" id="sc-certs">✓ Guardado</span>
    </div>

    <!-- CONTACTO -->
    <div class="admin-section">
      <p class="admin-section-title">// Información de Contacto</p>
      <div class="form-row">
        <div class="form-group">
          <label>TELÉFONO</label>
          <input type="text" id="a-phone">
        </div>
        <div class="form-group">
          <label>EMAIL</label>
          <input type="text" id="a-email">
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label>GITHUB URL</label>
          <input type="text" id="a-github">
        </div>
        <div class="form-group">
          <label>UBICACIÓN</label>
          <input type="text" id="a-location">
        </div>
      </div>
      <div class="form-group">
        <label>IDIOMAS</label>
        <input type="text" id="a-langs" placeholder="Español: Nativo | Inglés: Básico">
      </div>
      <button class="admin-save" onclick="saveContact()">Guardar Contacto</button>
      <span class="save-confirm" id="sc-contact">✓ Guardado</span>
    </div>

  </div>
</div>

<script>
// =============================================
// DEFAULT DATA
// =============================================
const DEFAULTS = {
  name: "Jonathan Rivera Borja",
  title: "JUNIOR DEVELOPER | CLOUD COMPUTING STUDENT",
  tag: "// Junior Developer & Cloud Computing",
  desc: "Estudiante de grado 11° del Instituto Educativo Rural El Cerro y aprendiz del programa Técnico en Programación de Aplicaciones y Servicios para la Nube del SENA. Responsable, autodidacta y con gran interés en fortalecer mis habilidades en desarrollo de software.",
  skills: [
    {name:"JavaScript",icon:"⚡"},
    {name:"Node.js",icon:"🟢"},
    {name:"MySQL",icon:"🗄️"},
    {name:"Cloud Computing",icon:"☁️"},
    {name:"Git & GitHub",icon:"🐙"},
    {name:"HTML & CSS",icon:"🎨"},
    {name:"Visual Studio Code",icon:"💻"},
    {name:"Ofimática",icon:"📊"}
  ],
  soft: ["Trabajo en equipo","Aprendizaje rápido","Responsabilidad","Adaptabilidad","Resolución de problemas","Comunicación"],
  projects: [
    {title:"Desarrollo Web Básico",year:"2024–2025",desc:"Creación de páginas web como parte de prácticas académicas y ejercicios de programación del SENA.",tech:"HTML,CSS,JavaScript"},
    {title:"Bases de Datos con MySQL",year:"2024–2025",desc:"Desarrollo y manejo básico de bases de datos relacionales usando MySQL en entorno académico.",tech:"MySQL,SQL"},
    {title:"Aplicaciones en Node.js",year:"2024–2025",desc:"Prácticas y desarrollo de aplicaciones básicas del lado del servidor utilizando Node.js.",tech:"Node.js,JavaScript"}
  ],
  edu: [
    {institution:"SENA",degree:"Técnico en Programación de Aplicaciones y Servicios para la Nube",status:"En formación",icon:"☁️"},
    {institution:"I.E.R El Cerro",degree:"Bachiller Académico — Grado 11°",status:"En curso",icon:"🎓"}
  ],
  certs: {level:"Niv. 2", max:13, note:"Objetivo: completar la ruta formativa hasta Nivel 13"},
  contact: {
    phone:"321 840 8527",
    email:"jotaborja333@gmail.com",
    github:"github.com/___________",
    location:"Carepa, Antioquia",
    langs:"Español: Nativo | Inglés: Básico"
  }
};

// =============================================
// STORAGE
// =============================================
function loadData() {
  try {
    const saved = localStorage.getItem('jrb_portfolio');
    return saved ? JSON.parse(saved) : JSON.parse(JSON.stringify(DEFAULTS));
  } catch(e) { return JSON.parse(JSON.stringify(DEFAULTS)); }
}
function saveData(data) {
  localStorage.setItem('jrb_portfolio', JSON.stringify(data));
}
let DATA = loadData();

// =============================================
// RENDER PUBLIC PAGE
// =============================================
function renderPage() {
  // hero
  document.getElementById('d-tag').textContent = DATA.tag || DEFAULTS.tag;
  const nameParts = (DATA.name || '').split(' ');
  let nameHTML = nameParts[0] + ' ';
  if(nameParts.length > 1) nameHTML += `<span class="accent">${nameParts.slice(1,nameParts.length-1).join(' ')}</span> ${nameParts[nameParts.length-1]}`;
  document.getElementById('d-name').innerHTML = nameHTML || DATA.name;
  document.getElementById('d-title').textContent = DATA.title || '';
  document.getElementById('d-desc').textContent = DATA.desc || '';

  // skills
  const sg = document.getElementById('d-skills-grid');
  sg.innerHTML = (DATA.skills||[]).map(s=>
    `<div class="skill-card"><span class="skill-icon">${s.icon||'🔧'}</span><span class="skill-name">${s.name}</span></div>`
  ).join('');
  const st = document.getElementById('d-soft-tags');
  st.innerHTML = (DATA.soft||[]).map(s=>`<span class="tag">${s}</span>`).join('');

  // projects
  const pg = document.getElementById('d-projects-grid');
  pg.innerHTML = (DATA.projects||[]).map(p=>
    `<div class="project-card">
      <div class="project-year">${p.year||''}</div>
      <div class="project-title">${p.title||''}</div>
      <div class="project-desc">${p.desc||''}</div>
      <div class="project-tech">${(p.tech||'').split(',').map(t=>`<span class="tech-badge">${t.trim()}</span>`).join('')}</div>
    </div>`
  ).join('');

  // education
  const eg = document.getElementById('d-edu-grid');
  eg.innerHTML = (DATA.edu||[]).map(e=>
    `<div class="edu-card">
      <div class="edu-icon">${e.icon||'🎓'}</div>
      <div>
        <p class="edu-institution">${e.institution||''}</p>
        <p class="edu-degree">${e.degree||''}</p>
        <span class="edu-status active">${e.status||''}</span>
      </div>
    </div>`
  ).join('');

  // certs
  const c = DATA.certs || DEFAULTS.certs;
  const curNum = parseInt((c.level||'').replace(/\D/g,''))||2;
  const maxNum = parseInt(c.max)||13;
  const pct = Math.round((curNum/maxNum)*100);
  document.getElementById('d-cert-level').textContent = c.level||'Niv. 2';
  document.getElementById('d-cert-progress-label').textContent = `Progreso en ruta (Niv ${curNum} / ${maxNum})`;
  document.getElementById('d-cert-pct').textContent = pct + '%';
  document.getElementById('d-cert-bar').style.width = pct + '%';
  document.getElementById('d-cert-note').textContent = c.note||'';

  // contact
  const ct = DATA.contact || DEFAULTS.contact;
  const cg = document.getElementById('d-contact-grid');
  cg.innerHTML = `
    <div class="contact-item"><div class="contact-icon">📞</div><div><div class="contact-label">TELÉFONO</div><div class="contact-val">${ct.phone||''}</div></div></div>
    <div class="contact-item"><div class="contact-icon">✉️</div><div><div class="contact-label">EMAIL</div><div class="contact-val"><a href="mailto:${ct.email||''}">${ct.email||''}</a></div></div></div>
    <div class="contact-item"><div class="contact-icon">💻</div><div><div class="contact-label">GITHUB</div><div class="contact-val"><a href="https://${(ct.github||'').replace(/^https?:\/\//,'')}" target="_blank">${ct.github||''}</a></div></div></div>
    <div class="contact-item"><div class="contact-icon">📍</div><div><div class="contact-label">UBICACIÓN</div><div class="contact-val">${ct.location||''}</div></div></div>
    ${ct.langs ? `<div class="contact-item" style="grid-column:1/-1"><div class="contact-icon">🌐</div><div><div class="contact-label">IDIOMAS</div><div class="contact-val">${ct.langs}</div></div></div>` : ''}
  `;

  // footer
  document.getElementById('d-footer-name').textContent = DATA.name||'';
  document.getElementById('d-footer-year').textContent = new Date().getFullYear();
}

// =============================================
// LOGIN
// =============================================
const CREDS = {user:'1040366798', pass:'MiDIOSesAmor'};

function openLogin() {
  document.getElementById('loginModal').classList.add('open');
  document.getElementById('loginErr').style.display='none';
  document.getElementById('loginUser').value='';
  document.getElementById('loginPass').value='';
  setTimeout(()=>document.getElementById('loginUser').focus(),100);
}
function closeLogin() {
  document.getElementById('loginModal').classList.remove('open');
}
function doLogin() {
  const u = document.getElementById('loginUser').value.trim();
  const p = document.getElementById('loginPass').value;
  if(u === CREDS.user && p === CREDS.pass) {
    closeLogin();
    openAdmin();
  } else {
    document.getElementById('loginErr').style.display='block';
  }
}
document.getElementById('loginPass').addEventListener('keydown', e => { if(e.key==='Enter') doLogin(); });

// =============================================
// ADMIN PANEL
// =============================================
function openAdmin() {
  document.getElementById('adminPanel').classList.add('open');
  populateAdmin();
}
function doLogout() {
  document.getElementById('adminPanel').classList.remove('open');
}

function populateAdmin() {
  document.getElementById('a-name').value = DATA.name||'';
  document.getElementById('a-title').value = DATA.title||'';
  document.getElementById('a-desc').value = DATA.desc||'';

  document.getElementById('a-skills').value = (DATA.skills||[]).map(s=>`${s.name},${s.icon||''}`).join('\n');
  document.getElementById('a-soft').value = (DATA.soft||[]).join(', ');

  renderProjectEditors();
  renderEduEditors();

  const c = DATA.certs||DEFAULTS.certs;
  document.getElementById('a-cert-level').value = c.level||'';
  document.getElementById('a-cert-max').value = c.max||13;
  document.getElementById('a-cert-note').value = c.note||'';

  const ct = DATA.contact||DEFAULTS.contact;
  document.getElementById('a-phone').value = ct.phone||'';
  document.getElementById('a-email').value = ct.email||'';
  document.getElementById('a-github').value = ct.github||'';
  document.getElementById('a-location').value = ct.location||'';
  document.getElementById('a-langs').value = ct.langs||'';
}

// --- Projects Editor ---
function renderProjectEditors() {
  const container = document.getElementById('a-projects-list');
  container.innerHTML = (DATA.projects||[]).map((p,i)=>`
    <div class="project-editor" id="pe-${i}">
      <div class="project-editor-title">// Proyecto ${i+1} <button class="btn-remove" onclick="removeProject(${i})">✕ Eliminar</button></div>
      <div class="form-row">
        <div class="form-group"><label>TÍTULO</label><input type="text" id="pt-${i}" value="${escHtml(p.title||'')}"></div>
        <div class="form-group"><label>AÑO/PERÍODO</label><input type="text" id="py-${i}" value="${escHtml(p.year||'')}"></div>
      </div>
      <div class="form-group"><label>DESCRIPCIÓN</label><textarea id="pd-${i}" rows="3">${escHtml(p.desc||'')}</textarea></div>
      <div class="form-group"><label>TECNOLOGÍAS (separadas por coma)</label><input type="text" id="ptech-${i}" value="${escHtml(p.tech||'')}"></div>
    </div>
  `).join('');
}
function addProject() {
  DATA.projects = DATA.projects||[];
  DATA.projects.push({title:'Nuevo Proyecto',year:'2025',desc:'',tech:''});
  renderProjectEditors();
}
function removeProject(i) {
  DATA.projects.splice(i,1);
  renderProjectEditors();
}

// --- Education Editor ---
function renderEduEditors() {
  const container = document.getElementById('a-edu-list');
  container.innerHTML = (DATA.edu||[]).map((e,i)=>`
    <div class="project-editor" id="ee-${i}">
      <div class="project-editor-title">// Educación ${i+1} <button class="btn-remove" onclick="removeEdu(${i})">✕ Eliminar</button></div>
      <div class="form-row">
        <div class="form-group"><label>INSTITUCIÓN</label><input type="text" id="ei-${i}" value="${escHtml(e.institution||'')}"></div>
        <div class="form-group"><label>ÍCONO (emoji)</label><input type="text" id="eic-${i}" value="${e.icon||'🎓'}"></div>
      </div>
      <div class="form-group"><label>TÍTULO / PROGRAMA</label><input type="text" id="ed-${i}" value="${escHtml(e.degree||'')}"></div>
      <div class="form-group"><label>ESTADO</label><input type="text" id="es-${i}" value="${escHtml(e.status||'')}"></div>
    </div>
  `).join('');
}
function addEdu() {
  DATA.edu = DATA.edu||[];
  DATA.edu.push({institution:'',degree:'',status:'En formación',icon:'🎓'});
  renderEduEditors();
}
function removeEdu(i) {
  DATA.edu.splice(i,1);
  renderEduEditors();
}

// --- Save functions ---
function showConfirm(id) {
  const el = document.getElementById(id);
  el.style.display='inline';
  setTimeout(()=>{el.style.display='none';},2500);
}
function saveProfile() {
  DATA.name = document.getElementById('a-name').value.trim();
  DATA.title = document.getElementById('a-title').value.trim();
  DATA.desc = document.getElementById('a-desc').value.trim();
  saveData(DATA); renderPage(); showConfirm('sc-profile');
}
function saveSkills() {
  const raw = document.getElementById('a-skills').value.trim();
  DATA.skills = raw.split('\n').filter(Boolean).map(line=>{
    const parts = line.split(',');
    return {name:(parts[0]||'').trim(), icon:(parts[1]||'🔧').trim()};
  });
  DATA.soft = document.getElementById('a-soft').value.split(',').map(s=>s.trim()).filter(Boolean);
  saveData(DATA); renderPage(); showConfirm('sc-skills');
}
function saveProjects() {
  DATA.projects = (DATA.projects||[]).map((_,i)=>({
    title: document.getElementById(`pt-${i}`)?.value||'',
    year: document.getElementById(`py-${i}`)?.value||'',
    desc: document.getElementById(`pd-${i}`)?.value||'',
    tech: document.getElementById(`ptech-${i}`)?.value||''
  }));
  saveData(DATA); renderPage(); showConfirm('sc-projects');
}
function saveEdu() {
  DATA.edu = (DATA.edu||[]).map((_,i)=>({
    institution: document.getElementById(`ei-${i}`)?.value||'',
    degree: document.getElementById(`ed-${i}`)?.value||'',
    status: document.getElementById(`es-${i}`)?.value||'',
    icon: document.getElementById(`eic-${i}`)?.value||'🎓'
  }));
  saveData(DATA); renderPage(); showConfirm('sc-edu');
}
function saveCerts() {
  DATA.certs = {
    level: document.getElementById('a-cert-level').value.trim(),
    max: parseInt(document.getElementById('a-cert-max').value)||13,
    note: document.getElementById('a-cert-note').value.trim()
  };
  saveData(DATA); renderPage(); showConfirm('sc-certs');
}
function saveContact() {
  DATA.contact = {
    phone: document.getElementById('a-phone').value.trim(),
    email: document.getElementById('a-email').value.trim(),
    github: document.getElementById('a-github').value.trim(),
    location: document.getElementById('a-location').value.trim(),
    langs: document.getElementById('a-langs').value.trim()
  };
  saveData(DATA); renderPage(); showConfirm('sc-contact');
}

function escHtml(s) {
  return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

// =============================================
// INIT
// =============================================
renderPage();
</script>
</body>
</html>
