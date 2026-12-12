<template>
  <div class="pf">
    <a class="skip" href="#contenido">Saltar al contenido</a>

    <header class="nav">
      <div class="wrap nav__inner">
        <a href="#inicio" class="nav__name">Fernando Arratia</a>
        <nav aria-label="Secciones">
          <a href="#experiencia">Experiencia</a>
          <a href="#stack">Stack</a>
          <a href="#contacto">Contacto</a>
        </nav>
      </div>
    </header>

    <main id="contenido">
      <!-- Hero -->
      <section id="inicio" class="wrap hero">
        <div class="hero__text">
          <h1 class="hero__name">Fernando<br>Arratia</h1>
          <p class="hero__lead">
            Desarrollador fullstack. Del lado del servidor trabajo sobre todo con
            Laravel y PostgreSQL; del lado del cliente, con Vue, React o Angular.
          </p>
          <p class="hero__body">
            Desde 2021 hice sistemas para organismos públicos y empresas de Argentina, Brasil,
            Chile, México y Perú. Tengo experiencia en facturación electrónica ante ARCA, firma
            digital de documentos e integración de pasarelas de pago.
          </p>
          <div class="hero__actions">
            <a class="btn btn--solid" href="mailto:danjel2014@gmail.com">Escribirme</a>
            <a class="btn btn--line" href="#experiencia">Ver experiencia</a>
          </div>
        </div>
        <HeroGraph />
      </section>

      <!-- Experiencia -->
      <section id="experiencia" class="wrap block">
        <div class="block__head">
          <h2>Experiencia</h2>
          <p>Ocho equipos desde abril de 2021, casi todos remotos.</p>
        </div>

        <ol class="ledger">
          <li v-for="job in visibleJobs" :key="job.company" class="ledger__row">
            <p class="ledger__date">{{ job.dates }}</p>
            <div>
              <h3 class="ledger__company">
                {{ job.company }}
                <span class="ledger__where">{{ job.where }}</span>
              </h3>
              <p class="ledger__role">{{ job.role }}</p>
              <p class="ledger__summary">{{ job.summary }}</p>
              <ul class="ledger__points">
                <li v-for="p in job.points" :key="p">{{ p }}</li>
              </ul>
              <p v-if="job.stack" class="ledger__stack">{{ job.stack }}</p>
            </div>
          </li>
        </ol>

        <button
          class="btn btn--line ledger__toggle"
          :aria-expanded="showAll"
          @click="showAll = !showAll"
        >
          {{ showAll ? 'Mostrar menos' : `Ver los ${olderCount} trabajos anteriores` }}
        </button>
      </section>

      <!-- Proyectos públicos -->
      <section id="proyectos" class="wrap block">
        <div class="block__head">
          <h2>Proyectos que se pueden visitar</h2>
          <p>Sitios en producción donde trabajé. El código es privado de cada cliente.</p>
        </div>
        <ul class="links">
          <li v-for="p in projects" :key="p.name">
            <a :href="p.url" target="_blank" rel="noopener">
              <span class="links__name">{{ p.name }}</span>
              <span class="links__what">{{ p.what }}</span>
            </a>
          </li>
        </ul>
      </section>

      <!-- Stack -->
      <section id="stack" class="wrap block">
        <div class="block__head">
          <h2>Stack</h2>
          <p>Lo que usé en proyectos reales.</p>
        </div>
        <dl class="stack">
          <div v-for="s in stack" :key="s.area" class="stack__row">
            <dt>{{ s.area }}</dt>
            <dd>{{ s.tools }}</dd>
            <dd class="stack__level">{{ s.level }}</dd>
          </div>
        </dl>
        <p class="stack__note">
          Inglés B1: leo documentación técnica sin problema, pero no trabajé en equipos de habla inglesa.
        </p>
      </section>

      <!-- Contacto -->
      <section id="contacto" class="wrap block contact">
        <h2>Contacto</h2>
        <p class="contact__text">
          Si tenés un proyecto o un puesto que encaje con esto, escribime.
        </p>
        <a class="contact__mail" href="mailto:danjel2014@gmail.com">danjel2014@gmail.com</a>
        <p class="contact__meta">Salta, Argentina. Analista de Sistemas, Instituto Superior del Milagro (2018–2021).</p>
      </section>
    </main>

    <footer class="wrap foot">
      <p>© {{ year }} Fernando Daniel Arratia</p>
      <a href="#inicio">Volver arriba</a>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, defineAsyncComponent } from 'vue'

// three.js va en un chunk aparte: el texto del hero carga primero
const HeroGraph = defineAsyncComponent(() => import('@/components/HeroGraph.vue'))

const year = new Date().getFullYear()
const showAll = ref(false)

