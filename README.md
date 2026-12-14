
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WALLPIX | Wallpapers Premium</title>

<style>
:root {
 --bg:#090a12;
 --panel:#121421;
 --card:#171a29;
 --text:#fff;
 --muted:#a4a5b5;
 --purple:#9855ff;
 --border:#292b40;
}
body.light {
 --bg:#f2f1f8;
 --panel:#fff;
 --card:#fff;
 --text:#171525;
 --muted:#666;
 --border:#ddd9eb;
}
* {box-sizing:border-box;margin:0;padding:0}
body {
 background:var(--bg);
 color:var(--text);
 font-family:Arial,sans-serif;
 transition:.25s;
}
button,input,select {font:inherit}
button {cursor:pointer}
header {
 height:75px;
 padding:0 6%;
 background:var(--panel);
 display:flex;
 align-items:center;
 justify-content:space-between;
 border-bottom:1px solid var(--border);
 position:sticky;
 top:0;
 z-index:10;
}
.logo {font-size:27px;font-weight:900;color:var(--purple)}
.logo span {color:var(--text)}
.header-actions {display:flex;gap:10px}
.header-actions button {
 background:var(--card);
 color:var(--text);
 border:1px solid var(--border);
 padding:10px 13px;
 border-radius:9px;
}
.hero {
 margin:25px auto;
 width:90%;
 max-width:1350px;
 min-height:340px;
 border-radius:20px;
 background:
 linear-gradient(90deg,#080811ee,#08081155),
 url('https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=1800')
 center/cover;
 display:flex;
 align-items:center;
 padding:50px;
}
.hero-content {max-width:620px}
.tag {
 display:inline-block;
 background:#9855ff33;
 color:#c8a7ff;
 padding:8px 13px;
 border-radius:20px;
 font-size:12px;
 margin-bottom:18px;
}
.hero h1 {font-size:clamp(35px,5vw,60px);margin-bottom:15px}
.hero h1 span {color:#a875ff}
.hero p {color:#ddd;line-height:1.7}
.hero-buttons {display:flex;gap:12px;margin-top:25px;flex-wrap:wrap}
.primary,.secondary {
 padding:13px 19px;
 border-radius:9px;
 text-decoration:none;
 border:0;
 font-weight:bold;
}
.primary {background:var(--purple);color:white}
.secondary {background:#ffffff20;color:white;border:1px solid #ffffff50}
.search-area {
 width:90%;
 max-width:1350px;
 margin:30px auto;
 display:flex;
 gap:12px;
 flex-wrap:wrap;
}
.search-box {
 flex:1;
 min-width:220px;
 display:flex;
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:10px;
 overflow:hidden;
}
.search-box input {
 flex:1;
 min-width:0;
 padding:15px;
 background:transparent;
 border:0;
 outline:none;
 color:var(--text);
}
.search-box span {padding:15px}
.search-area select {
 background:var(--panel);
 color:var(--text);
 border:1px solid var(--border);
 padding:12px;
 border-radius:9px;
}
.categories {
 width:90%;
 max-width:1350px;
 margin:25px auto;
 display:flex;
 gap:10px;
 overflow-x:auto;
 padding-bottom:10px;
}
.categories button {
 white-space:nowrap;
 border:1px solid var(--border);
 background:var(--panel);
 color:var(--text);
 padding:12px 19px;
 border-radius:25px;
}
.categories button.active,.categories button:hover {
 background:var(--purple);
 color:white;
}
main {
 width:90%;
 max-width:1350px;
 margin:auto;
}
.section-heading {
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 margin:35px 0 20px;
}
.section-heading h2 {font-size:23px}
.section-heading small {color:var(--muted)}
.gallery {
 display:grid;
 grid-template-columns:repeat(auto-fill,minmax(220px,1fr));
 gap:18px;
}
.card {
 background:var(--card);
 border:1px solid var(--border);
 border-radius:13px;
 overflow:hidden;
 transition:.25s;
}
.card:hover {
 transform:translateY(-5px);
 border-color:var(--purple);
}
.thumb {
 position:relative;
 height:240px;
 overflow:hidden;
 background:var(--panel);
}
.thumb img {
 width:100%;
 height:100%;
 object-fit:cover;
 cursor:pointer;
 transition:.4s;
}
.card:hover .thumb img {transform:scale(1.06)}
.card-tag {
 position:absolute;
 top:10px;
 left:10px;
 background:#090a12cc;
 color:white;
 padding:6px 9px;
 border-radius:6px;
 font-size:11px;
}
.card-info {padding:14px}
.card-info h3 {font-size:16px;margin-bottom:7px}
.card-info p {font-size:12px;color:var(--muted)}
.card-actions {
 display:flex;
 gap:8px;
 margin-top:13px;
}
.card-actions button {
 flex:1;
 padding:10px 5px;
 border:0;
 border-radius:7px;
 color:white;
 background:var(--purple);
 font-size:12px;
}
.card-actions .heart {background:#343044}
.empty {
 display:none;
 text-align:center;
 padding:60px 10px;
 color:var(--muted);
}
.stats {
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:15px;
 margin:45px 0;
}
.stat {
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:12px;
 padding:23px;
 text-align:center;
}
.stat strong {font-size:25px;color:var(--purple)}
.stat p {color:var(--muted);margin-top:7px;font-size:13px}
.upload-area {
 margin:45px 0;
 padding:30px;
 border:2px dashed var(--purple);
 border-radius:15px;
 text-align:center;
 background:var(--panel);
}
.upload-area p {color:var(--muted);margin:12px}
.upload-area input {max-width:100%}
footer {
 margin-top:70px;
 padding:40px 6%;
 background:var(--panel);
 border-top:1px solid var(--border);
 text-align:center;
 color:var(--muted);
 line-height:2;
}
footer strong {color:var(--purple)}
.modal {
 display:none;
 position:fixed;
 inset:0;
 z-index:30;
 background:#000e;
 align-items:center;
 justify-content:center;
 padding:15px;
}
.modal.show {display:flex}
.modal-content {
 width:100%;
 max-width:850px;
 max-height:95vh;
 overflow:auto;
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:15px;
 padding:15px;
}
.modal-top {
 display:flex;
 justify-content:space-between;
 align-items:center;
 margin-bottom:12px;
}
.modal-top button {
 background:#333;
 color:white;
 border:0;
 padding:10px 14px;
 border-radius:7px;
}
.modal img {
 display:block;
 width:100%;
 max-height:65vh;
 object-fit:contain;
 background:#080910;
}
.modal-bottom {
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 flex-wrap:wrap;
 padding-top:15px;
}
@media(max-width:600px) {
 header {height:65px;padding:0 5%}
 .hero {padding:30px 22px;min-height:300px}
 .search-area,main,.categories {width:92%}
 .gallery {grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
 .thumb {height:180px}
 .card-info {padding:10px}
 .card-info h3 {font-size:13px}
 .card-actions button {font-size:10px}
 .stats {gap:8px}
 .stat {padding:14px 5px}
 .stat strong {font-size:20px}
}
</style>
</head>

<body>

<header>
 <div class="logo">WALL<span>PIX</span></div>
 <div class="header-actions">
  <button onclick="toggleTheme()" title="Mudar tema">☀️ / 🌙</button>
  <button onclick="showFavorites()">❤️ Favoritos</button>
 </div>
</header>

<section class="hero">
 <div class="hero-content">
  <span class="tag">✦ SUA CENTRAL DE WALLPAPERS</span>
  <h1>Seu estilo.<br><span>Sua tela.</span></h1>
  <p>Descubra wallpapers incríveis para transformar seu computador e celular.</p>
  <div class="hero-buttons">
   <button class="primary" onclick="goGallery()">Explorar wallpapers →</button>
   <button class="secondary" onclick="goUpload()">Enviar imagem +</button>
  </div>
 </div>
</section>

<div class="search-area">
 <div class="search-box">
  <span>🔎</span>
  <input id="search" placeholder="Pesquise carros, anime, jogos...">
 </div>
 <select id="device" onchange="render()">
  <option value="Todos">Todos os dispositivos</option>
  <option value="PC">Computador</option>
  <option value="Celular">Celular</option>
 </select>
 <select id="sort" onchange="render()">
  <option value="popular">Mais populares</option>
  <option value="name">Nome A-Z</option>
  <option value="new">Mais recentes</option>
 </select>
</div>

<nav class="categories" id="categories">
 <button class="active" onclick="setCategory('Todos',this)">🌟 Todos</button>
 <button onclick="setCategory('Carros',this)">🚗 Carros</button>
 <button onclick="setCategory('Anime',this)">⚡ Anime</button>
 <button onclick="setCategory('Games',this)">🎮 Games</button>
 <button onclick="setCategory('Natureza',this)">🌄 Natureza</button>
 <button onclick="setCategory('Abstrato',this)">🌌 Abstratos</button>
 <button onclick="setCategory('Tecnologia',this)">💻 Tecnologia</button>
</nav>

<main id="galleryArea">

 <div class="section-heading">
  <h2 id="title">🔥 Wallpapers em destaque</h2>
  <small id="total">0 imagens</small>
 </div>

 <div class="gallery" id="gallery"></div>
 <div class="empty" id="empty">Nenhuma imagem encontrada. Tente outra pesquisa!</div>

 <section class="stats">
  <div class="stat">
   <strong id="wallCount">0</strong>
   <p>Wallpapers na galeria</p>
  </div>
  <div class="stat">
   <strong id="favCount">0</strong>
   <p>Seus favoritos</p>
  </div>
  <div class="stat">
   <strong id="downloadCount">0</strong>
   <p>Downloads neste navegador</p>
  </div>
 </section>

 <section class="upload-area" id="uploadArea">
  <h2>📸 Adicione seus wallpapers</h2>
  <p>Escolha imagens do seu computador ou celular para visualizar na galeria.</p>
  <input type="file" id="fileInput" accept="image/*" multiple>
 </section>

</main>

<footer>
 <h2 class="logo">WALL<span>PIX</span></h2>
 <p>Seu universo de wallpapers em um só lugar.</p>
 <p>Carros • Anime • Games • Natureza • Tecnologia</p>
 <p>© 2026 WALLPIX - Projeto de wallpapers gratuitos.</p>
</footer>

<div class="modal" id="modal" onclick="closeModal(event)">
 <div class="modal-content">
  <div class="modal-top">
   <h3 id="modalTitle">Wallpaper</h3>
   <button onclick="hideModal()">✕ Fechar</button>
  </div>
  <img id="modalImage" src="" alt="Wallpaper ampliado">
  <div class="modal-bottom">
   <span id="modalInfo"></span>
   <button class="primary" id="modalDownload">⬇ Baixar imagem</button>
  </div>
 </div>
</div>

<script>
const wallpapers = [
 {name:"BMW M4",category:"Carros",device:"PC",url:"https://images.unsplash.com/photo-1555215695-3004980ad54e?w=1400",popular:99},
 {name:"Porsche 911",category:"Carros",device:"PC",url:"https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=1400",popular:95},
 {name:"Lamborghini",category:"Carros",device:"Celular",url:"https://images.unsplash.com/photo-1544829099-b9a0c07fad1a?w=1400",popular:90},
 {name:"Carro Esportivo",category:"Carros",device:"PC",url:"https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=1400",popular:87},
 {name:"Nissan Skyline",category:"Carros",device:"Celular",url:"https://images.unsplash.com/photo-1511919884226-fd3cad34687c?w=1400",popular:92},
 {name:"Audi",category:"Carros",device:"PC",url:"https://images.unsplash.com/photo-1606664515524-ed2f786a0bd6?w=1400",popular:80},

 {name:"Anime Japonês",category:"Anime",device:"Celular",url:"https://images.unsplash.com/photo-1578632767115-351597cf2477?w=1400",popular:98},
 {name:"Arte Anime",category:"Anime",device:"Celular",url:"https://images.unsplash.com/photo-1607604276583-eef5d076aa5f?w=1400",popular:94},
 {name:"Anime Neon",category:"Anime",device:"PC",url:"https://images.unsplash.com/photo-1614583225154-5fcdda07019e?w=1400",popular:90},
 {name:"Universo Anime",category:"Anime",device:"PC",url:"https://images.unsplash.com/photo-1578632767115-351597cf2477?w=1400",popular:88},

 {name:"Setup Gamer",category:"Games",device:"PC",url:"https://images.unsplash.com/photo-1593305841991-05c297ba4575?w=1400",popular:99},
 {name:"Gamer Neon",category:"Games",device:"Celular",url:"https://images.unsplash.com/photo-1511512578047-dfb367046420?w=1400",popular:91},
 {name:"Computador Gamer",category:"Games",device:"PC",url:"https://images.unsplash.com/photo-1587202372775-e229f172b9d7?w=1400",popular:85},

 {name:"Montanhas",category:"Natureza",device:"PC",url:"https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1400",popular:96},
 {name:"Lago Azul",category:"Natureza",device:"Celular",url:"https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1400",popular:93},
 {name:"Floresta",category:"Natureza",device:"PC",url:"https://images.unsplash.com/photo-1448375240586-882707db888b?w=1400",popular:88},

 {name:"Galáxia",category:"Abstrato",device:"Celular",url:"https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=1400",popular:98},
 {name:"Espaço",category:"Abstrato",device:"PC",url:"https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=1400",popular:90},

 {name:"Tecnologia",category:"Tecnologia",device:"PC",url:"https://images.unsplash.com/photo-1518770660439-4636190af475?w=1400",popular:89},
 {name:"Circuitos",category:"Tecnologia",device:"Celular",url:"https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=1400",popular:84}
];

let category = "Todos";
let favorites = JSON.parse(localStorage.getItem("wp_favs") || "[]");
let downloaded = Number(localStorage.getItem("wp_downloads") || 0);
let favoritesOnly = false;
let customImages = [];

function allImages() {
 return [...wallpapers,...customImages];
}

function render() {
 const gallery = document.getElementById("gallery");
 const query = document.getElementById("search").value.toLowerCase();
 const device = document.getElementById("device").value;
 const sort = document.getElementById("sort").value;

 let items = allImages().map((w,i)=>({...w,id:i}));

 items = items.filter(w=>{
  const cat = category==="Todos" || w.category===category;
  const search = (w.name+" "+w.category).toLowerCase().includes(query);
  const dev = device==="Todos" || w.device===device;
  const fav = !favoritesOnly || favorites.includes(w.id);
  return cat && search && dev && fav;
 });

 if(sort==="popular") items.sort((a,b)=>b.popular-a.popular);
 if(sort==="name") items.sort((a,b)=>a.name.localeCompare(b.name));
 if(sort==="new") items.sort((a,b)=>b.id-a.id);

 gallery.innerHTML="";

 items.forEach(w=>{
  const card=document.createElement("article");
  card.className="card";

  const thumb=document.createElement("div");
  thumb.className="thumb";

  const img=document.createElement("img");
  img.src=w.url;
  img.alt=w.name;
  img.loading="lazy";
  img.onclick=()=>openModal(w.id);

  const tag=document.createElement("span");
  tag.className="card-tag";
  tag.textContent=w.device;

  thumb.append(img,tag);

  const info=document.createElement("div");
  info.className="card-info";

  const h=document.createElement("h3");
  h.textContent=w.name;

  const p=document.createElement("p");
  p.textContent=w.category+" • "+w.device;

  const actions=document.createElement("div");
  actions.className="card-actions";

  const view=document.createElement("button");
  view.textContent="👁 Visualizar";
  view.onclick=()=>openModal(w.id);

  const heart=document.createElement("button");
  heart.className="heart";
  heart.textContent=favorites.includes(w.id)?"❤️":"♡";
  heart.onclick=()=>toggleFavorite(w.id);

  actions.append(view,heart);
  info.append(h,p,actions);
  card.append(thumb,info);
  gallery.append(card);
 });

 document.getElementById("empty").style.display=items.length?"none":"block";
 document.getElementById("total").textContent=items.length+" imagens";
 updateStats();
}

function setCategory(cat,btn) {
 category=cat;
 favoritesOnly=false;
 document.querySelectorAll(".categories button").forEach(b=>b.classList.remove("active"));
 btn.classList.add("active");
 document.getElementById("title").textContent="✨ Wallpapers de "+cat;
 render();
}

function toggleFavorite(id) {
 favorites.includes(id)
 ? favorites=favorites.filter(x=>x!==id)
 : favorites.push(id);

 localStorage.setItem("wp_favs",JSON.stringify(favorites));
 render();
}

function showFavorites() {
 favoritesOnly=true;
 category="Todos";
 document.querySelectorAll(".categories button").forEach(b=>b.classList.remove("active"));
 document.getElementById("title").textContent="❤️ Meus favoritos";
 render();
}

function updateStats() {
 document.getElementById("wallCount").textContent=allImages().length;
 document.getElementById("favCount").textContent=favorites.length;
 document.getElementById("downloadCount").textContent=downloaded;
}

function openModal(id) {
 const w=allImages()[id];
 if(!w)return;

 document.getElementById("modalTitle").textContent=w.name;
 document.getElementById("modalInfo").textContent=w.category+" • "+w.device;
 document.getElementById("modalImage").src=w.url;
 document.getElementById("modalDownload").onclick=()=>downloadImage(id);
 document.getElementById("modal").classList.add("show");
}

function hideModal() {
 document.getElementById("modal").classList.remove("show");
}

function closeModal(e) {
 if(e.target.id==="modal")hideModal();
}

async function downloadImage(id) {
 const w=allImages()[id];
 if(!w)return;

 try {
  const response=await fetch(w.url);
  if(!response.ok)throw new Error("Falha");
  const blob=await response.blob();
  const url=URL.createObjectURL(blob);
  const a=document.createElement("a");
  a.href=url;
  a.download=w.name.replace(/\s+/g,"-")+".jpg";
  document.body.append(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);

  downloaded++;
  localStorage.setItem("wp_downloads",downloaded);
  updateStats();
 } catch(e) {
  window.open(w.url,"_blank");
  alert("A imagem foi aberta em outra aba. Use o botão direito e escolha Salvar imagem como.");
 }
}

function toggleTheme() {
 document.body.classList.toggle("light");
 localStorage.setItem("wp_theme",document.body.classList.contains("light")?"light":"dark");
}

function goGallery() {
 document.getElementById("galleryArea").scrollIntoView({behavior:"smooth"});
}

function goUpload() {
 document.getElementById("uploadArea").scrollIntoView({behavior:"smooth"});
}

document.getElementById("fileInput").addEventListener("change",e=>{
 const files=Array.from(e.target.files);
 files.forEach(file=>{
  if(!file.type.startsWith("image/"))return;
  const url=URL.createObjectURL(file);
  customImages.push({
   name:file.name.replace(/\.[^.]+$/,""),
   category:"Abstrato",
   device:"PC",
   url,
   popular:100
  });
 });
 e.target.value="";
 render();
});

document.getElementById("search").addEventListener("input",render);

if(localStorage.getItem("wp_theme")==="light") {
 document.body.classList.add("light");
}

render();
</script>

</body>
</html>

