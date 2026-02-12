<script setup>
import { computed, ref, watch } from 'vue'

const supportedLanguages = ['pt', 'en', 'es']
const browserLanguage = (navigator.language || 'pt').toLowerCase()
const detectedLang = browserLanguage.startsWith('es')
  ? 'es'
  : browserLanguage.startsWith('en')
    ? 'en'
    : 'pt'
const savedLang = localStorage.getItem('portfolio_lang')

const lang = ref(supportedLanguages.includes(savedLang) ? savedLang : detectedLang)

watch(lang, (value) => {
  localStorage.setItem('portfolio_lang', value)
})

const savedTheme = localStorage.getItem('portfolio_theme')
const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches
const theme = ref(savedTheme === 'light' || savedTheme === 'dark' ? savedTheme : prefersDark ? 'dark' : 'light')

watch(
  theme,
  (value) => {
    document.documentElement.setAttribute('data-theme', value)
    localStorage.setItem('portfolio_theme', value)
  },
  { immediate: true }
)

function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
}

const dict = {
  pt: {
    role: 'Desenvolvedor',
    about: 'Sobre',
    skills: 'Habilidades',
    projects: 'Projetos',
    contact: 'Contato',
    lead: 'Programador ADVPL e desenvolvedor full stack com experiência em Protheus, Angular, PHP e integrações com APIs.',
    heroProjects: 'Ver projetos',
    heroCv: 'Baixar currículo',
    heroContact: 'Falar comigo',
    aboutTitle: 'Sobre',
    aboutText: 'Profissional com atuação em desenvolvimento e sustentação de sistemas corporativos, com foco em Protheus, integrações com APIs e aplicações web.',
    education: 'Formação',
    educationText: 'Análise e Desenvolvimento de Sistemas, Faculdade Camões (Jan/2020 - Jul/2022).',
    timeline: 'Experiência',
    highlights: 'Resultados',
    h1: 'Integrações corporativas entregues com foco em estabilidade de operação.',
    h2: 'Relatórios orientados à gestão para apoiar decisão e acompanhamento de indicadores.',
    h3: 'Suporte e evolução contínua em ambiente Protheus de missão crítica.',
    c1: 'Atual',
    c2: 'Anterior',
    c3: 'Anterior',
    s1: 'Integração com APIs REST',
    s2: 'Suporte e manutenção de sistemas corporativos',
    pTitle: 'Integrações Protheus com API de terceiros',
    p1: 'Painel para acompanhamento de indicadores de RH com foco em visualização de dados e apoio à tomada de decisão.',
    p2: 'Relatórios de faturamento com consolidação de informações e melhor leitura para operação e gestão.',
    p3: 'Desenvolvimento de integrações para troca de dados entre ERP e sistemas externos, com manutenção e evolução contínua.',
    demo: 'Demo',
    source: 'GitHub',
    whats: 'WhatsApp',
    email: 'E-mail',
    rate: 'Valor/hora',
    whatsMessage: 'Olá Michel, tudo bem?',
    mailSubject: 'Contato pelo portfólio',
    mailBody: 'Olá Michel, tudo bem?',
    themeToLight: 'Modo claro',
    themeToDark: 'Modo escuro'
  },
  en: {
    role: 'Developer',
    about: 'About',
    skills: 'Skills',
    projects: 'Projects',
    contact: 'Contact',
    lead: 'ADVPL programmer and full stack developer with experience in Protheus, Angular, PHP and API integrations.',
    heroProjects: 'View projects',
    heroCv: 'Download resume',
    heroContact: 'Contact me',
    aboutTitle: 'About',
    aboutText: 'Professional focused on development and maintenance of enterprise systems, with emphasis on Protheus, API integrations and web applications.',
    education: 'Education',
    educationText: 'Systems Analysis and Development, Camoes College (Jan/2020 - Jul/2022).',
    timeline: 'Experience',
    highlights: 'Highlights',
    h1: 'Enterprise integrations delivered with strong operational stability.',
    h2: 'Management-oriented reports to support decisions and KPI tracking.',
    h3: 'Continuous support and evolution in mission-critical Protheus environments.',
    c1: 'Current',
    c2: 'Previous',
    c3: 'Previous',
    s1: 'REST API Integration',
    s2: 'Support and maintenance of enterprise systems',
    pTitle: 'Protheus Integrations with Third-Party APIs',
    p1: 'HR dashboard for KPI monitoring with focus on data visualization and decision support.',
    p2: 'Billing reports with consolidated information and improved readability for operations and management.',
    p3: 'Integration development for data exchange between ERP and external systems, with ongoing maintenance and improvements.',
    demo: 'Demo',
    source: 'GitHub',
    whats: 'WhatsApp',
    email: 'E-mail',
    rate: 'Hourly rate',
    whatsMessage: 'Hi Michel, how are you?',
    mailSubject: 'Contact from portfolio',
    mailBody: 'Hi Michel, how are you?',
    themeToLight: 'Light mode',
    themeToDark: 'Dark mode'
  },
  es: {
    role: 'Desarrollador',
    about: 'Sobre mí',
    skills: 'Habilidades',
    projects: 'Proyectos',
    contact: 'Contacto',
    lead: 'Programador ADVPL y desarrollador full stack con experiencia en Protheus, Angular, PHP e integraciones con APIs.',
    heroProjects: 'Ver proyectos',
    heroCv: 'Descargar CV',
    heroContact: 'Hablar conmigo',
    aboutTitle: 'Sobre mí',
    aboutText: 'Profesional enfocado en desarrollo y mantenimiento de sistemas corporativos, con foco en Protheus, integraciones con APIs y aplicaciones web.',
    education: 'Formación',
    educationText: 'Análisis y Desarrollo de Sistemas, Facultad Camões (Ene/2020 - Jul/2022).',
    timeline: 'Experiencia',
    highlights: 'Resultados',
    h1: 'Integraciones corporativas entregadas con foco en estabilidad operativa.',
    h2: 'Reportes orientados a gestión para apoyar decisiones e indicadores.',
    h3: 'Soporte y evolución continua en ambientes críticos de Protheus.',
    c1: 'Actual',
    c2: 'Anterior',
    c3: 'Anterior',
    s1: 'Integración con APIs REST',
    s2: 'Soporte y mantenimiento de sistemas corporativos',
    pTitle: 'Integraciones Protheus con API de terceros',
    p1: 'Panel para seguimiento de indicadores de RRHH con enfoque en visualización de datos y apoyo a decisiones.',
    p2: 'Reportes de facturación con consolidación de información y mejor lectura para operación y gestión.',
    p3: 'Desarrollo de integraciones para intercambio de datos entre ERP y sistemas externos, con mantenimiento y evolución continua.',
    demo: 'Demo',
    source: 'GitHub',
    whats: 'WhatsApp',
    email: 'E-mail',
    rate: 'Valor/hora',
    whatsMessage: 'Hola Michel, ¿todo bien?',
    mailSubject: 'Contacto desde portafolio',
    mailBody: 'Hola Michel, ¿todo bien?',
    themeToLight: 'Modo claro',
    themeToDark: 'Modo oscuro'
  }
}

