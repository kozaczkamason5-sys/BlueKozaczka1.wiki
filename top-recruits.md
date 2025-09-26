<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Class of 2026 Top Recruits — By Position</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>Class of 2026 — Top 10 Recruits by Position</h1>
    <p>Data source: 247Sports (update JSON in <code>data/recruits.json</code>).</p>
  </header>

  <main id="content">
    <div class="controls">
      <label for="positionSelect">Choose position:</label>
      <select id="positionSelect"></select>
    </div>

    <section id="listArea" aria-live="polite"></section>
  </main>

  <footer>
    <small>Maintain the data file <code>data/recruits.json</code> for updates. See README for instructions.</small>
  </footer>

  <script src="script.js"></script>
</body>
</html>
