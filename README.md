<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" id="meta-desc" content="">
<title id="page-title"></title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;0,9..144,500;1,9..144,300;1,9..144,400&family=Geist:wght@300;400;500;600&display=swap" rel="stylesheet">

<!-- ============================================================
  CONFIG — Seul bloc à modifier pour chaque client
  ============================================================ -->
<script>
const C = {
  nom:           "Dupont Plomberie",
  metier:        "Artisan Plombier",
  ville:         "Nancy",
  departement:   "Meurthe-et-Moselle",
  slogan:        "Interventions rapides sur Nancy et sa banlieue.",
  description:   "Artisan plombier indépendant à Nancy. Dépannages en urgence, remplacement de chauffe-eau, débouchage, rénovation salle de bain. Certifié RGE Qualibat. Devis gratuit.",
  anneeCreation: 2007,

  tel:       "06 00 00 00 00",
  telHref:   "tel:+33600000000",
  email:     "contact@dupont-plomberie.fr",
  adresse:   "Nancy, Meurthe-et-Moselle (54)",
  horaires:  "Lun–Sam 8h–19h · Urgences 24h/24",

  /* Hero stats — 3 max */
  stats: [
    { valeur: "18 ans",  label: "d'expérience" },
    { valeur: "+600",    label: "chantiers réalisés" },
    { valeur: "24h/24",  label: "disponible" },
  ],

  /* Certifications — ticker + hero */
  certifs: [
    "Certifié RGE Qualibat",
    "Assurance décennale",
    "Devis gratuit & sans engagement",
    "Artisan indépendant",
  ],

  /* Services — entre 3 et 6 */
  services: [
    {
      tag:    "Urgence",
      titre:  "Dépannage & urgence",
      desc:   "Fuite, canalisation éclatée, chauffe-eau hors service — nous intervenons sous 1 heure à Nancy et sa banlieue, 7 jours sur 7.",
      detail: "1 h sur site · disponible 7j/7",
      photo:  "https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&w=800&q=80",
    },
    {
      tag:    "Installation",
      titre:  "Remplacement chauffe-eau",
      desc:   "Diagnostic complet, conseil sur le modèle adapté à votre logement et installation soignée — électrique, thermodynamique ou chaudière.",
      detail: "Intervention sous 48 h · toutes marques",
      photo:  "https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=800&q=80",
    },
    {
      tag:    "Curage",
      titre:  "Débouchage & curage",
      desc:   "Canalisations, WC, baignoire — matériel haute pression pour une élimination durable des bouchons. Intervention propre, sans démolition.",
      detail: "Résultat garanti · sans démolition",
      photo:  "https://images.unsplash.com/photo-1558618666-fcd25c85cd64?auto=format&fit=crop&w=800&q=80",
    },
    {
      tag:    "Rénovation",
      titre:  "Salle de bain & sanitaires",
      desc:   "Du simple joint qui fuit à la rénovation complète — pose de douche, baignoire, vasque, WC suspendu. Travail soigné, délais respectés.",
      detail: "Devis offert · toutes marques",
      photo:  "https://images.unsplash.com/photo-1552321554-5fefe8c9ef14?auto=format&fit=crop&w=800&q=80",
    },
  ],

  /* Process — 3 étapes */
  process: [
    { titre: "Premier contact",   desc: "Appelez-nous ou envoyez un message. Nous évaluons votre besoin et convenons d'un créneau d'intervention." },
    { titre: "Devis & diagnostic", desc: "Sur place, nous diagnostiquons le problème et vous soumettons un devis détaillé et transparent — sans surprise." },
    { titre: "Intervention",       desc: "Nous réalisons les travaux dans les règles de l'art. Le chantier est laissé propre à notre départ." },
  ],

  /* Avis */
  avis: [
    { prenom: "Marie-Claire", initiales: "MC", ville: "Nancy 3e",          texte: "Intervention le samedi matin pour une fuite importante. Réactif, soigneux, prix honnête. Je recommande sans hésitation." },
    { prenom: "Thomas",       initiales: "TB", ville: "Villeurbanne",       texte: "Chauffe-eau remplacé en 2 heures. Bon conseil sur le modèle, travail propre. Rien à redire." },
    { prenom: "Isabelle",     initiales: "IR", ville: "Nancy 7e",           texte: "Canalisation débouchée un dimanche. Ponctuel, efficace et très professionnel. Je garde précieusement le numéro." },
  ],
  noteGlobale: "4,9",
  nbAvis:      "183",

  /* Zone */
  zones: ["Nancy", "Vandœuvre-lès-Nancy", "Laxou", "Maxéville", "Essey-lès-Nancy", "Jarville-la-Malgrange", "Saint-Max", "Tomblaine", "Malzéville", "Pont-à-Mousson"],

  /* Couleurs */
  couleur:     "#1B3A4B",   /* bleu-nuit marine */
  couleurVive: "#C85A1E",   /* brique/rouille */
  couleurTxt:  "#0E1E29",
};
</script>

<style>
/* ── Tokens ──────────────────────────────────────────── */
:root {
  --brand:    #1B3A4B;
  --vivid:    #C85A1E;
  --ink:      #0E1E29;
  --ink-2:    #3E5060;
  --ink-3:    #7A8E9A;
  --bg:       #FAFAF8;
  --bg-2:     #F2F0EC;
  --white:    #FFFFFF;
  --line:     #E2DED8;
  --f-serif:  'Fraunces', Georgia, serif;
  --f-sans:   'Geist', system-ui, sans-serif;
  --ease:     cubic-bezier(.22,.68,0,1.2);
}