const jobs = [
  {
    company: 'SGBR Sistemas',
    where: 'Brasil, remoto',
    role: 'Desarrollador backend',
    dates: 'ene 2026 – dic 2026',
    summary: 'API de facturación electrónica ante ARCA (ex AFIP), integrada al ERP SG Master.',
    points: [
      'Emisión de facturas y notas de crédito y débito, de a una o por lote, con obtención del CAE.',
      'Integración SOAP con WSAA (certificado y firma CMS/PKCS#7), WSFEv1 y Padrón para consultar datos por CUIT.',
      'Numeración según ambiente (homologación o producción), bloqueo de emisiones duplicadas por venta y auditoría de cada pedido.',
      'Capas con DTOs, servicios, repositorios y enums tipados, alineadas con la API SIFEN de Paraguay de la misma empresa. Documentación en español y portugués.',
    ],
    stack: 'PHP 8.5, Laravel 12, PostgreSQL, SOAP, Docker',
  },
  {
    company: 'UltraSoftGaming',
    where: 'Buenos Aires',
    role: 'Desarrollador fullstack, full time',
    dates: 'ene 2024 – may 2026',
    summary: 'Módulos de administración y de perfil de usuario para un casino online.',
    points: [
      'Administración: emails transaccionales editables, promociones, mensajes a usuarios y popups de anuncios.',
      'Perfil: estado de cuenta con bonos y rollover, métodos de pago, retiros, verificación de identidad y soporte en vivo.',
      'Login con Google y emails de registro y recuperación de cuenta con Resend.',
    ],
    stack: 'PHP 7, React, Resend',
  },
  {
    company: 'Megainnova',
    where: 'Chile, remoto',
    role: 'Desarrollador fullstack',
    dates: 'nov 2024 – 2025',
    summary: 'Módulos para un ERP de firma digital de documentos de SECHE (Perú).',
    points: [
      'Integración de la API de firma digital Rubrika en el flujo documental.',
      'Flujos de firma remota, presencial y temporal, respetando la arquitectura orientada a objetos que ya tenía la empresa.',
    ],
    stack: 'PHP 7.4, SQL Server',
  },
  {
    company: 'Sistemas Activos CL',
    where: 'Chile, remoto',
    role: 'Desarrollador frontend',
    dates: 'nov 2023 – 2024',
    summary: 'Desarrollo y mantenimiento de sistemas para organismos públicos chilenos.',
    points: [
      'ChileAtiende: módulo "Conectados" con Vue 3 y backoffice en Laravel.',
      'JUNJI: sistema nuevo con Angular 17 y Spring Boot, con SSO.',
      'Superintendencia de Autoexclusión: cambios de flujo y optimización de consultas en PostgreSQL.',
      'Apoyo a Víctimas y SUBDERE: módulo de expedientes y validaciones de formularios con PHP y SQL Server.',
    ],
    stack: 'Vue 3, Angular 17, Laravel 10, AdonisJS, Django, PostgreSQL',
  },
  {
    company: 'ZonaChamba',
    where: 'Salta',
    role: 'Desarrollador frontend, part time',
    dates: 'ene 2023 – dic 2025',
    summary: 'Pasé la app móvil (Android e iOS) a una versión web con la misma funcionalidad.',
    points: [
      'Elegimos Angular 17 por la cantidad de componentes y el volumen de datos.',
      'Integración con Supabase para autenticación y datos.',
    ],
    stack: 'Angular 17, Supabase',
  },
  {
    company: 'DiSaludClinic',
    where: 'México, remoto',
    role: 'Desarrollador frontend',
    dates: 'ene 2023 – ago 2023',
    summary: 'Dashboard de gestión clínica.',
    points: [
      'Migración de estilos a Tailwind y mejoras de usabilidad en React 18.',
      'Integración con Firebase y un backend en Express.',
    ],
    stack: 'React 18, Tailwind, Firebase, Express',
  },
  {
    company: 'MiClinicaMedica',
    where: 'Corrientes, remoto',
    role: 'Desarrollador frontend',
    dates: 'may 2021 – 2023',
    summary: 'Consulta y descarga de credenciales en PDF, y panel de administración.',
    points: [
      'Tareas automáticas con NestJS para reportes.',
      'Panel con roles y permisos y gráficos con Chart.js. Despliegues con Docker y GitLab.',
    ],
    stack: 'NestJS, Chart.js, Docker, GitLab',
  },
  {
    company: 'DGFTAM',
    where: 'Salta, presencial',
    role: 'Desarrollador frontend',
    dates: 'abr 2021 – jun 2023',
    summary: 'Funcionalidades del sistema de autogestión SIAC.',
    points: [
      'Roles y permisos con Spatie, paneles de usuario y de administrador.',
      'Pago de varias deudas en una sola operación con la pasarela MacroClick.',
    ],
    stack: 'Laravel, Vue 2, PostgreSQL, Oracle (API), Docker',
  },
]

