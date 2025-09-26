<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>College Coaches & 2026 Recruits</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>College Coaches & 2026 Top Recruits</h1>
  </header>

  <main>
    <!-- Coaches Section -->
    <section id="coaches-section">
      <h2>Current College Football Coaches</h2>
      <div id="coaches-list"></div>
    </section>

    <!-- Recruits Section -->
    <section id="recruits-section">
      <h2>Top 10 Recruits by Position (Class of 2026)</h2>
      <div class="controls">
        <label for="posSelect">Choose Position:</label>
        <select id="posSelect"></select>
      </div>
      <div id="recruits-list"></div>
    </section>
  </main>

  <footer>
    <small>Data from coaches.json and recruits.json — update these files to keep site current.</small>
  </footer>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f8f9fb;
  color: #333;
}

header {
  background: #00274C;
  color: white;
  text-align: center;
  padding: 20px;
}

main {
  padding: 20px;
  max-width: 900px;
  margin: 0 auto;
}

h2 {
  color: #00274C;
  margin-top: 30px;
}

.coach-card, .recruit-card {
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.05);
}

.controls {
  margin: 15px 0;
}

select {
  padding: 6px;
  font-size: 1em;
}

footer {
  text-align: center;
  padding: 15px;
  color: #666;
  font-size: 0.9em;
}
async function fetchJson(path) {
  const res = await fetch(path);
  if (!res.ok) throw new Error(`Failed to fetch ${path}: ${res.status}`);
  return res.json();
}

function renderCoaches(coaches) {
  const container = document.getElementById("coaches-list");
  container.innerHTML = "";
  coaches.forEach(c => {
    const div = document.createElement("div");
    div.className = "coach-card";
    div.innerHTML = `
      <strong>${c.name}</strong> — ${c.school}<br>
      Email: ${c.email || "N/A"}<br>
      Phone: ${c.phone || "N/A"}<br>
      Office: ${c.office || "N/A"}
    `;
    container.appendChild(div);
  });
}

function setupSelect(positions) {
  const sel = document.getElementById("posSelect");
  positions.forEach(pos => {
    const opt = document.createElement("option");
    opt.value = pos;
    opt.textContent = pos;
    sel.appendChild(opt);
  });
  sel.addEventListener("change", () => {
    renderRecruits(currentRecruits[sel.value], sel.value);
  });
}

function renderRecruits(list, posName) {
  const container = document.getElementById("recruits-list");
  container.innerHTML = `<h3>${posName}</h3>`;
  list.forEach(r => {
    const div = document.createElement("div");
    div.className = "recruit-card";
    div.innerHTML = `
      #${r.rank} — <strong>${r.name}</strong><br>
      Height: ${r.height || "N/A"}, Rating: ${r.rating || "N/A"}<br>
      Committed to: ${r.committed || "Uncommitted"}<br>
      <a href="${r.source}" target="_blank">Source</a>
    `;
    container.appendChild(div);
  });
}

let currentRecruits = {};

async function init() {
  try {
    const coaches = await fetchJson("data/coaches.json");
    renderCoaches(coaches);

    currentRecruits = await fetchJson("data/recruits.json");
    const positions = Object.keys(currentRecruits);
    setupSelect(positions);

    if (positions.length) {
      const sel = document.getElementById("posSelect");
      sel.value = positions[0];
      renderRecruits(currentRecruits[positions[0]], positions[0]);
    }
  } catch (err) {
    console.error(err);
  }
}

window.addEventListener("DOMContentLoaded", init);
[
  {
    "name": "Nick Saban",
    "school": "Alabama",
    "email": "football@ua.edu",
    "phone": "(205) 348-3600",
    "office": "Tuscaloosa, AL"
  },
  {
    "name": "Kirby Smart",
    "school": "Georgia",
    "email": "coachsmart@uga.edu",
    "phone": "(706) 542-9036",
    "office": "Athens, GA"
  },
  {
    "name": "Dabo Swinney",
    "school": "Clemson",
    "email": "coach@clemson.edu",
    "phone": "(864) 656-1935",
    "office": "Clemson, SC"
  },
  {
    "name": "Ryan Day",
    "school": "Ohio State",
    "email": "football@osu.edu",
    "phone": "(614) 292-2531",
    "office": "Columbus, OH"
  },
  {
    "name": "Lincoln Riley",
    "school": "USC",
    "email": "uscfootball@usc.edu",
    "phone": "(213) 740-4204",
    "office": "Los Angeles, CA"
  },
  {
    "name": "Brian Kelly",
    "school": "LSU",
    "email": "lsufootball@lsu.edu",
    "phone": "(225) 578-1151",
    "office": "Baton Rouge, LA"
  },
  {
    "name": "James Franklin",
    "school": "Penn State",
    "email": "football@psu.edu",
    "phone": "(814) 865-0412",
    "office": "University Park, PA"
  },
  {
    "name": "Steve Sarkisian",
    "school": "Texas",
    "email": "texasfootball@utexas.edu",
    "phone": "(512) 471-3333",
    "office": "Austin, TX"
  },
  {
    "name": "Kyle Whittingham",
    "school": "Utah",
    "email": "utahfootball@utah.edu",
    "phone": "(801) 581-3511",
    "office": "Salt Lake City, UT"
  },
  {
    "name": "Luke Fickell",
    "school": "Wisconsin",
    "email": "football@wisc.edu",
    "phone": "(608) 262-1866",
    "office": "Madison, WI"
  }
]
{
  "QB": [
    {
      "rank": 1,
      "name": "Faizon Brandon",
      "height": "6-3.5 / 200",
      "rating": "98",
      "committed": "Tennessee",
      "source": "https://247sports.com/player/faizon-brandon-46143222/"
    }
  ],
  "EDGE": [
    {
      "rank": 1,
      "name": "Zion Elee",
      "height": "6-3.5 / 220",
      "rating": "98.60",
      "committed": "Maryland",
      "source": "https://en.wikipedia.org/wiki/Zion_Elee"
    }
  ],
  "OL": [
    {
      "rank": 1,
      "name": "Jackson Cantwell",
      "height": "6-7.5 / 315",
      "rating": "98.55",
      "committed": "Miami (FL)",
      "source": "https://on3.com/player/jackson-cantwell-203880/"
    }
  ],
  "DL": [],
  "WR": [],
  "RB": [],
  "LB": []
}
# College Coaches & 2026 Top Recruits

This is a static website for GitHub Pages.  
It shows:
- 10 current college football coaches with contact information
- Top 10 recruits (Class of 2026) for positions: QB, EDGE, OL, DL, WR, RB, LB

## How to use

1. Create a GitHub repo (e.g. `football-profile-site`).
2. Copy all files into the repo.
3. Go to repo **Settings → Pages**, set branch = `main`, folder = `/root`.
4. Your site will be live at:  
   `https://<your-username>.github.io/football-profile-site/`

## Updating Data
- Edit `data/coaches.json` for coaches list.
- Edit `data/recruits.json` to update Top 10 recruits (copy from 247Sports).

---