const t = computed(() => dict[lang.value])
const assetPath = (file) => `${import.meta.env.BASE_URL}${file}`
const themeLabel = computed(() => (theme.value === 'dark' ? t.value.themeToLight : t.value.themeToDark))

const cvLink = computed(() => {
  if (lang.value === 'en') return assetPath('cv/CV.Michel.en.pdf')
  if (lang.value === 'es') return assetPath('cv/CV.Michel.es.pdf')
  return assetPath('CV.Michel.pdf')
})

const whatsappLink = computed(() => `https://wa.me/5541984382660?text=${encodeURIComponent(t.value.whatsMessage)}`)
const emailLink = computed(
  () => `mailto:michelssalves@gmail.com?subject=${encodeURIComponent(t.value.mailSubject)}&body=${encodeURIComponent(t.value.mailBody)}`
)
</script>

<template>
  <header class="topbar">
    <a class="brand" href="#hero" aria-label="Início">
      <span class="brand-mark" aria-hidden="true">&lt;/&gt;</span>
      <span class="brand-text">
        <strong>Michel Alves</strong>
        <small>{{ t.role }}</small>
      </span>
    </a>
    <div class="topbar-actions">
      <nav aria-label="Navegação de seções">
        <a href="#sobre">{{ t.about }}</a>
        <a href="#skills">{{ t.skills }}</a>
        <a href="#projetos">{{ t.projects }}</a>
        <a href="#contato">{{ t.contact }}</a>
      </nav>
      <button
        class="theme-toggle"
        type="button"
        :title="themeLabel"
        :aria-label="themeLabel"
        :aria-pressed="theme === 'dark'"
        @click="toggleTheme"
      >
        <span class="theme-toggle-track" :class="{ dark: theme === 'dark' }">
          <span class="theme-toggle-thumb">
            {{ theme === 'dark' ? '🌙' : '💡' }}
          </span>
        </span>
      </button>
    </div>
  </header>

  <main>
    <section id="hero" class="section hero">
      <div class="hero-media">
        <picture>
          <source :srcset="assetPath('michel-profile.webp')" type="image/webp" />
          <img :src="assetPath('michel-profile.jpg')" alt="Foto de Michel" />
        </picture>
      </div>
      <div class="hero-content">
        <div class="lang-switch" aria-label="Selecionar idioma">
          <button
            type="button"
            :class="{ active: lang === 'pt' }"
            :aria-current="lang === 'pt' ? 'true' : null"
            aria-label="Português"
            @click="lang = 'pt'"
          >
            <img :src="assetPath('flags/br.svg')" alt="Português" />
          </button>
          <button
            type="button"
            :class="{ active: lang === 'en' }"
            :aria-current="lang === 'en' ? 'true' : null"
            aria-label="English"
            @click="lang = 'en'"
          >
            <img :src="assetPath('flags/us.svg')" alt="English" />
          </button>
          <button
            type="button"
            :class="{ active: lang === 'es' }"
            :aria-current="lang === 'es' ? 'true' : null"
            aria-label="Español"
            @click="lang = 'es'"
          >
            <img :src="assetPath('flags/es.svg')" alt="Español" />
          </button>
        </div>

        <h1>Michel Silas Scabia Alves</h1>
        <p class="lead">{{ t.lead }}</p>

        <div class="actions">
          <a class="cta primary" href="#projetos">{{ t.heroProjects }}</a>
          <a class="cta secondary" :href="cvLink" target="_blank" rel="noopener">{{ t.heroCv }}</a>
          <a class="cta ghost" href="#contato">{{ t.heroContact }}</a>
        </div>
      </div>
    </section>

    <section id="sobre" class="section">
      <h2>{{ t.aboutTitle }}</h2>
      <p>{{ t.aboutText }}</p>

      <h3>{{ t.education }}</h3>
      <p>{{ t.educationText }}</p>

      <h3>{{ t.timeline }}</h3>
      <div class="timeline">
        <article class="timeline-item">
          <header><strong>TCP</strong><span>{{ t.c1 }}</span></header>
          <p class="role">Programador ADVPL</p>
          <p>Integrações Protheus com APIs de terceiros, relatórios e manutenção corretiva/evolutiva.</p>
        </article>
        <article class="timeline-item">
          <header><strong>Construtora Elevação</strong><span>{{ t.c2 }}</span></header>
          <p class="role">Analista de Suporte Protheus</p>
          <p>Suporte ao usuário em processos fiscais e operacionais: emissão de nota, importação XML e rotinas de operação.</p>
        </article>
        <article class="timeline-item">
          <header><strong>RDP Petróleo</strong><span>{{ t.c3 }}</span></header>
          <p class="role">Programador PHP</p>
          <p>Desenvolvimento em PHP/JavaScript, manutenção de legado, suporte técnico e implantação TOTVS.</p>
        </article>
      </div>

      <h3>{{ t.highlights }}</h3>
      <ul class="results-list">
        <li>{{ t.h1 }}</li>
        <li>{{ t.h2 }}</li>
        <li>{{ t.h3 }}</li>
      </ul>
    </section>

    <section id="skills" class="section">
      <h2>{{ t.skills }}</h2>
      <ul class="skills-list">
        <li>ADVPL (Protheus/TOTVS)</li>
        <li>Angular</li>
        <li>JavaScript</li>
        <li>Vue.js</li>
        <li>PHP</li>
        <li>Laravel</li>
        <li>{{ t.s1 }}</li>
        <li>{{ t.s2 }}</li>
      </ul>
    </section>

    <section id="projetos" class="section">
      <h2>{{ t.projects }}</h2>
      <div class="grid">
        <article>
          <h3>Dashboard RH</h3>
          <p>{{ t.p1 }}</p>
          <span class="stack">Stack: Protheus + Angular</span>
          <div class="project-actions">
            <a class="project-link" href="https://michelssalves.github.io/poui-dashboard-rh/#/dashboard-rh" target="_blank" rel="noopener">{{ t.demo }}</a>
            <a class="project-link secondary" href="https://github.com/michelssalves/poui-dashboard-rh" target="_blank" rel="noopener">{{ t.source }}</a>
          </div>
        </article>
        <article>
          <h3>Invoice Report</h3>
          <p>{{ t.p2 }}</p>
          <span class="stack">Stack: Protheus + Angular</span>
          <div class="project-actions">
            <a class="project-link" href="https://michelssalves.github.io/poui-invoice-report/#/relatorio-rcap" target="_blank" rel="noopener">{{ t.demo }}</a>
            <a class="project-link secondary" href="https://github.com/michelssalves/poui-invoice-report" target="_blank" rel="noopener">{{ t.source }}</a>
          </div>
        </article>
        <article>
          <h3>{{ t.pTitle }}</h3>
          <p>{{ t.p3 }}</p>
          <span class="stack">Stack: ADVPL + APIs REST</span>
        </article>
      </div>
    </section>

    <section id="contato" class="section contato">
      <h2>{{ t.contact }}</h2>
      <p><strong>{{ t.whats }}:</strong> <a :href="whatsappLink" target="_blank" rel="noopener">(41) 98438-2660</a></p>
      <p><strong>{{ t.email }}:</strong> <a :href="emailLink">michelssalves@gmail.com</a></p>
      <p><strong>LinkedIn:</strong> <a href="https://linkedin.com/in/michel-alves-05a41813b" target="_blank" rel="noopener">linkedin.com/in/michel-alves-05a41813b</a></p>
      <p><strong>GitHub:</strong> <a href="https://github.com/michelssalves" target="_blank" rel="noopener">github.com/michelssalves</a></p>
      <p><strong>{{ t.rate }}:</strong> R$ 65,00</p>
    </section>
  </main>