const FIRST = 4
const olderCount = jobs.length - FIRST
const visibleJobs = computed(() => (showAll.value ? jobs : jobs.slice(0, FIRST)))

const projects = [
  { name: 'ChileAtiende', what: 'Módulo "Conectados" en Vue 3 y Laravel', url: 'https://www.chileatiende.gob.cl/' },
  { name: 'JUNJI Postulaciones', what: 'Angular 17, Spring Boot y SSO', url: 'https://junji.cl/postulaciones/' },
  { name: 'SIAC, Rentas Salta', what: 'Pago múltiple con MacroClick', url: 'https://rentas.dgrmsalta.gov.ar/#/automotores/emision-boletas/multas' },
  { name: 'ZonaChamba', what: 'Versión web de la app, Angular y Supabase', url: 'https://zonachamba.com/' },
]

const stack = [
  { area: 'Backend', tools: 'Laravel 7 a 12, NestJS, AdonisJS, Spring Boot', level: '4+ años' },
  { area: 'Lenguajes', tools: 'PHP 7.4 a 8.5, JavaScript, TypeScript', level: '4+ años' },
  { area: 'Frontend', tools: 'Vue 2 y 3, React 18, Angular 17, Quasar, Tailwind', level: '3+ años' },
  { area: 'Bases de datos', tools: 'PostgreSQL, MySQL, SQL Server, Oracle (vía API)', level: '4+ años' },
  { area: 'Integraciones', tools: 'REST y SOAP, ARCA (WSAA, WSFEv1, Padrón), Rubrika, MacroClick, Resend, Google Auth, Supabase', level: '4+ años' },
  { area: 'Infraestructura', tools: 'Docker, Nginx, Certbot, Ubuntu, GitHub, GitLab', level: '3+ años' },
  { area: 'IA aplicada', tools: 'Claude, ChatGPT y DeepSeek para generar código y automatizar tareas', level: '2+ años' },
]

</script>

<style>
.pf {
  --paper: #edefea;
  --surface: #f7f8f5;
  --ink: #172033;
  --muted: #5a6372;
  --rule: #c8cdc4;
  --accent: #2c46b8;
  --ok: #1f7a4d;
  --code-bg: #172033;
  --code-ink: #dfe4ee;
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);

  background: var(--paper);
  color: var(--ink);
  font-family: 'Schibsted Grotesk', ui-sans-serif, system-ui, sans-serif;
  font-size: 1.0625rem;
  line-height: 1.6;
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
}
@media (prefers-color-scheme: dark) {
  .pf {
    --paper: #141a26;
    --surface: #1b2232;
    --ink: #e6e9ef;
    --muted: #9aa3b2;
    --rule: #2c3547;
    --accent: #8ea2ff;
    --ok: #5fcf98;
    --code-bg: #0e131d;
    --code-ink: #d6dceb;
  }
}

html { scroll-behavior: smooth; }
@media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }

.pf a { color: inherit; }
.pf :focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; border-radius: 2px; }

.wrap { max-width: 72rem; margin-inline: auto; padding-inline: 1.5rem; }

.skip {
  position: absolute; left: 1rem; top: -3rem;
  background: var(--ink); color: var(--paper) !important;
  padding: .5rem .75rem; z-index: 100;
}
.skip:focus { top: 1rem; }

/* Nav */
.nav {
  position: sticky; top: 0; z-index: 20;
  background: color-mix(in srgb, var(--paper) 88%, transparent);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--rule);
}
.nav__inner { display: flex; align-items: center; justify-content: space-between; height: 3.75rem; }
.nav__name { font-weight: 700; text-decoration: none; letter-spacing: -0.01em; }
.nav nav { display: flex; gap: 1.5rem; font-size: .95rem; }
.nav nav a { text-decoration: none; color: var(--muted); transition: color 150ms ease; }
.nav nav a:hover { color: var(--ink); }
@media (max-width: 30rem) { .nav nav { gap: 1rem; font-size: .875rem; } }

/* Hero */
.hero {
  display: grid; gap: 3rem;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
  align-items: center;
  padding-block: 5.5rem 6rem;
}
@media (max-width: 56rem) { .hero { grid-template-columns: 1fr; padding-block: 3.5rem 4rem; } }

.hero__name {
  font-size: clamp(3.5rem, 9vw, 7.25rem);
  font-weight: 800;
  line-height: .92;
  letter-spacing: -0.045em;
  margin: 0;
}
.hero__lead { font-size: 1.3rem; line-height: 1.45; margin: 2rem 0 0; max-width: 34ch; }
.hero__body { color: var(--muted); margin: 1rem 0 0; max-width: 52ch; }
.hero__actions { display: flex; flex-wrap: wrap; gap: .75rem; margin-top: 2rem; }

