<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Séance bilan 6 mois classes pilotes BYOD</title>

  <style>
    :root {
      --bg-main: #0f172a;
      --bg-secondary: #111827;
      --card: rgba(30, 41, 59, 0.92);
      --card-hover: rgba(51, 65, 85, 0.96);
      --border: rgba(148, 163, 184, 0.18);
      --text: #f8fafc;
      --muted: #cbd5e1;
      --accent: #38bdf8;
      --accent-soft: #22c55e;
      --shadow: 0 12px 30px rgba(0, 0, 0, 0.28);
      --radius: 18px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: "Segoe UI", Arial, Helvetica, sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at top left, rgba(56, 189, 248, 0.10), transparent 30%),
        radial-gradient(circle at bottom right, rgba(34, 197, 94, 0.08), transparent 28%),
        linear-gradient(135deg, var(--bg-main), var(--bg-secondary));
      min-height: 100vh;
      padding: 40px 18px;
    }

    .container {
      max-width: 980px;
      margin: 0 auto;
    }

    .hero {
      background: rgba(15, 23, 42, 0.55);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 34px 28px;
      box-shadow: var(--shadow);
      margin-bottom: 28px;
      backdrop-filter: blur(6px);
    }

    .badge {
      display: inline-block;
      padding: 8px 14px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.12);
      color: var(--accent);
      font-size: 0.92rem;
      font-weight: 600;
      border: 1px solid rgba(56, 189, 248, 0.20);
      margin-bottom: 16px;
    }

    h1 {
      margin: 0 0 10px;
      font-size: 2.1rem;
      line-height: 1.2;
      font-weight: 700;
    }

    .intro {
      margin: 0;
      color: var(--muted);
      font-size: 1.03rem;
      line-height: 1.7;
      max-width: 780px;
    }

    .section-title {
      margin: 0 0 18px;
      font-size: 1.15rem;
      color: var(--text);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .section-title::before {
      content: "";
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent), var(--accent-soft));
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.35);
    }

    .accordion {
      display: grid;
      gap: 14px;
    }

    .accordion-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      transition: transform 0.22s ease, background 0.22s ease, border-color 0.22s ease;
      backdrop-filter: blur(8px);
    }

    .accordion-item:hover {
      transform: translateY(-2px);
      background: var(--card-hover);
      border-color: rgba(56, 189, 248, 0.24);
    }

    .accordion-header {
      width: 100%;
      background: transparent;
      border: none;
      color: var(--text);
      cursor: pointer;
      padding: 20px 22px;
      text-align: left;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .accordion-title {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 1.05rem;
      font-weight: 600;
      line-height: 1.4;
    }

    .number {
      min-width: 34px;
      height: 34px;
      border-radius: 10px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: rgba(56, 189, 248, 0.14);
      color: var(--accent);
      font-size: 0.95rem;
      font-weight: 700;
      border: 1px solid rgba(56, 189, 248, 0.2);
    }

    .icon {
      font-size: 1.3rem;
      color: var(--accent-soft);
      transition: transform 0.25s ease;
      flex-shrink: 0;
    }

    .accordion-item.active .icon {
      transform: rotate(45deg);
    }

    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.32s ease;
    }

    .accordion-content-inner {
      padding: 0 22px 22px 22px;
      color: var(--muted);
      line-height: 1.75;
      font-size: 0.99rem;
      background: transparent;
    }

    .accordion-content ul {
      margin: 10px 0 0 0;
      padding-left: 22px;
      list-style-type: disc;
    }

    .accordion-content li {
      margin-bottom: 10px;
      background: transparent;
      padding: 0;
      border: none;
      box-shadow: none;
    }

    .accordion-content p {
      margin: 10px 0 0 0;
      background: transparent;
      padding: 0;
      border: none;
      box-shadow: none;
    }

    .highlight {
      color: var(--text);
      font-weight: 600;
    }

    .padlet-link {
      display: inline-block;
      margin-top: 12px;
      padding: 10px 14px;
      border-radius: 12px;
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.2);
      color: #bae6fd;
      text-decoration: none;
      font-weight: 600;
      transition: background 0.2s ease, transform 0.2s ease;
    }

    .padlet-link:hover {
      background: rgba(56, 189, 248, 0.18);
      transform: translateY(-1px);
    }

    .footer-note {
      margin-top: 18px;
      text-align: center;
      color: #94a3b8;
      font-size: 0.92rem;
    }

    @media (max-width: 700px) {
      body {
        padding: 22px 12px;
      }

      .hero {
        padding: 24px 18px;
        border-radius: 18px;
      }

      h1 {
        font-size: 1.6rem;
      }

      .accordion-header {
        padding: 16px 16px;
      }

      .accordion-content-inner {
        padding: 0 16px 18px 16px;
      }

      .accordion-title {
        font-size: 0.98rem;
      }

      .number {
        min-width: 30px;
        height: 30px;
        font-size: 0.9rem;
      }
    }
  </style>
