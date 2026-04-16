<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mein Wiki</title>
  <style>
    :root {
      --bg: #f4f6f8;
      --surface: #ffffff;
      --surface-2: #eef2f5;
      --text: #1f2937;
      --muted: #6b7280;
      --accent: #2563eb;
      --accent-hover: #1d4ed8;
      --border: #dbe2ea;
      --shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
      --radius: 14px;
    }

    * { box-sizing: border-box; }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, var(--accent), #3b82f6);
      color: white;
      padding: 32px 20px;
      text-align: center;
      box-shadow: var(--shadow);
    }

    header h1 {
      margin: 0 0 8px;
      font-size: 2rem;
    }

    header p {
      margin: 0;
      opacity: 0.95;
    }

    .layout {
      display: grid;
      grid-template-columns: 260px 1fr;
      gap: 24px;
      max-width: 1200px;
      margin: 24px auto;
      padding: 0 20px 24px;
    }

    aside, main {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    aside {
      padding: 20px;
      height: fit-content;
      position: sticky;
      top: 20px;
    }

    aside h2 {
      margin-top: 0;
      font-size: 1.1rem;
    }

    nav a {
      display: block;
      text-decoration: none;
      color: var(--text);
      background: var(--surface-2);
      padding: 10px 12px;
      border-radius: 10px;
      margin-bottom: 10px;
      transition: 0.2s ease;
    }

    nav a:hover {
      background: var(--accent);
      color: white;
    }

    main {
      padding: 28px;
    }

    section + section {
      margin-top: 36px;
      padding-top: 24px;
      border-top: 1px solid var(--border);
    }

    h2 {
      margin-top: 0;
      color: var(--accent);
    }

    .info-box {
      background: #eff6ff;
      border-left: 4px solid var(--accent);
      padding: 14px 16px;
      border-radius: 10px;
      margin: 16px 0;
    }

    .tag-list {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 12px;
    }

    .tag {
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 0.9rem;
      color: var(--muted);
    }

    footer {
      text-align: center;
      color: var(--muted);
      padding: 0 20px 30px;
    }

    @media (max-width: 900px) {
      .layout {
        grid-template-columns: 1fr;
      }

      aside {
        position: static;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Mein simples Wiki</h1>
    <p>Eine einfache HTML-Vorlage mit eingebettetem CSS</p>
  </header>

  <div class="layout">
    <aside>
      <h2>Navigation</h2>
      <nav>
        <a href="#start">Start</a>
        <a href="#artikel">Artikel</a>
        <a href="#kategorien">Kategorien</a>
        <a href="#hinweise">Hinweise</a>
      </nav>
    </aside>

    <main>
      <section id="start">
        <h2>Start</h2>
        <p>Willkommen in deinem Wiki. Diese Vorlage ist bewusst schlicht gehalten und kann direkt als Grundlage für eigene Inhalte genutzt werden.</p>
        <div class="info-box">
          Tipp: Ersetze Überschriften, Texte und Links einfach durch deine eigenen Wiki-Inhalte.
        </div>
      </section>

      <section id="artikel">
        <h2>Beispielartikel</h2>
        <p>Hier könnte ein Wiki-Artikel stehen. Du kannst Abschnitte ergänzen, Bilder einfügen oder Tabellen hinzufügen, je nachdem wie dein Wiki aufgebaut sein soll.</p>
        <p>Ein simples Wiki lebt meist von klaren Überschriften, einer kleinen Navigation und gut lesbaren Textbereichen.</p>
      </section>

      <section id="kategorien">
        <h2>Kategorien</h2>
        <p>Beispiel für mögliche Themenbereiche:</p>
        <div class="tag-list">
          <span class="tag">Technik</span>
          <span class="tag">Schule</span>
          <span class="tag">Projekte</span>
          <span class="tag">Notizen</span>
        </div>
      </section>

      <section id="hinweise">
        <h2>Hinweise</h2>
        <p>Alles ist in einer einzigen HTML-Datei enthalten. Dadurch kannst du die Datei leicht kopieren, anpassen und direkt im Browser öffnen.</p>
      </section>
    </main>
  </div>

  <footer>
    Simple Wiki Vorlage – HTML + CSS in einer Datei
  </footer>
</body>
</html>