/* Buttons */
.btn {
  display: inline-flex; align-items: center; justify-content: center;
  font: inherit; font-size: .95rem; font-weight: 600;
  padding: .7rem 1.25rem; border-radius: 6px;
  text-decoration: none; cursor: pointer;
  transition: transform 140ms var(--ease-out), background-color 150ms ease, border-color 150ms ease;
}
.btn:active { transform: scale(0.97); }
.btn--solid { background: var(--ink); color: var(--paper) !important; border: 1px solid var(--ink); }
.btn--line { background: transparent; color: var(--ink); border: 1px solid var(--rule); }
@media (hover: hover) and (pointer: fine) {
  .btn--solid:hover { background: var(--accent); border-color: var(--accent); }
  .btn--line:hover { border-color: var(--ink); }
}

/* Sections */
.block { padding-block: 4.5rem; border-top: 1px solid var(--rule); }
.block__head { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: .5rem 2rem; margin-bottom: 2.5rem; }
.block h2 { font-size: clamp(1.75rem, 3.5vw, 2.4rem); font-weight: 700; letter-spacing: -0.025em; line-height: 1.1; margin: 0; }
.block__head p { color: var(--muted); margin: 0; max-width: 46ch; }

/* Ledger */
.ledger { list-style: none; margin: 0; padding: 0; }
.ledger__row {
  display: grid; grid-template-columns: 11rem minmax(0, 1fr); gap: 2rem;
  padding-block: 2rem; border-top: 1px solid var(--rule);
}
.ledger__row:first-child { border-top: 0; padding-top: 0; }
@media (max-width: 40rem) { .ledger__row { grid-template-columns: 1fr; gap: .35rem; } }
.ledger__date { margin: .2rem 0 0; color: var(--muted); font-size: .95rem; font-variant-numeric: tabular-nums; }
.ledger__company { margin: 0; font-size: 1.35rem; font-weight: 700; letter-spacing: -0.015em; line-height: 1.3; }
.ledger__where { font-weight: 400; color: var(--muted); font-size: 1rem; margin-left: .4rem; }
.ledger__role { margin: .1rem 0 0; color: var(--accent); font-weight: 600; font-size: .95rem; }
.ledger__summary { margin: .75rem 0 0; max-width: 62ch; }
.ledger__points { margin: .6rem 0 0; padding-left: 1.1rem; max-width: 68ch; color: var(--muted); }
.ledger__points li { margin-top: .3rem; }
.ledger__points li::marker { color: var(--rule); }
.ledger__stack { margin: .9rem 0 0; font-size: .9rem; color: var(--ink); }
.ledger__toggle { margin-top: 1rem; }

/* Links */
.links { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0 2.5rem; }
@media (max-width: 40rem) { .links { grid-template-columns: 1fr; } }
.links a {
  display: flex; flex-direction: column; gap: .15rem;
  padding: 1.1rem 0; border-bottom: 1px solid var(--rule); text-decoration: none;
}
.links__name { font-weight: 600; font-size: 1.15rem; text-decoration: underline; text-decoration-color: var(--rule); text-underline-offset: 4px; transition: text-decoration-color 150ms ease; }
.links__what { color: var(--muted); font-size: .95rem; }
@media (hover: hover) and (pointer: fine) {
  .links a:hover .links__name { text-decoration-color: var(--accent); }
}

/* Stack */
.stack { margin: 0; }
.stack__row {
  display: grid; grid-template-columns: 11rem minmax(0, 1fr) 6rem; gap: 2rem;
  padding-block: .95rem; border-top: 1px solid var(--rule);
}
.stack__row:last-child { border-bottom: 1px solid var(--rule); }
.stack dt { font-weight: 600; }
.stack dd { margin: 0; }
.stack__level { color: var(--muted); text-align: right; font-variant-numeric: tabular-nums; }
@media (max-width: 40rem) {
  .stack__row { grid-template-columns: 1fr auto; gap: .1rem 1rem; }
  .stack dd:not(.stack__level) { grid-column: 1 / -1; grid-row: 2; color: var(--muted); }
}
.stack__note { margin: 1.5rem 0 0; color: var(--muted); max-width: 70ch; }

/* Contact */
.contact__text { color: var(--muted); margin: 1rem 0 0; }
.contact__mail {
  display: inline-block; margin-top: 1.25rem;
  font-size: clamp(1.5rem, 5vw, 3rem); font-weight: 700; letter-spacing: -0.03em;
  text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 6px;
  text-decoration-color: var(--accent);
  overflow-wrap: anywhere;
}
.contact__meta { margin: 1.5rem 0 0; color: var(--muted); font-size: .95rem; }

/* Footer */
.foot {
  display: flex; justify-content: space-between; gap: 1rem;
  padding-block: 2rem 3rem; border-top: 1px solid var(--rule);
  color: var(--muted); font-size: .9rem;
}
.foot p { margin: 0; }
</style>