</head>
<body>
  <div class="container">

    <section class="hero">
      <div class="badge">Présentation · classes pilotes</div>
      <h1>Séance bilan 6 mois classes pilotes BYOD</h1>
      <p class="intro">
        Cette page permet de structurer les échanges autour du bilan intermédiaire.
        Cliquer sur chaque point de l’ordre du jour pour afficher ou refermer les informations correspondantes.
      </p>
    </section>

    <h2 class="section-title">Ordre du jour</h2>

    <div class="accordion">

      <div class="accordion-item">
        <button class="accordion-header">
          <div class="accordion-title">
            <span class="number">1</span>
            <span>Equipement des salles</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="accordion-content-inner">
            <ul>
              <li><span class="highlight">Matériels info :</span> que vous manquent-ils ?</li>
              <li><span class="highlight">Recharge des machines élèves :</span> besoins, contraintes, solutions possibles.</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <button class="accordion-header">
          <div class="accordion-title">
            <span class="number">2</span>
            <span>Réseaux + wifi</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="accordion-content-inner">
            <ul>
              <li><span class="highlight">Connexion aux nouveaux réseaux :</span> hotspot et BYOD.</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <button class="accordion-header">
          <div class="accordion-title">
            <span class="number">3</span>
            <span>Equipement des élèves</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="accordion-content-inner">
            <ul>
              <li><span class="highlight">Difficultés rencontrées :</span> matériel, accès, compatibilité, autonomie.</li>
              <li><span class="highlight">Réseau BYOD :</span> sont-ils tous sur le réseau BYOD ?</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <button class="accordion-header">
          <div class="accordion-title">
            <span class="number">4</span>
            <span>Expériences séquences numériques</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="accordion-content-inner">
            <p>Partage d’expériences, retours de terrain et exemples de pratiques.</p>
            <a
              class="padlet-link"
              href="https://padlet.com/yannisbabey/classes-pilotes-211-212-r2w895eep6w4rddj"
              target="_blank"
              rel="noopener noreferrer"
            >
              Accéder au Padlet
            </a>
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <button class="accordion-header">
          <div class="accordion-title">
            <span class="number">5</span>
            <span>Divers</span>
          </div>
          <span class="icon">+</span>
        </button>
        <div class="accordion-content">
          <div class="accordion-content-inner">
            <p>Espace ouvert pour les remarques complémentaires, besoins particuliers, ajustements ou pistes pour la suite.</p>
          </div>
        </div>
      </div>

    </div>

    <p class="footer-note">
      Cliquer sur un bloc pour l’ouvrir ou le refermer.
    </p>
  </div>

  <script>
    const items = document.querySelectorAll(".accordion-item");

    items.forEach((item) => {
      const header = item.querySelector(".accordion-header");
      const content = item.querySelector(".accordion-content");

      header.addEventListener("click", () => {
        const isActive = item.classList.contains("active");

        item.classList.toggle("active");

        if (!isActive) {
          content.style.maxHeight = content.scrollHeight + "px";
        } else {
          content.style.maxHeight = null;
        }
      });
    });
  </script>
</body>
</html>