/* ── Reset ───────────────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; font-size: 16px; }
body { font-family: var(--f-sans); color: var(--ink); background: var(--bg); -webkit-font-smoothing: antialiased; line-height: 1.6; }
img  { display: block; max-width: 100%; }
a    { text-decoration: none; color: inherit; }
ul   { list-style: none; }

/* ── Utility ─────────────────────────────────────────── */
.wrap { max-width: 1100px; margin: 0 auto; padding: 0 28px; }
.overline {
  font-family: var(--f-sans); font-size: 11px; font-weight: 500;
  letter-spacing: .13em; text-transform: uppercase; color: var(--ink-3);
}
.section-label {
  display: flex; align-items: center; gap: 14px;
  font-size: 11px; font-weight: 500; letter-spacing: .12em;
  text-transform: uppercase; color: var(--ink-3);
  margin-bottom: 28px;
}
.section-label::before {
  content: ''; display: block; width: 32px; height: 1px;
  background: var(--vivid);
}
.display-heading {
  font-family: var(--f-serif); font-weight: 300;
  font-size: clamp(40px, 5.5vw, 72px); line-height: 1.05;
  letter-spacing: -.02em; color: var(--ink);
}
.display-heading em { font-style: italic; color: var(--ink-3); }
.section-heading {
  font-family: var(--f-serif); font-weight: 300;
  font-size: clamp(28px, 3.5vw, 48px); line-height: 1.1;
  letter-spacing: -.02em; color: var(--ink);
}
.section-heading em { font-style: italic; color: var(--ink-3); }
.body-text { font-size: 15px; color: var(--ink-2); line-height: 1.8; }

/* ── Buttons ─────────────────────────────────────────── */
.btn {
  display: inline-flex; align-items: center; gap: 8px;
  font-family: var(--f-sans); font-weight: 500; font-size: 14px;
  letter-spacing: .01em; border: none; cursor: pointer;
  border-radius: 4px; padding: 13px 24px;
  transition: background .16s, transform .14s, box-shadow .16s;
  white-space: nowrap;
}
.btn:active { transform: scale(.98); }
.btn-primary { background: var(--vivid); color: var(--white); }
.btn-primary:hover { filter: brightness(1.08); box-shadow: 0 4px 20px rgba(200,90,30,.3); }
.btn-ghost  { background: transparent; color: var(--ink); border: 1px solid var(--line); }
.btn-ghost:hover { border-color: var(--ink-2); }
.btn-ghost-white { background: transparent; color: var(--white); border: 1px solid rgba(255,255,255,.28); }
.btn-ghost-white:hover { background: rgba(255,255,255,.08); }
.btn-lg { padding: 16px 32px; font-size: 15px; }

/* ── Header ──────────────────────────────────────────── */
.header {
  position: fixed; top: 0; left: 0; right: 0; z-index: 300;
  height: 64px;
  background: rgba(11,25,36,.88);
  backdrop-filter: blur(16px) saturate(1.4);
  border-bottom: 1px solid rgba(255,255,255,.07);
  transition: background .3s;
}
.header.solid { background: rgba(11,25,36,.97); }
.header-inner {
  display: flex; align-items: center;
  justify-content: space-between; height: 64px;
}
.header-logo {
  font-family: var(--f-serif); font-size: 18px; font-weight: 400;
  color: var(--white); letter-spacing: -.01em;
  display: flex; align-items: center; gap: 10px;
}
.logo-mark {
  width: 28px; height: 28px; border-radius: 50%;
  background: var(--vivid); display: flex; align-items: center;
  justify-content: center; font-family: var(--f-sans);
  font-size: 12px; font-weight: 600; color: var(--white); flex-shrink: 0;
}
.header-nav { display: flex; align-items: center; gap: 0; }
.header-nav a {
  font-size: 13px; font-weight: 400; color: rgba(255,255,255,.55);
  padding: 6px 16px; border-radius: 4px; transition: color .14s;
}
.header-nav a:hover { color: var(--white); }
.header-tel {
  font-size: 15px; font-weight: 600; color: var(--white);
  letter-spacing: .01em; transition: color .14s;
}
.header-tel:hover { color: var(--vivid); }
.ham {
  display: none; flex-direction: column; gap: 5px;
  background: none; border: none; cursor: pointer; padding: 4px;
}
.ham span { display: block; width: 20px; height: 1.5px; background: rgba(255,255,255,.8); transition: all .2s; }

/* ── Mobile menu ─────────────────────────────────────── */
.mob {
  display: none; position: fixed; inset: 64px 0 0 0;
  background: var(--ink); z-index: 299;
  flex-direction: column; padding: 32px 28px; gap: 0;
}
.mob.open { display: flex; }
.mob a {
  font-size: 20px; font-weight: 400; color: rgba(255,255,255,.6);
  padding: 14px 0; border-bottom: 1px solid rgba(255,255,255,.06);
}
.mob a:hover { color: var(--white); }
.mob-tel { font-family: var(--f-serif); font-size: 26px; color: var(--white) !important; border: none !important; margin-top: 16px; }