</template>

<style>
:root {
  --ink: #e8eef8;
  --muted: #a3b3ca;
  --line: #2a3b54;
  --accent: #5aa9ff;
  --accent-2: #31c7a4;
  --accent-warm: #ff9e5a;
  --page-bg: #070d16;
  --section-bg: linear-gradient(165deg, rgba(16, 26, 40, 0.92), rgba(11, 19, 32, 0.94));
  --section-border: rgba(133, 164, 204, 0.2);
  --section-shadow: 0 20px 45px rgba(2, 8, 16, 0.5);
  --topbar-bg: rgba(12, 21, 34, 0.78);
  --topbar-border: rgba(133, 164, 204, 0.22);
  --topbar-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
  --main-gradient:
    radial-gradient(circle at 6% 0%, rgba(90, 169, 255, 0.2), transparent 34%),
    radial-gradient(circle at 100% 30%, rgba(49, 199, 164, 0.16), transparent 28%),
    linear-gradient(145deg, #070d16, #0b1522 45%, #101b2c);
}

:root[data-theme='light'] {
  --ink: #1b2f47;
  --muted: #516984;
  --line: #c9d7ea;
  --accent: #1a72c7;
  --accent-2: #228f70;
  --accent-warm: #d27b3f;
  --page-bg: #ebf1f8;
  --section-bg: linear-gradient(165deg, rgba(255, 255, 255, 0.95), rgba(242, 248, 255, 0.92));
  --section-border: rgba(21, 48, 77, 0.15);
  --section-shadow: 0 20px 45px rgba(11, 30, 56, 0.09);
  --topbar-bg: rgba(255, 255, 255, 0.82);
  --topbar-border: rgba(21, 48, 77, 0.15);
  --topbar-shadow: 0 10px 28px rgba(11, 30, 56, 0.12);
  --main-gradient:
    radial-gradient(circle at 6% 0%, rgba(26, 114, 199, 0.14), transparent 34%),
    radial-gradient(circle at 100% 30%, rgba(34, 143, 112, 0.14), transparent 28%),
    linear-gradient(145deg, #ebf1f8, #dfeaf7 45%, #edf3fb);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: var(--ink);
  background: var(--page-bg);
}

h1,
h2,
h3 {
  margin: 0;
  line-height: 1.2;
}

p {
  margin: 0;
}

main {
  min-height: 100vh;
  background: var(--main-gradient);
  padding: 106px 22px 48px;
  display: grid;
  gap: 22px;
}

.section {
  max-width: 1020px;
  margin: 0 auto;
  padding: 36px 30px;
  border: 1px solid var(--section-border);
  border-radius: 24px;
  background: var(--section-bg);
  box-shadow: var(--section-shadow);
  opacity: 0;
  transform: translateY(14px);
  animation: section-in 0.5s ease forwards;
}

.section:nth-of-type(1) { animation-delay: 0.02s; }
.section:nth-of-type(2) { animation-delay: 0.08s; }
.section:nth-of-type(3) { animation-delay: 0.14s; }
.section:nth-of-type(4) { animation-delay: 0.2s; }
.section:nth-of-type(5) { animation-delay: 0.26s; }

@keyframes section-in {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .section {
    opacity: 1;
    transform: none;
    animation: none;
  }
}

.topbar {
  position: fixed;
  inset: 14px 12px auto;
  z-index: 20;
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1020px;
  margin: 0 auto;
  padding: 10px 14px;
  border: 1px solid var(--topbar-border);
  border-radius: 16px;
  background: var(--topbar-bg);
  backdrop-filter: blur(8px);
  box-shadow: var(--topbar-shadow);
}

.topbar-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.topbar nav {
  display: flex;
  gap: 8px;
}

.topbar a {
  color: var(--muted);
  text-decoration: none;
  font-weight: 700;
  font-size: 0.92rem;
  padding: 8px 10px;
  border-radius: 10px;
}

.topbar a:hover {
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 16%, transparent);
}

.theme-toggle {
  border: 0;
  background: transparent;
  color: var(--muted);
  border-radius: 999px;
  padding: 0;
  cursor: pointer;
}

.theme-toggle-track {
  width: 58px;
  height: 32px;
  border-radius: 999px;
  border: 1px solid var(--line);
  background: color-mix(in srgb, var(--page-bg) 85%, transparent);
  display: flex;
  align-items: center;
  padding: 3px;
  transition: background 0.2s ease;
}

.theme-toggle-track.dark {
  background: color-mix(in srgb, var(--accent) 28%, var(--page-bg));
}

.theme-toggle-thumb {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #ffffff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.78rem;
  transform: translateX(0);
  transition: transform 0.2s ease;
}

.theme-toggle-track.dark .theme-toggle-thumb {
  transform: translateX(26px);
}

:root[data-theme='dark'] .theme-toggle-thumb {
  background: #e9f2ff;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 6px 8px;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 10px;
  background: linear-gradient(135deg, #2f8ef0, #24b896);
  color: #f8fbff;
  font-size: 0.9rem;
  font-weight: 800;
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.1;
}

.brand-text strong {
  color: var(--ink);
  font-size: 0.93rem;
}

.brand-text small {
  color: var(--muted);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.hero {
  display: grid;
  grid-template-columns: 290px 1fr;
  gap: 34px;
  align-items: center;
}

.hero-media img {
  width: 100%;
  max-width: 290px;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 24px;
  border: 1px solid color-mix(in srgb, var(--line) 70%, transparent);
}

.lang-switch {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  margin: 0 0 10px;
  padding: 10px 14px;
  border: 1px solid color-mix(in srgb, var(--line) 80%, transparent);
  border-radius: 12px;
  background: color-mix(in srgb, var(--page-bg) 85%, transparent);
}

.lang-switch button {
  appearance: none;
  border: 0;
  border-radius: 8px;
  background: transparent;
  padding: 2px;
  cursor: pointer;
}

.lang-switch button img {
  display: block;
  width: 28px;
  height: 18px;
  border-radius: 3px;
}

.lang-switch button.active {
  box-shadow: 0 0 0 2px color-mix(in srgb, var(--accent) 65%, transparent);
}

h1 {
  font-size: clamp(1.7rem, 3vw, 2.6rem);
  color: var(--ink);
}

.lead {
  color: var(--muted);
  margin: 14px 0 24px;
  max-width: 60ch;
  line-height: 1.75;
  font-size: 1.03rem;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.cta {
  display: inline-block;
  padding: 11px 16px;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 700;
  border: 1px solid transparent;
}

.cta.primary {
  background: linear-gradient(135deg, #2f8ef0, #4da7ff);
  color: #f8fbff;
}

.cta.secondary {
  background: color-mix(in srgb, var(--page-bg) 88%, transparent);
  color: var(--accent);
  border-color: var(--line);
}

.cta.ghost {
  background: transparent;
  color: var(--muted);
  border-color: var(--line);
}

h2 {
  font-size: clamp(1.5rem, 2vw, 2rem);
  margin-bottom: 14px;
  color: var(--ink);
}

h3 {
  margin-top: 24px;
  margin-bottom: 12px;
  color: var(--ink);
  display: inline-block;
  border-bottom: 2px solid color-mix(in srgb, var(--accent) 45%, transparent);
}

.section p {
  color: var(--muted);
  line-height: 1.75;
}

.timeline {
  margin-top: 6px;
  display: grid;
  gap: 12px;
}

.timeline-item {
  border: 1px solid color-mix(in srgb, var(--line) 80%, transparent);
  border-left: 4px solid var(--accent);
  border-radius: 12px;
  padding: 12px 14px;
  background: color-mix(in srgb, var(--page-bg) 82%, transparent);
}

.timeline-item header {
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

.timeline-item strong {
  color: var(--ink);
}

.timeline-item span {
  color: color-mix(in srgb, var(--muted) 85%, white);
  font-size: 0.82rem;
  font-weight: 700;
}

.role {
  color: var(--muted);
  margin-top: 6px;
  font-weight: 700;
}

.results-list {
  margin: 4px 0 0;
  padding-left: 18px;
  display: grid;
  gap: 8px;
  color: var(--muted);
}

.skills-list {
  list-style: none;
  padding: 0;
  margin: 18px 0 0;
  display: grid;
  gap: 12px;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
}

.skills-list li {
  padding: 12px 14px;
  border-radius: 12px;
  background: color-mix(in srgb, var(--page-bg) 84%, transparent);
  border: 1px solid color-mix(in srgb, var(--line) 80%, transparent);
  color: var(--ink);
  font-weight: 700;
}

.grid {
  margin-top: 14px;
  display: grid;
  gap: 14px;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
}

.grid article {
  display: flex;
  flex-direction: column;
  gap: 8px;
  border: 1px solid color-mix(in srgb, var(--line) 80%, transparent);
  border-radius: 14px;
  padding: 16px;
  background: color-mix(in srgb, var(--page-bg) 82%, transparent);
}

.grid h3 {
  margin: 0;
  border-bottom: 0;
}

.stack {
  display: inline-block;
  width: fit-content;
  margin-top: 4px;
  padding: 5px 10px;
  border-radius: 999px;
  background: color-mix(in srgb, var(--accent-2) 20%, transparent);
  color: color-mix(in srgb, var(--accent-2) 80%, white);
  font-size: 0.8rem;
  font-weight: 700;
}

.project-actions {
  margin-top: auto;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.project-link {
  display: inline-flex;
  align-items: center;
  color: #f8fbff;
  background: linear-gradient(135deg, #2f8ef0, #2978ca);
  text-decoration: none;
  font-weight: 700;
  font-size: 0.9rem;
  padding: 8px 12px;
  border-radius: 10px;
}

.project-link.secondary {
  background: transparent;
  border: 1px solid color-mix(in srgb, var(--line) 80%, transparent);
  color: var(--muted);
}

.contato p {
  margin: 12px 0;
  padding: 10px 12px;
  border: 1px solid color-mix(in srgb, var(--line) 80%, transparent);
  border-radius: 10px;
  background: color-mix(in srgb, var(--page-bg) 82%, transparent);
}

.contato a {
  color: var(--accent);
  text-decoration: none;
  font-weight: 700;
}

.contato a:hover {
  text-decoration: underline;
}

@media (max-width: 860px) {
  .hero {
    grid-template-columns: 1fr;
  }

  .hero-media img {
    max-width: 240px;
  }
}

@media (max-width: 760px) {
  .topbar {
    inset: 8px 8px auto;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    padding: 10px;
  }

  .topbar-actions {
    width: 100%;
    flex-direction: column;
    align-items: flex-start;
  }

  .topbar nav {
    flex-wrap: wrap;
  }

  .section {
    padding: 26px 18px;
    border-radius: 18px;
  }

  main {
    padding-top: 146px;
  }
}
</style>
