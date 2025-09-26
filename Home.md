<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Coach Contacts</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      display: flex;
    }
    header {
      background: #00274C;
      color: white;
      padding: 20px;
      width: 250px;
      text-align: center;
      height: 100vh;
    }
    header img {
      width: 120px;
      border-radius: 50%;
    }
    main {
      flex: 1;
      padding: 20px;
    }
    h1 {
      color: #00274C;
    }
    .coach {
      border-bottom: 1px solid #ccc;
      padding: 10px 0;
    }
    .coach h2 {
      margin: 0;
      color: #BB0000;
    }
    .coach p {
      margin: 2px 0;
    }
  </style>
</head>
<body>
  <header>
    <img src="profile.jpg" alt="Profile Picture">
    <h2>My Profile</h2>
  </header>

  <main>
    <h1>College Football Coaches</h1>
    
    <div class="coach">
      <h2>Nick Saban</h2>
      <p>Team: Alabama</p>
      <p>Email: <a href="mailto:football@ua.edu">football@ua.edu</a></p>
    </div>

    <div class="coach">
      <h2>Kirby Smart</h2>
      <p>Team: Georgia</p>
      <p>Email: <a href="mailto:ugacoach@uga.edu">ugacoach@uga.edu</a></p>
    </div>

    <div class="coach">
      <h2>Dabo Swinney</h2>
      <p>Team: Clemson</p>
      <p>Email: <a href="mailto:tigerfootball@clemson.edu">tigerfootball@clemson.edu</a></p>
    </div>

    <div class="coach">
      <h2>Ryan Day</h2>
      <p>Team: Ohio State</p>
      <p>Email: <a href="mailto:football@osu.edu">football@osu.edu</a></p>
    </div>

    <div class="coach">
      <h2>Lincoln Riley</h2>
      <p>Team: USC</p>
      <p>Email: <a href="mailto:uscfootball@usc.edu">uscfootball@usc.edu</a></p>
    </div>

    <div class="coach">
      <h2>Brian Kelly</h2>
      <p>Team: LSU</p>
      <p>Email: <a href="mailto:lsufootball@lsu.edu">lsufootball@lsu.edu</a></p>
    </div>

    <div class="coach">
      <h2>James Franklin</h2>
      <p>Team: Penn State</p>
      <p>Email: <a href="mailto:football@psu.edu">football@psu.edu</a></p>
    </div>

    <div class="coach">
      <h2>Steve Sarkisian</h2>
      <p>Team: Texas</p>
      <p>Email: <a href="mailto:texasfootball@utexas.edu">texasfootball@utexas.edu</a></p>
    </div>

    <div class="coach">
      <h2>Kyle Whittingham</h2>
      <p>Team: Utah</p>
      <p>Email: <a href="mailto:utahfootball@utah.edu">utahfootball@utah.edu</a></p>
    </div>

    <div class="coach">
      <h2>Luke Fickell</h2>
      <p>Team: Wisconsin</p>
      <p>Email: <a href="mailto:football@wisc.edu">football@wisc.edu</a></p>
    </div>
  </main>
</body>
</html>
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
:root{
  --bg:#0f1724;
  --card:#0b1624;
  --accent:#1f6feb;
  --text:#e6eef8;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background:linear-gradient(180deg,#071025 0%, #081426 100%);
  color:var(--text);
  min-height:100vh;
}
header{
  padding:24px;
  text-align:center;
  border-bottom:1px solid rgba(255,255,255,0.04);
}
main{
  padding:24px;
  max-width:1100px;
  margin:0 auto;
}
.controls{
  display:flex;
  gap:12px;
  align-items:center;
  margin-bottom:18px;
}
select{
  padding:8px 10px;
  border-radius:6px;
  border:1px solid rgba(255,255,255,0.06);
  background:rgba(255,255,255,0.02);
  color:var(--text);
}
.card{
  background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
  border-radius:10px;
  padding:12px;
  margin:10px 0;
  box-shadow:0 6px 18px rgba(2,6,23,0.6);
}
.player-row{
  display:grid;
  grid-template-columns: 48px 1fr 220px 180px;
  gap:12px;
  align-items:center;
  padding:8px 0;
  border-bottom:1px solid rgba(255,255,255,0.02);
}
.player-row:last-child{border-bottom:0}
.rank{font-weight:700;color:var(--accent)}
.player-name{font-weight:600}
.school{font-style:italic}
.small{font-size:0.9rem;color:rgba(255,255,255,0.7)}
footer{padding:16px;text-align:center;color:rgba(255,255,255,0.5)}
@media (max-width:700px){
  .player-row{grid-template-columns:40px 1fr; grid-auto-rows:auto; gap:4px}
  .player-row > .school, .player-row > .pos, .player-row > .rating { grid-column: 2; }
}
{
  "QB": [
    {
      "rank": 1,
      "name": "Faizon Brandon Grimsley",
      "pos": "QB",
      "height": "6-3.5 / 200",
      "rating": "98",
      "committed": "Tennessee",
      "source": "https://www.highschoolot.com/story/faizon-brandon-remains-247sports-top-2026-football-prospect-several-rise-in-new-update/22088178/"
    },
    {
      "rank": 2,
      "name": "Keisean Henderson",
      "pos": "QB",
      "height": "6-3 / 185",
      "rating": "98",
      "committed": null,
      "source": "https://247sports.com/season/2026-football/recruitrankings/"
    }
    /* add ranks 3..10 */
  ],

  "OT": [
    {
      "rank": 1,
      "name": "Jackson Cantwell",
      "pos": "OT",
      "height": "6-7.5 / 315",
      "rating": "98.55",
      "committed": "Miami (FL)",
      "source": "https://www.on3.com/rivals/rankings/industry-player/football/2026/"
    }
    /* add 2..10 */
  ],

  "EDGE": [
    {
      "rank": 1,
      "name": "Zion Elee",
      "pos": "EDGE",
      "height": "6-3.5 / 220",
      "rating": "98.60",
      "committed": "Maryland",
      "source": "https://www.on3.com/rivals/rankings/industry-player/football/2026/"
    }
    /* add more */
  ],

  "WR": [
    /* top 10 WR objects */
  ],

  "DL": [
    /* top 10 DL objects, e.g. Lamar Brown (LSU) etc. */
  ],

  "RB": [],
  "TE": [],
  "LB": [],
  "CB": [],
  "S": []
}
// script.js - renders recruits.json to the page
async function loadData(){
  const res = await fetch('data/recruits.json');
  const json = await res.json();
  return json;
}

