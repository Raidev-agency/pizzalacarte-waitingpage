<script setup lang="ts">
// Page d'attente — Pizz'a La Carte
</script>

<template>
  <div class="waiting-page">
    <!-- Bandes drapeau italien en haut -->
    <div class="flag-stripe flag-stripe--top">
      <div class="flag-stripe__green"></div>
      <div class="flag-stripe__white"></div>
      <div class="flag-stripe__red"></div>
    </div>

    <!-- Décorations de fond -->
    <div class="bg-circle bg-circle--green"></div>
    <div class="bg-circle bg-circle--red"></div>

    <main class="content">
      <!-- Icône pizza animée -->
      <div class="pizza-wrap">
        <span class="pizza-icon">🍕</span>
      </div>

      <!-- Nom de la pizzeria -->
      <div class="logo-section">
        <h1 class="brand-name">Pizz'a La Carte</h1>
        <p class="brand-sub">Pizzeria Artisanale</p>
      </div>

      <!-- Séparateur décoratif -->
      <div class="ornament">
        <span>🌿</span>
        <div class="ornament__line"></div>
        <span>🍅</span>
        <div class="ornament__line"></div>
        <span>🌿</span>
      </div>

      <!-- Message principal -->
      <div class="message">
        <p class="message__lead">
          Nous vous préparons quelque chose de <em>délicieux</em> ici.
        </p>
        <p class="message__body">
          Votre pizzeria se dôte d'un nouveau site pour vous faire saliver devant notre carte.
          Des pizzas artisanales, des ingrédients frais sélectionnés avec soin,
          et toujours vos pizzaoilas preférées pour vous servir !
        </p>
      </div>

      <!-- Badge "Bientôt" -->
      <div class="badge">
        <span>✦</span>
        <span class="badge__text">Presto &nbsp;·&nbsp; Bientôt &nbsp;·&nbsp; Coming Soon</span>
        <span>✦</span>
      </div>
      <div class="badge">
        <span>✦</span>
        <span class="badge__text">Commandez au <a href="tel:+33769413580" class="phone-link">07.69.41.35.80</a></span>
        <span>✦</span>
      </div>
    </main>

    <!-- Bandes drapeau italien en bas -->
    <div class="flag-stripe flag-stripe--bottom">
      <div class="flag-stripe__green"></div>
      <div class="flag-stripe__white"></div>
      <div class="flag-stripe__red"></div>
    </div>
  </div>
</template>

<style>
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #app {
  height: 100%;
  width: 100%;
}

body {
  background-color: #FFFAF4;
  font-family: 'Lato', sans-serif;
  -webkit-font-smoothing: antialiased;
  overflow: hidden;
}
</style>

<style scoped>
/* ── Page wrapper ──────────────────────────────────── */
.waiting-page {
  height: 100dvh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  background: linear-gradient(160deg, #FFFAF4 0%, #FFF3E6 60%, #FFF8F0 100%);
  padding: 5rem 1.5rem;
}

/* ── Drapeau italien ──────────────────────────────── */
.flag-stripe {
  position: fixed;
  left: 0;
  right: 0;
  display: flex;
  height: 5px;
  z-index: 20;
}
.flag-stripe--top  { top: 0; }
.flag-stripe--bottom { bottom: 0; }

.flag-stripe__green { flex: 1; background-color: #009246; }
.flag-stripe__white { flex: 1; background-color: #f5f0e8; }
.flag-stripe__red   { flex: 1; background-color: #CE2B37; }

/* ── Cercles de fond ──────────────────────────────── */
.bg-circle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.06;
  pointer-events: none;
}
.bg-circle--green {
  width: 700px;
  height: 700px;
  background: #009246;
  top: -250px;
  left: -220px;
}
.bg-circle--red {
  width: 550px;
  height: 550px;
  background: #CE2B37;
  bottom: -200px;
  right: -180px;
}

/* ── Contenu principal ────────────────────────────── */
.content {
  position: relative;
  z-index: 1;
  text-align: center;
  max-width: 680px;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
}

/* ── Pizza icon ───────────────────────────────────── */
.pizza-wrap {
  line-height: 1;
}
.pizza-icon {
  font-size: 4.5rem;
  display: inline-block;
  animation: float 4s ease-in-out infinite;
  filter: drop-shadow(0 8px 16px rgba(206, 43, 55, 0.15));
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(-3deg); }
  50%       { transform: translateY(-12px) rotate(3deg); }
}

/* ── Logo / nom ───────────────────────────────────── */
.logo-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
}

.brand-name {
  font-family: 'Dancing Script', cursive;
  font-size: clamp(3rem, 8vw, 5rem);
  font-weight: 700;
  color: #2C1810;
  letter-spacing: 0.01em;
  line-height: 1.1;
  text-shadow: 0 2px 12px rgba(44, 24, 16, 0.08);
}

.brand-sub {
  font-family: 'Lato', sans-serif;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: #009246;
}

/* ── Ornement ─────────────────────────────────────── */
.ornament {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  font-size: 1.1rem;
  width: 100%;
  max-width: 280px;
}

.ornament__line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, #C8A882, transparent);
}

/* ── Message ──────────────────────────────────────── */
.message {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.message__title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(1.25rem, 3.5vw, 1.6rem);
  font-style: italic;
  font-weight: 400;
  color: #2C1810;
  line-height: 1.4;
}

.message__lead {
  font-family: 'Lato', sans-serif;
  font-size: 1.1rem;
  font-weight: 300;
  color: #CE2B37;
  letter-spacing: 0.04em;
}

.message__lead em {
  font-style: italic;
  font-weight: 400;
}

.message__body {
  font-family: 'Lato', sans-serif;
  font-size: 0.95rem;
  font-weight: 300;
  line-height: 1.9;
  color: #6B4C3B;
}

/* ── Badge "Bientôt" ──────────────────────────────── */
.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  border: 1px solid #D4B896;
  border-radius: 50px;
  padding: 0.65rem 1.8rem;
  color: #9B7A60;
  font-size: 0.75rem;
}

.badge__text {
  font-family: 'Lato', sans-serif;
  font-weight: 400;
  letter-spacing: 0.22em;
  text-transform: uppercase;
}

.phone-link {
  color: inherit;
  text-decoration: none;
  font-size: 1.1em;
  font-weight: 700;
}

/* ── Responsive ───────────────────────────────────── */
@media (max-width: 600px) {
  .waiting-page {
    padding: 4rem 1.25rem;
  }

  .content {
    gap: 1.25rem;
  }

  .pizza-icon {
    font-size: 3rem;
  }

  .brand-name {
    font-size: clamp(2.4rem, 12vw, 3.2rem);
  }

  .brand-sub {
    font-size: 0.65rem;
    letter-spacing: 0.25em;
  }

  .message__title {
    font-size: clamp(1rem, 4.5vw, 1.3rem);
  }

  .message__lead {
    font-size: 0.95rem;
  }

  .message__body {
    font-size: 0.85rem;
    line-height: 1.7;
  }

  .message__body br {
    display: none;
  }

  .badge {
    padding: 0.55rem 1.1rem;
    font-size: 0.65rem;
  }

  .badge__text {
    letter-spacing: 0.15em;
  }

  .ornament {
    max-width: 200px;
  }
}
</style>
