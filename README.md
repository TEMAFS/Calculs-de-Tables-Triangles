<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Calculs : Tables & Triangles</title>
<style>
  body{font-family:system-ui,Segoe UI,Roboto,Arial;max-width:900px;margin:24px auto;padding:16px;color:#222}
  header{display:flex;align-items:center;gap:12px}
  h1{margin:0;font-size:1.6rem}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:18px}
  .card{border:1px solid #ddd;border-radius:8px;padding:12px;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,0.04)}
  label{display:block;margin:8px 0 4px;font-weight:600}
  input[type="number"]{width:100%;padding:8px;border:1px solid #ccc;border-radius:6px}
  button{margin-top:8px;padding:8px 10px;border:none;background:#0b79d0;color:#fff;border-radius:6px;cursor:pointer}
  pre{background:#f7f9fc;padding:8px;border-radius:6px;overflow:auto}
  footer{margin-top:18px;font-size:0.9rem;color:#555}
  @media(max-width:720px){.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
  <h1>Calculs : Tables de multiplication & Triangles</h1>
</header>

<section class="grid">
  <div class="card" id="tablesCard">
    <h2>Tables de multiplication</h2>
    <label for="tableSelect">Choisir la table</label>
    <input id="tableSelect" type="number" min="1" max="20" value="2" />
    <label for="limit">Jusqu'à</label>
    <input id="limit" type="number" min="1" max="50" value="10" />
    <button id="showTable">Afficher la table</button>
    <pre id="tableOutput" aria-live="polite"></pre>
  </div>

  <div class="card" id="triangleCard">
    <h2>Aire d'un triangle</h2>
    <label>Base (b)</label>
    <input id="base" type="number" step="any" placeholder="ex: 5" />
    <label>Hauteur (h)</label>
    <input id="height" type="number" step="any" placeholder="ex: 3" />
    <button id="areaBtn">Calculer aire (½·b·h)</button>
    <p><strong>Résultat :</strong> <span id="areaResult">—</span></p>

    <hr />

    <h3>Formule de Héron (3 côtés)</h3>
    <label>Côté a</label><input id="a" type="number" step="any" />
    <label>Côté b</label><input id="b" type="number" step="any" />
    <label>Côté c</label><input id="c" type="number" step="any" />
    <button id="heronBtn">Calculer (Héron)</button>
    <p><strong>Résultat Héron :</strong> <span id="heronResult">—</span></p>
  </div>
</section>

<footer>
  <p><strong>Astuce :</strong> enregistrez ce fichier et hébergez-le pour le rendre public (GitHub Pages, Netlify, ou tout hébergement statique).</p>
</footer>

<script>
document.getElementById('showTable').addEventListener('click', ()=>{
  const n = Number(document.getElementById('tableSelect').value) || 1;
  const limit = Number(document.getElementById('limit').value) || 10;
  let out = '';
  for(let i=1;i<=limit;i++){ out += `${n} × ${i} = ${n*i}\n`; }
  document.getElementById('tableOutput').textContent = out;
});

document.getElementById('areaBtn').addEventListener('click', ()=>{
  const b = parseFloat(document.getElementById('base').value);
  const h = parseFloat(document.getElementById('height').value);
  if(isNaN(b) || isNaN(h)){ document.getElementById('areaResult').textContent = 'Entrées invalides'; return; }
  const area = 0.5 * b * h;
  document.getElementById('areaResult').textContent = area + ' unités²';
});

document.getElementById('heronBtn').addEventListener('click', ()=>{
  const a = parseFloat(document.getElementById('a').value);
  const b = parseFloat(document.getElementById('b').value);
  const c = parseFloat(document.getElementById('c').value);
  if(isNaN(a)||isNaN(b)||isNaN(c)){ document.getElementById('heronResult').textContent='Entrées invalides'; return; }
  const s = (a+b+c)/2;
  const val = s*(s-a)*(s-b)*(s-c);
  if(val<=0){ document.getElementById('heronResult').textContent='Triangle impossible'; return; }
  const area = Math.sqrt(val);
  document.getElementById('heronResult').textContent = area.toFixed(4) + ' unités²';
});
</script>
</body>
</html>