/* ── Ticker ──────────────────────────────────────────── */
.ticker {
  background: var(--brand); overflow: hidden;
  border-bottom: 1px solid rgba(255,255,255,.07);
  height: 38px; display: flex; align-items: center;
}
.ticker-track {
  display: flex; gap: 0;
  animation: tick 28s linear infinite;
  white-space: nowrap;
}
.ticker-track:hover { animation-play-state: paused; }
.ticker-item {
  display: flex; align-items: center; gap: 10px;
  padding: 0 32px; font-size: 12px; font-weight: 500;
  color: rgba(255,255,255,.55); letter-spacing: .04em; flex-shrink: 0;
}
.ticker-sep { width: 3px; height: 3px; border-radius: 50%; background: var(--vivid); flex-shrink: 0; }
@keyframes tick { from { transform: translateX(0) } to { transform: translateX(-50%) } }

/* ── Hero ────────────────────────────────────────────── */
.hero {
  min-height: 100svh; display: flex; flex-direction: column;
  justify-content: flex-end; padding-top: 102px; /* header + ticker */
  background: var(--brand); position: relative; overflow: hidden;
}
/* Noise texture overlay */
.hero::before {
  content: ''; position: absolute; inset: 0; z-index: 0;
  opacity: .04;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  background-size: 200px 200px;
}
/* Gradient photo dim */
.hero-photo-wrap {
  position: absolute; inset: 0; z-index: 0;
}
.hero-photo-wrap img {
  width: 100%; height: 100%; object-fit: cover; opacity: .18;
}
/* placeholder bg when no image */
.hero-photo-placeholder {
  width: 100%; height: 100%;
  background: linear-gradient(135deg, rgba(255,255,255,.04) 0%, transparent 60%);
}
.hero-body {
  position: relative; z-index: 1;
  padding: 64px 0 72px;
}
.hero-grid {
  display: grid; grid-template-columns: 1fr 340px; gap: 64px; align-items: end;
}
.hero-grid > div:first-child {
  min-width: 0; /* prevent grid blowout */
  overflow: hidden;
}
.hero-tagline {
  display: flex; align-items: center; gap: 10px;
  font-size: 11px; font-weight: 500; color: rgba(255,255,255,.4);
  letter-spacing: .1em; text-transform: uppercase;
  margin-bottom: 24px;
  white-space: nowrap; overflow: hidden; max-width: 100%;
}
.hero-tagline-line {
  display: inline-block; width: 24px; min-width: 24px; height: 1px;
  background: var(--vivid); flex-shrink: 0;
}
.hero-tagline-text {
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
}
.hero-title { color: var(--white); margin-bottom: 20px; position: relative; z-index: 1; }
.hero-title em { font-style: italic; color: rgba(255,255,255,.42); }
.hero-sub {
  font-size: 17px; color: rgba(255,255,255,.5);
  line-height: 1.75; max-width: 500px; margin-bottom: 36px;
}
.hero-actions { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 64px; }
.hero-stats {
  display: flex; gap: 0;
  border-top: 1px solid rgba(255,255,255,.1); padding-top: 36px;
}
.hero-stat { flex: 1; }
.hero-stat + .hero-stat {
  border-left: 1px solid rgba(255,255,255,.08); padding-left: 28px;
}
.hero-stat-n {
  font-family: var(--f-serif); font-size: 34px; font-weight: 300;
  color: var(--white); line-height: 1; letter-spacing: -.02em;
}
.hero-stat-l { font-size: 12px; color: rgba(255,255,255,.35); margin-top: 5px; }

