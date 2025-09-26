/ (root of repo)
  ├ index.html
  ├ styles.css
  ├ script.js
  ├ data/
  │    ├ coaches.json
  │    └ recruits.json
  └ README.md
[
  {
    "name": "Nick Saban",
    "school": "Alabama",
    "email": "football@ua.edu",
    "phone": "(205) 348-3000",
    "office": "Box 870176, Tuscaloosa, AL 35487"
  },
  {
    "name": "Kirby Smart",
    "school": "Georgia",
    "email": "coachsmart@uga.edu",
    "phone": "(706) 542-8200",
    "office": "Athletics Dept, Athens, GA"
  },
  {
    "name": "Dabo Swinney",
    "school": "Clemson",
    "email": "coach@clemson.edu",
    "phone": "(864) 656-2226",
    "office": "Clemson, SC"
  }
  /* add 7 more coaches here */
]
{
  "EDGE": [
    {
      "rank": 1,
      "name": "Zion Elee",
      "height": "6-3.5 / 220",
      "rating": "98.60",
      "committed": "Maryland",
      "source": "https://en.wikipedia.org/wiki/Zion_Elee"
    },
    {
      "rank": 2,
      "name": "Tristian Givens",
      "height": "…",
      "rating": "...",
      "committed": "Texas A&M",
      "source": "https://www.statesman.com/…/tristian-givens-commits/…"
    }
    /* ranks 3 to 10 */
  ],
  "OL": [
    {
      "rank": 1,
      "name": "Jackson Cantwell",
      "height": "6-7.5 / 315",
      "rating": "98.55",
      "committed": "Miami (FL)",
      "source": "https://on3.com/rivals/rankings/industry-player/…"
    }
    /* etc */
  ],
  "DL": [],
  "WR": [],
  "QB": [
    {
      "rank": 1,
      "name": "Faizon Brandon Grimsley",
      "height": "6-3.5 / 200",
      "rating": "98",
      "committed": "Tennessee",
      "source": "https://247sports.com/…/Faizon-Brandon/"
    }
    /* up to 10 */
  ],
  "RB": [],
  "LB": [
    {
      "rank": 1,
      "name": "Xavier Griffin",
      "height": "6-3 / 200",
      "rating": "98",
      "committed": null,
      "source": "https://247sports.com/…/Xavier-Griffin/"
    }
    /* etc */
  ]
}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Profile & 2026 Recruits</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>My Profile + 2026 Recruits & Coaches</h1>
  </header>

  <main>
    <section id="coaches-section">
      <h2>Current College Football Coaches</h2>
      <div id="coaches-list"></div>
    </section>

    <section id="recruits-section">
      <h2>Top 10 Recruits by Position (2026)</h2>
      <div class="controls">
        <label for="posSelect">Select Position:</label>
        <select id="posSelect"></select>
      </div>
      <div id="recruits-list"></div>
    </section>
  </main>

  <footer>
    <small>Data from coaches.json and recruits.json</small>
  </footer>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #f4f4f9;
  color: #333;
}
header {
  background: #00274C;
  color: white;
  padding: 20px;
  text-align: center;
}
main {
  padding: 20px;
}
h2 {
  color: #00274C;
}
.coach-card, .recruit-card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 10px;
  background: white;
}
.controls {
  margin: 10px 0;
}
select {
  padding: 6px;
  font-size: 1em;
}
footer {
  padding: 10px;
  text-align: center;
  color: #666;
}
// script.js

async function fetchJson(path) {
  const resp = await fetch(path);
  if (!resp.ok) {
    throw new Error(`Failed to load ${path}: ${resp.status}`);
  }
  return resp.json();
}

function renderCoaches(coaches) {
  const container = document.getElementById('coaches-list');
  container.innerHTML = '';
  coaches.forEach(c => {
    const div = document.createElement('div');
    div.className = 'coach-card';
    div.innerHTML = `
      <strong>${c.name}</strong> — ${c.school}<br>
      Email: ${c.email || 'N/A'}<br>
      Phone: ${c.phone || 'N/A'}<br>
      Office: ${c.office || 'N/A'}
    `;
    container.appendChild(div);
  });
}

function setupPositionSelect(positions) {
  const sel = document.getElementById('posSelect');
  positions.forEach(pos => {
    const opt = document.createElement('option');
    opt.value = pos;
    opt.textContent = pos;
    sel.appendChild(opt);
  });
  sel.addEventListener('change', () => {
    renderRecruits(currentRecruits[sel.value], sel.value);
  });
}

function renderRecruits(list, posName) {
  const container = document.getElementById('recruits-list');
  container.innerHTML = `<h3>${posName}</h3>`;
  list.forEach(r => {
    const div = document.createElement('div');
    div.className = 'recruit-card';
    div.innerHTML = `
      #${r.rank} — <strong>${r.name}</strong><br>
      Height: ${r.height || 'N/A'}, Rating: ${r.rating || 'N/A'}<br>
      Committed to: ${r.committed || 'Uncommitted'}<br>
      <a href="${r.source}" target="_blank">Source</a>
    `;
    container.appendChild(div);
  });
}

let currentRecruits = {};

async function init() {
  try {
    const coaches = await fetchJson('data/coaches.json');
    renderCoaches(coaches);

    currentRecruits = await fetchJson('data/recruits.json');
    const positions = Object.keys(currentRecruits);
    setupPositionSelect(positions);

    // show first by default
    if (positions.length) {
      const sel = document.getElementById('posSelect');
      sel.value = positions[0];
      renderRecruits(currentRecruits[positions[0]], positions[0]);
    }
  } catch (err) {
    console.error('Error initializing:', err);
    document.getElementById('coaches-list').textContent = 'Error loading data.';
  }
}

window.addEventListener('DOMContentLoaded', init);
# College Coaches & 2026 Recruits Profile Site

Static site to show:
- 10 current college football coaches’ contact info
- Top 10 recruits (Class of 2026) by position: EDGE, OL, DL, WR, QB, RB, LB


{
  "EDGE": [
    {
      "rank": 1,
      "name": "Zion Elee",
      "height": "6-3.5 / 220",
      "rating": "98.60",
      "committed": "Maryland",
      "source": "https://en.wikipedia.org/wiki/Zion_Elee"
    },
    {
      "rank": 2,
      "name": "Tristian Givens",
      "height": "…",
      "rating": "...",
      "committed": "Texas A&M",
      "source": "https://www.statesman.com/…/tristian-givens-commits/…"
    }
    /* ranks 3 to 10 */
  ],
  "OL": [
    {
      "rank": 1,
      "name": "Jackson Cantwell",
      "height": "6-7.5 / 315",
      "rating": "98.55",
      "committed": "Miami (FL)",
      "source": "https://on3.com/rivals/rankings/industry-player/…"
    }
    /* etc */
  ],
  "DL": [],
  "WR": [],
  "QB": [
    {
      "rank": 1,
      "name": "Faizon Brandon Grimsley",
      "height": "6-3.5 / 200",
      "rating": "98",
      "committed": "Tennessee",
      "source": "https://247sports.com/…/Faizon-Brandon/"
    }
    /* up to 10 */
  ],
  "RB": [],
  "LB": [
    {
      "rank": 1,
      "name": "Xavier Griffin",
      "height": "6-3 / 200",
      "rating": "98",
      "committed": null,
      "source": "https://247sports.com/…/Xavier-Griffin/"
    }
    /* etc */
  ]
}