function makeSelect(positions){
  const sel = document.getElementById('positionSelect');
  positions.forEach(pos=>{
    const opt = document.createElement('option');
    opt.value = pos;
    opt.textContent = pos;
    sel.appendChild(opt);
  });
  sel.addEventListener('change', e=>{
    renderList(currentData[e.target.value], e.target.value);
  });
}

function renderList(list, posName){
  const area = document.getElementById('listArea');
  area.innerHTML = '';
  const head = document.createElement('h2');
  head.textContent = `${posName} — Top ${list.length}`;
  area.appendChild(head);

  list.forEach(p=>{
    const card = document.createElement('div');
    card.className = 'card';

    const row = document.createElement('div');
    row.className = 'player-row';

    const rank = document.createElement('div');
    rank.className = 'rank';
    rank.textContent = p.rank;

    const name = document.createElement('div');
    name.className = 'player-name';
    name.textContent = p.name;

    const school = document.createElement('div');
    school.className = 'school small';
    school.textContent = p.committed ? p.committed : '(uncommitted)';

    const meta = document.createElement('div');
    meta.className = 'small';
    meta.textContent = `${p.pos} • ${p.height || ''} • ${p.rating || ''}`;

    const src = document.createElement('div');
    src.className = 'small';
    if(p.source){
      const a = document.createElement('a');
      a.href = p.source;
      a.target = '_blank';
      a.rel = 'noopener noreferrer';
      a.textContent = 'source';
      a.className = 'small';
      src.appendChild(a);
    }

    row.appendChild(rank);
    row.appendChild(name);
    row.appendChild(school);
    row.appendChild(meta);
    card.appendChild(row);
    if(p.source) {
      const srow = document.createElement('div');
      srow.style.marginTop='6px';
      srow.appendChild(src);
      card.appendChild(srow);
    }
    area.appendChild(card);
  });
}

let currentData = {};
loadData().then(data=>{
  currentData = data;
  const positions = Object.keys(data);
  makeSelect(positions);
  if(positions.length) {
    document.getElementById('positionSelect').value = positions[0];
    renderList(data[positions[0]], positions[0]);
  }
}).catch(err=>{
  const area = document.getElementById('listArea');
  area.innerHTML = `<div class="card">Error loading data: ${err.message}</div>`;
});
# 2026 Recruits — Top 10 by Position

This simple static site renders a JSON list of top-10 recruits for the Class of 2026 (by position) and their committed schools. It is meant to be hosted with GitHub Pages.

## How to use
1. Clone repo to your machine.
2. Edit `data/recruits.json` to include the Top-10 players for each position (QB, OT, EDGE, WR, DL, RB, TE, LB, CB, S).
   - For each player include `rank`, `name`, `pos`, `height`, `rating`, `committed`, `source`.
3. Push to GitHub.
4. In repo settings -> Pages -> Enable Pages from `main` (or `gh-pages`) branch -> `/root`.
5. Visit: `https://<username>.github.io/<repo-name>/`

## Data sources
- Use 247Sports player pages and commits lists as authoritative sources for ranking and commitment information. Example 247Sports index: https://247sports.com/season/2026-football/recruits/ . :contentReference[oaicite:3]{index=3}