/* Hero right panel */
.hero-panel {
  background: rgba(255,255,255,.05);
  border: 1px solid rgba(255,255,255,.1);
  border-radius: 8px; padding: 28px; backdrop-filter: blur(10px);
}
.hero-panel-label {
  font-size: 10px; font-weight: 600; letter-spacing: .12em;
  text-transform: uppercase; color: rgba(255,255,255,.35);
  margin-bottom: 20px;
}
.hero-panel-row {
  display: flex; align-items: center; gap: 14px;
  padding: 12px 0;
  border-bottom: 1px solid rgba(255,255,255,.06);
}
.hero-panel-row:last-of-type { border-bottom: none; }
.hero-panel-check {
  width: 22px; height: 22px; border-radius: 50%;
  border: 1px solid rgba(255,255,255,.15);
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.hero-panel-check::after { content: ''; display: block; width: 6px; height: 6px; border-radius: 50%; background: var(--vivid); }
.hero-panel-text { font-size: 14px; color: rgba(255,255,255,.65); }
.hero-panel-cta { margin-top: 22px; }

/* ── Services ────────────────────────────────────────── */
.services-section { background: var(--bg); padding: 100px 0; }
.services-intro {
  display: grid; grid-template-columns: 1fr 1fr;
  gap: 48px; align-items: end; margin-bottom: 64px;
}
.services-sub { font-size: 15px; color: var(--ink-2); line-height: 1.75; max-width: 400px; }

.services-groups { display: flex; flex-direction: column; gap: 0; }
.srv-group-label {
  font-size: 11px; font-weight: 500; letter-spacing: .1em;
  text-transform: uppercase; color: var(--ink-3);
  padding: 20px 0 14px;
  border-top: 1px solid var(--line);
  display: flex; align-items: center; gap: 16px;
}
.srv-group-label-num { color: var(--vivid); }
.srv-cards { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1px; background: var(--line); margin-bottom: 1px; }
.srv-card {
  background: var(--white); overflow: hidden;
  transition: background .18s;
}
.srv-card:hover { background: var(--bg); }
.srv-card-img {
  width: 100%; aspect-ratio: 16/9; overflow: hidden;
}
.srv-card-img img { width: 100%; height: 100%; object-fit: cover; transition: transform .4s; }
.srv-card:hover .srv-card-img img { transform: scale(1.03); }
.srv-card-img-placeholder {
  width: 100%; height: 100%; background: var(--bg-2);
  display: flex; align-items: center; justify-content: center;
}
.srv-card-img-placeholder svg { width: 32px; height: 32px; stroke: var(--line); }
.srv-card-body { padding: 20px 24px 24px; }
.srv-card-tag {
  font-size: 10px; font-weight: 600; letter-spacing: .1em;
  text-transform: uppercase; color: var(--vivid); margin-bottom: 8px;
}
.srv-card-title { font-size: 17px; font-weight: 500; color: var(--ink); margin-bottom: 10px; letter-spacing: -.01em; }
.srv-card-desc  { font-size: 14px; color: var(--ink-2); line-height: 1.7; }
.srv-card-meta  { font-size: 12px; color: var(--ink-3); margin-top: 14px; display: flex; align-items: center; gap: 6px; }
.srv-card-meta::before { content: ''; display: block; width: 12px; height: 1px; background: var(--line); }

/* Intro CTA card */
.srv-intro-card {
  background: var(--brand); border-radius: 8px; padding: 32px;
  display: flex; flex-direction: column; gap: 16px;
}
.srv-intro-card-title { font-family: var(--f-serif); font-size: 22px; color: var(--white); font-weight: 300; }
.srv-intro-card-sub   { font-size: 14px; color: rgba(255,255,255,.5); }

/* ── Process ─────────────────────────────────────────── */
.process-section { background: var(--bg-2); padding: 100px 0; }
.process-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center;
  margin-top: 56px;
}
.process-steps { display: flex; flex-direction: column; gap: 0; }
.process-step {
  display: flex; gap: 24px; padding: 28px 0;
  border-bottom: 1px solid var(--line);
}
.process-step:last-child { border-bottom: none; }
.process-step-num {
  font-family: var(--f-serif); font-size: 13px; font-weight: 400;
  color: var(--vivid); flex-shrink: 0; width: 28px; padding-top: 2px;
}
.process-step-title { font-size: 16px; font-weight: 500; color: var(--ink); margin-bottom: 6px; }
.process-step-desc  { font-size: 14px; color: var(--ink-2); line-height: 1.7; }
.process-visual {
  background: var(--brand); border-radius: 12px;
  aspect-ratio: 4/5; overflow: hidden; position: relative;
  display: flex; align-items: center; justify-content: center;
}
.process-visual img { width: 100%; height: 100%; object-fit: cover; opacity: .5; }
.process-visual-overlay {
  position: absolute; inset: 0; display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: 8px; padding: 32px;
}
.process-visual-n {
  font-family: var(--f-serif); font-size: 80px; font-weight: 300;
  color: rgba(255,255,255,.12); line-height: 1; letter-spacing: -.04em;
}
.process-visual-label {
  font-size: 13px; color: rgba(255,255,255,.4); text-align: center; letter-spacing: .06em; text-transform: uppercase;
}

/* ── Reviews ─────────────────────────────────────────── */
.reviews-section { background: var(--bg); padding: 100px 0; }
.reviews-top {
  display: flex; align-items: flex-end; justify-content: space-between;
  margin-bottom: 56px; flex-wrap: wrap; gap: 24px;
}
.reviews-score-block { text-align: right; }
.score-big {
  font-family: var(--f-serif); font-size: 56px; font-weight: 300;
  color: var(--ink); line-height: 1; letter-spacing: -.03em;
}
.score-stars { color: #D4920A; font-size: 15px; letter-spacing: 3px; margin: 6px 0; }
.score-label { font-size: 13px; color: var(--ink-3); }
.reviews-grid {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px;
  background: var(--line); border: 1px solid var(--line); border-radius: 8px; overflow: hidden;
}
.review-card { background: var(--white); padding: 28px 24px; display: flex; flex-direction: column; }
.review-stars { color: #D4920A; font-size: 12px; letter-spacing: 2px; margin-bottom: 14px; }
.review-text {
  font-size: 14px; color: var(--ink-2); line-height: 1.8; flex: 1;
  margin-bottom: 20px; font-style: italic;
}
.review-author {
  display: flex; align-items: center; gap: 12px;
  border-top: 1px solid var(--line); padding-top: 16px;
}
.review-av {
  width: 34px; height: 34px; border-radius: 50%;
  background: var(--bg-2); border: 1px solid var(--line);
  font-size: 11px; font-weight: 600; color: var(--ink-2);
  display: flex; align-items: center; justify-content: center; flex-shrink: 0;
}
.review-name  { font-size: 13px; font-weight: 500; color: var(--ink); }
.review-ville { font-size: 12px; color: var(--ink-3); }

/* ── Zone ────────────────────────────────────────────── */
.zone-section { background: var(--bg-2); padding: 100px 0; }
.zone-inner { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: start; }
.zone-chips { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 32px; }
.chip {
  font-size: 13px; font-weight: 400; color: var(--ink-2);
  background: var(--white); border: 1px solid var(--line);
  border-radius: 100px; padding: 7px 16px;
  transition: border-color .14s, color .14s;
}
.chip:hover { border-color: var(--vivid); color: var(--vivid); }
.zone-cta-card {
  background: var(--white); border: 1px solid var(--line);
  border-radius: 8px; padding: 36px; margin-top: 8px;
}
.zone-cta-title { font-family: var(--f-serif); font-size: 26px; font-weight: 300; margin-bottom: 10px; }
.zone-cta-sub   { font-size: 14px; color: var(--ink-2); margin-bottom: 24px; line-height: 1.7; }

/* ── Contact ─────────────────────────────────────────── */
.contact-section { background: var(--brand); padding: 100px 0; }
.contact-grid { display: grid; grid-template-columns: 1fr 480px; gap: 80px; align-items: start; }
.contact-heading { color: var(--white); margin-bottom: 14px; }
.contact-sub { font-size: 16px; color: rgba(255,255,255,.5); line-height: 1.75; margin-bottom: 48px; }
.contact-info { display: flex; flex-direction: column; gap: 0; }
.contact-item {
  display: flex; gap: 20px; align-items: flex-start;
  padding: 18px 0; border-bottom: 1px solid rgba(255,255,255,.07);
}
.contact-item:last-child { border-bottom: none; }
.contact-item-label {
  font-size: 11px; font-weight: 500; letter-spacing: .1em;
  text-transform: uppercase; color: rgba(255,255,255,.3);
  width: 80px; flex-shrink: 0; padding-top: 1px;
}
.contact-item-val { font-size: 15px; font-weight: 400; color: rgba(255,255,255,.75); }
.contact-item-val a { color: rgba(255,255,255,.75); transition: color .14s; }
.contact-item-val a:hover { color: var(--white); }

/* Form */
.form-card {
  background: var(--white); border-radius: 8px; padding: 36px;
}
.form-title { font-family: var(--f-serif); font-size: 22px; font-weight: 300; color: var(--ink); margin-bottom: 28px; }
.fg { margin-bottom: 14px; }
.fl { display: block; font-size: 11px; font-weight: 500; letter-spacing: .08em; text-transform: uppercase; color: var(--ink-3); margin-bottom: 5px; }
.fi, .fs, .ft {
  width: 100%; padding: 11px 14px;
  background: var(--bg); border: 1px solid var(--line);
  border-radius: 4px; font-family: var(--f-sans); font-size: 14px;
  color: var(--ink); outline: none; transition: border-color .15s;
}
.fi:focus, .fs:focus, .ft:focus { border-color: var(--vivid); }
.ft { resize: vertical; min-height: 90px; }
.fg-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.form-note { font-size: 12px; color: var(--ink-3); text-align: center; margin-top: 10px; }

/* ── Footer ──────────────────────────────────────────── */
.footer { background: var(--ink); padding: 72px 0 28px; }
.footer-grid {
  display: grid; grid-template-columns: 2fr 1fr 1fr;
  gap: 64px; padding-bottom: 56px;
  border-bottom: 1px solid rgba(255,255,255,.06); margin-bottom: 28px;
}
.footer-name { font-family: var(--f-serif); font-size: 22px; color: var(--white); font-weight: 300; margin-bottom: 12px; }
.footer-desc { font-size: 13px; color: rgba(255,255,255,.33); line-height: 1.8; max-width: 280px; margin-bottom: 20px; }
.footer-tel  { font-size: 17px; font-weight: 500; color: var(--vivid); display: block; }
.footer-col-head { font-size: 10px; font-weight: 600; letter-spacing: .12em; text-transform: uppercase; color: rgba(255,255,255,.25); margin-bottom: 16px; }
.footer-links { display: flex; flex-direction: column; gap: 10px; }
.footer-links a { font-size: 14px; color: rgba(255,255,255,.45); transition: color .14s; }
.footer-links a:hover { color: var(--white); }
.footer-bottom { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
.footer-copy { font-size: 12px; color: rgba(255,255,255,.2); }
.footer-badge { font-size: 11px; font-weight: 500; letter-spacing: .06em; color: rgba(255,255,255,.25); }

/* ── Sticky mobile CTA ───────────────────────────────── */
.sticky-cta {
  display: none; position: fixed; bottom: 0; left: 0; right: 0; z-index: 290;
  background: var(--ink); border-top: 1px solid rgba(255,255,255,.08);
  padding: 12px 20px;
  flex-direction: row; gap: 10px;
}
.sticky-cta .btn { flex: 1; justify-content: center; }

/* ── Responsive ──────────────────────────────────────── */
@media (max-width: 960px) {
  .hero-grid       { grid-template-columns: 1fr; }
  .hero-panel      { display: none; }
  .services-intro  { grid-template-columns: 1fr; }
  .process-grid    { grid-template-columns: 1fr; }
  .process-visual  { display: none; }
  .zone-inner      { grid-template-columns: 1fr; }
  .contact-grid    { grid-template-columns: 1fr; }
  .footer-grid     { grid-template-columns: 1fr; gap: 36px; }
}
@media (max-width: 700px) {
  .header-nav    { display: none; }
  .header-tel    { display: none; }
  .ham           { display: flex; }
  .srv-cards     { grid-template-columns: 1fr; }
  .reviews-grid  { grid-template-columns: 1fr; }
  .reviews-top   { flex-direction: column; align-items: flex-start; }
  .reviews-score-block { text-align: left; }
  .sticky-cta    { display: flex; }
  body { padding-bottom: 68px; }
  .fg-2          { grid-template-columns: 1fr; }
  .hero-stats    { flex-wrap: wrap; }
  .hero-stat + .hero-stat { border-left: none; padding-left: 0; border-top: 1px solid rgba(255,255,255,.08); padding-top: 20px; }
  .hero-actions  { flex-direction: column; }
  .hero-actions .btn { width: 100%; justify-content: center; }
}
@media (max-width: 480px) {
  .wrap { padding: 0 18px; }
}
</style>
</head>

<body>

<!-- HEADER -->
<header class="header" id="header">
  <div class="wrap">
    <div class="header-inner">
      <a href="#" class="header-logo">
        <div class="logo-mark" id="logo-mark"></div>
        <span id="header-nom"></span>
      </a>
      <nav class="header-nav">
        <a href="#services">Services</a>
        <a href="#process">Comment ça marche</a>
        <a href="#avis">Avis clients</a>
        <a href="#contact">Contact</a>
      </nav>
      <a href="" class="header-tel" id="header-tel"></a>
      <button class="ham" id="ham" aria-label="Menu"><span></span><span></span><span></span></button>
    </div>
  </div>
</header>

<!-- MOBILE MENU -->
<div class="mob" id="mob">
  <a href="#services">Services</a>
  <a href="#process">Comment ça marche</a>
  <a href="#avis">Avis clients</a>
  <a href="#contact">Contact</a>
  <a href="" class="mob-tel" id="mob-tel"></a>
</div>

<!-- TICKER -->
<div class="ticker" style="margin-top:64px;">
  <div class="ticker-track" id="ticker-track"></div>
</div>

<!-- HERO -->
<section class="hero" id="hero">
  <div class="hero-photo-wrap"><div class="hero-photo-placeholder"></div></div>
  <div class="hero-body">
    <div class="wrap">
      <div class="hero-grid">
        <div>
          <div class="hero-tagline"><span class="hero-tagline-line"></span><span class="hero-tagline-text" id="hero-tagline-txt"></span></div>
          <h1 class="display-heading hero-title" id="hero-title"></h1>
          <p class="hero-sub" id="hero-sub"></p>
          <div class="hero-actions">
            <a href="" class="btn btn-primary btn-lg" id="hero-tel-btn"></a>
            <a href="#services" class="btn btn-ghost-white btn-lg">Nos services</a>
          </div>
          <div class="hero-stats" id="hero-stats"></div>
        </div>
        <div class="hero-panel">
          <div class="hero-panel-label">Nos engagements</div>
          <div id="hero-panel-rows"></div>
          <div class="hero-panel-cta">
            <a href="#contact" class="btn btn-primary" style="width:100%;justify-content:center;">Devis gratuit →</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services-section" id="services">
  <div class="wrap">
    <div class="services-intro">
      <div>
        <div class="section-label">Nos prestations</div>
        <h2 class="section-heading" id="srv-heading"></h2>
      </div>
      <div>
        <p class="services-sub" id="srv-sub"></p>
        <div class="srv-intro-card" style="margin-top:24px;">
          <div class="srv-intro-card-title">Un premier échange offert</div>
          <div class="srv-intro-card-sub">Évaluons ensemble votre besoin avant toute intervention.</div>
          <a href="#contact" class="btn btn-primary" style="margin-top:12px;align-self:flex-start;">Prendre contact →</a>
        </div>
      </div>
    </div>
    <div class="services-groups" id="services-groups"></div>
  </div>
</section>

<!-- PROCESS -->
<section class="process-section" id="process">
  <div class="wrap">
    <div class="section-label">Comment ça marche</div>
    <h2 class="section-heading" id="process-heading"></h2>
    <div class="process-grid">
      <div class="process-steps" id="process-steps"></div>
      <div class="process-visual">
        <div class="process-visual-overlay">
          <div class="process-visual-n" id="process-n"></div>
          <div class="process-visual-label">étapes simples</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- REVIEWS -->
<section class="reviews-section" id="avis">
  <div class="wrap">
    <div class="reviews-top">
      <div>
        <div class="section-label">Témoignages</div>
        <h2 class="section-heading">Ce que disent <em>nos clients</em></h2>
      </div>
      <div class="reviews-score-block">
        <div class="score-big" id="score-big"></div>
        <div class="score-stars">★★★★★</div>
        <div class="score-label" id="score-label"></div>
      </div>
    </div>
    <div class="reviews-grid" id="reviews-grid"></div>
  </div>
</section>

<!-- ZONE -->
<section class="zone-section" id="zone">
  <div class="wrap">
    <div class="zone-inner">
      <div>
        <div class="section-label">Zone d'intervention</div>
        <h2 class="section-heading" id="zone-heading"></h2>
        <p class="body-text" style="margin-top:14px" id="zone-sub"></p>
        <div class="zone-chips" id="zone-chips"></div>
      </div>
      <div class="zone-cta-card">
        <div class="zone-cta-title" id="zone-cta-title"></div>
        <p class="zone-cta-sub" id="zone-cta-sub"></p>
        <a href="" class="btn btn-primary btn-lg" id="zone-tel-btn"></a>
        <a href="#contact" class="btn btn-ghost" style="margin-top:10px;width:100%;justify-content:center;">Demander un devis écrit</a>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact-section" id="contact">
  <div class="wrap">
    <div class="contact-grid">
      <div>
        <div class="section-label" style="color:rgba(255,255,255,.3);">Nous contacter</div>
        <h2 class="section-heading contact-heading" id="contact-heading"></h2>
        <p class="contact-sub" id="contact-sub"></p>
        <div class="contact-info" id="contact-info"></div>
      </div>
      <div class="form-card">
        <div class="form-title">Demande de devis gratuit</div>
        <div class="fg-2">
          <div class="fg"><label class="fl">Prénom</label><input type="text" class="fi" placeholder="Jean"></div>
          <div class="fg"><label class="fl">Nom</label><input type="text" class="fi" placeholder="Dupont"></div>
        </div>
        <div class="fg"><label class="fl">Téléphone</label><input type="tel" class="fi" placeholder="06 00 00 00 00"></div>
        <div class="fg"><label class="fl">Prestation souhaitée</label>
          <select class="fs" id="form-select"><option value="">Choisir…</option></select>
        </div>
        <div class="fg"><label class="fl">Message (facultatif)</label><textarea class="ft" placeholder="Décrivez votre problème ou projet…"></textarea></div>
        <button class="btn btn-primary" style="width:100%;justify-content:center;padding:15px;font-size:15px;">Envoyer ma demande →</button>
        <p class="form-note" style="margin-top:10px;">Réponse sous 2 h · Devis gratuit · Sans engagement</p>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer class="footer">
  <div class="wrap">
    <div class="footer-grid">
      <div>
        <div class="footer-name" id="footer-name"></div>
        <p class="footer-desc" id="footer-desc"></p>
        <a href="" class="footer-tel" id="footer-tel"></a>
      </div>
      <div>
        <div class="footer-col-head">Navigation</div>
        <ul class="footer-links">
          <li><a href="#">Accueil</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#avis">Avis clients</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-col-head">Services</div>
        <ul class="footer-links" id="footer-srv"></ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span class="footer-copy" id="footer-copy"></span>
      <span class="footer-badge" id="footer-badge"></span>
    </div>
  </div>
</footer>

<!-- STICKY MOBILE CTA -->
<div class="sticky-cta">
  <a href="" class="btn btn-primary" id="sticky-tel"></a>
  <a href="#contact" class="btn btn-ghost-white">Devis gratuit</a>
</div>

<!-- INJECTION -->
<script>
(function () {
  /* ── Color tokens ─────────────────────────────────── */
  const r = document.documentElement.style;
  r.setProperty('--brand', C.couleur);
  r.setProperty('--vivid', C.couleurVive);
  r.setProperty('--ink',   C.couleurTxt);

  /* ── Helpers ──────────────────────────────────────── */
  const $ = (id) => document.getElementById(id);
  const set = (id, t) => { const e = $(id); if (e) e.textContent = t; };
  const setHtml = (id, h) => { const e = $(id); if (e) e.innerHTML = h; };
  const setHref = (id, h) => { const e = $(id); if (e) e.href = h; };

  /* ── Initials from name ───────────────────────────── */
  const initials = (name) => name.split(/\s+/).slice(0,2).map(w => w[0].toUpperCase()).join('');

  /* ── Header ───────────────────────────────────────── */
  set('header-nom', C.nom);
  set('logo-mark', initials(C.nom));
  set('header-tel', C.tel);
  setHref('header-tel', C.telHref);
  set('mob-tel', C.tel);
  setHref('mob-tel', C.telHref);

  /* Header scroll */
  window.addEventListener('scroll', () => {
    $('header').classList.toggle('solid', window.scrollY > 60);
  }, { passive: true });

  /* Ham */
  $('ham').addEventListener('click', () => {
    const m = $('mob');
    const open = m.classList.toggle('open');
    document.body.style.overflow = open ? 'hidden' : '';
  });
  $('mob').querySelectorAll('a').forEach(a =>
    a.addEventListener('click', () => {
      $('mob').classList.remove('open');
      document.body.style.overflow = '';
    })
  );

  /* ── Ticker ───────────────────────────────────────── */
  const tickItems = [...C.certifs, C.metier + ' · ' + C.ville, C.horaires];
  const tickHtml = tickItems.map(t =>
    `<div class="ticker-item"><div class="ticker-sep"></div>${t}</div>`
  ).join('');
  $('ticker-track').innerHTML = tickHtml + tickHtml; // duplicate for infinite

  /* ── Hero ─────────────────────────────────────────── */
  set('hero-tagline-txt', C.metier + ' · ' + C.ville + ' · ' + C.departement);
  $('hero-title').innerHTML = C.metier + ' à <em>' + C.ville + ',</em><br>disponible.';
  set('hero-sub', C.description);
  set('hero-tel-btn', 'Appeler — ' + C.tel);
  setHref('hero-tel-btn', C.telHref);

  $('hero-stats').innerHTML = C.stats.map((s, i) =>
    `<div class="hero-stat${i > 0 ? '' : ''}">
      <div class="hero-stat-n">${s.valeur}</div>
      <div class="hero-stat-l">${s.label}</div>
    </div>`
  ).join('');

  $('hero-panel-rows').innerHTML = C.certifs.map(c =>
    `<div class="hero-panel-row">
      <div class="hero-panel-check"></div>
      <span class="hero-panel-text">${c}</span>
    </div>`
  ).join('');

  /* ── Services ─────────────────────────────────────── */
  $('srv-heading').innerHTML = 'Nos prestations,<br><em>un seul interlocuteur.</em>';
  set('srv-sub', 'Chaque intervention est réalisée personnellement. Pas de sous-traitance, travail soigné et garanti.');

  const grpEl = $('services-groups');
  // Group into pairs
  for (let i = 0; i < C.services.length; i += 2) {
    const pair = C.services.slice(i, i + 2);
    const groupNum = String(Math.floor(i / 2) + 1).padStart(2, '0');
    grpEl.innerHTML += `
      <div class="srv-group-label">
        <span class="srv-group-label-num">${groupNum}</span>
        Prestation${pair.length > 1 ? 's' : ''}
      </div>
      <div class="srv-cards">
        ${pair.map(s => `
          <div class="srv-card">
            <div class="srv-card-img">
              ${s.photo
                ? `<img src="${s.photo}" alt="${s.titre}" loading="lazy">`
                : `<div class="srv-card-img-placeholder"><svg fill="none" stroke="currentColor" stroke-width="1" viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg></div>`
              }
            </div>
            <div class="srv-card-body">
              <div class="srv-card-tag">${s.tag}</div>
              <div class="srv-card-title">${s.titre}</div>
              <div class="srv-card-desc">${s.desc}</div>
              <div class="srv-card-meta">${s.detail}</div>
            </div>
          </div>`).join('')}
      </div>`;
  }

  /* Form select */
  C.services.forEach(s => {
    $('form-select').innerHTML += `<option value="${s.tag}">${s.titre}</option>`;
  });

  /* ── Process ──────────────────────────────────────── */
  $('process-heading').innerHTML = 'Un accompagnement<br><em>en ' + C.process.length + ' étapes.</em>';
  set('process-n', '0' + C.process.length);
  $('process-steps').innerHTML = C.process.map((p, i) =>
    `<div class="process-step">
      <div class="process-step-num">0${i + 1}</div>
      <div>
        <div class="process-step-title">${p.titre}</div>
        <div class="process-step-desc">${p.desc}</div>
      </div>
    </div>`
  ).join('');

  /* ── Reviews ──────────────────────────────────────── */
  set('score-big', C.noteGlobale);
  set('score-label', 'Basé sur ' + C.nbAvis + ' avis Google');
  $('reviews-grid').innerHTML = C.avis.map(a =>
    `<div class="review-card">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">« ${a.texte} »</p>
      <div class="review-author">
        <div class="review-av">${a.initiales}</div>
        <div>
          <div class="review-name">${a.prenom}</div>
          <div class="review-ville">${a.ville}</div>
        </div>
      </div>
    </div>`
  ).join('');

  /* ── Zone ─────────────────────────────────────────── */
  $('zone-heading').innerHTML = 'Intervention à <em>' + C.ville + '</em><br>et alentours';
  set('zone-sub', 'Artisan local, nous connaissons chaque secteur de la région et pouvons intervenir rapidement.');
  $('zone-chips').innerHTML = C.zones.map(z => `<span class="chip">${z}</span>`).join('');
  $('zone-cta-title').innerHTML = 'Une urgence à<br>' + C.ville + ' ?';
  set('zone-cta-sub', C.horaires);
  set('zone-tel-btn', C.tel);
  setHref('zone-tel-btn', C.telHref);

  /* ── Contact ──────────────────────────────────────── */
  $('contact-heading').innerHTML = 'Démarrons votre<br>projet ensemble';
  set('contact-sub', 'Un premier échange gratuit pour faire le point sur votre besoin et identifier la meilleure solution pour vous.');
  $('contact-info').innerHTML = [
    { label: 'Téléphone', val: `<a href="${C.telHref}">${C.tel}</a>` },
    { label: 'Email',     val: `<a href="mailto:${C.email}">${C.email}</a>` },
    { label: 'Zone',      val: C.adresse },
    { label: 'Horaires',  val: C.horaires },
  ].map(item => `
    <div class="contact-item">
      <div class="contact-item-label">${item.label}</div>
      <div class="contact-item-val">${item.val}</div>
    </div>`).join('');

  /* ── Footer ───────────────────────────────────────── */
  set('footer-name', C.nom);
  set('footer-desc', C.description);
  set('footer-tel', C.tel);
  setHref('footer-tel', C.telHref);
  $('footer-srv').innerHTML = C.services.map(s =>
    `<li><a href="#services">${s.titre}</a></li>`
  ).join('');
  $('footer-copy').textContent = '© ' + new Date().getFullYear() + ' ' + C.nom + ' — Tous droits réservés';
  set('footer-badge', C.certifs[0] || '');

  /* ── Sticky CTA ───────────────────────────────────── */
  set('sticky-tel', C.tel);
  setHref('sticky-tel', C.telHref);

  /* ── Page title & meta ────────────────────────────── */
  document.title = C.nom + ' — ' + C.metier + ' à ' + C.ville;
  document.getElementById('meta-desc').content = C.description;
})();
</script>
</body>
</html>
