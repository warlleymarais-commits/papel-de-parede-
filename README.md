
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WALLPIX - Wallpapers 4K</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #080910;
  color: white;
}

header {
  background: #10111c;
  padding: 20px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #29243d;
}

.logo {
  font-size: 28px;
  font-weight: bold;
  color: #9b5cff;
}

.logo span {
  color: white;
}

header p {
  color: #aaa;
  font-size: 13px;
}

.hero {
  text-align: center;
  padding: 65px 15px 35px;
}

.hero h1 {
  font-size: clamp(30px, 5vw, 50px);
  margin-bottom: 15px;
}

.hero h1 span {
  color: #a56aff;
}

.hero p {
  color: #aaa;
}

.search {
  max-width: 550px;
  margin: 28px auto;
  display: flex;
  background: #171827;
  border: 1px solid #39314e;
  border-radius: 12px;
  overflow: hidden;
}

.search input {
  flex: 1;
  min-width: 0;
  padding: 16px;
  border: none;
  outline: none;
  background: transparent;
  color: white;
}

.search button {
  padding: 0 23px;
  border: none;
  background: #914cff;
  color: white;
  cursor: pointer;
}

.categories {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
  padding: 10px 15px 35px;
}

.categories button {
  padding: 12px 20px;
  background: #171827;
  border: 1px solid #39314e;
  color: white;
  border-radius: 25px;
  cursor: pointer;
}

.categories button.active,
.categories button:hover {
  background: #914cff;
}

main {
  padding: 15px 7% 60px;
}

.section-title {
  margin-bottom: 25px;
  font-size: 25px;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}

.wallpaper {
  background: #141522;
  border: 1px solid #29243d;
  border-radius: 13px;
  overflow: hidden;
  transition: .3s;
}

.wallpaper:hover {
  transform: translateY(-5px);
  border-color: #914cff;
}

.wallpaper img {
  width: 100%;
  height: 240px;
  object-fit: cover;
  display: block;
}

.info {
  padding: 15px;
}

.info h3 {
  margin-bottom: 8px;
}

.info p {
  color: #aaa;
  font-size: 13px;
  margin-bottom: 14px;
}

.actions {
  display: flex;
  gap: 8px;
}

.actions a,
.actions button {
  flex: 1;
  text-align: center;
  padding: 11px;
  border: none;
  border-radius: 7px;
  cursor: pointer;
  text-decoration: none;
  font-size: 13px;
}

.download {
  background: #914cff;
  color: white;
}

.favorite {
  background: #29283b;
  color: white;
}

.empty {
  display: none;
  padding: 50px;
  text-align: center;
  color: #aaa;
}

footer {
  text-align: center;
  padding: 35px;
  background: #10111c;
  color: #888;
}

footer h2 {
  color: #9b5cff;
  margin-bottom: 10px;
}

@media(max-width: 500px) {
  header {
    padding: 18px;
  }

  header p {
    display: none;
  }

  main {
    padding: 15px;
  }

  .gallery {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .wallpaper img {
    height: 190px;
  }

  .info {
    padding: 10px;
  }

  .info h3 {
    font-size: 14px;
  }

  .actions a,
  .actions button {
    font-size: 11px;
    padding: 9px 5px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">WALL<span>PIX</span></div>
  <p>O universo dos wallpapers</p>
</header>

<section class="hero">
  <h1>Personalize seu <span>mundo.</span></h1>
  <p>Encontre wallpapers incríveis para PC e celular.</p>

  <div class="search">
    <input id="search" placeholder="Pesquisar carros, animes, games...">
    <button onclick="render()">Buscar</button>
  </div>
</section>

<nav class="categories">
  <button class="active" onclick="filter('Todos',this)">Todos</button>
  <button onclick="filter('Carros',this)">🚗 Carros</button>
  <button onclick="filter('Anime',this)">⚡ Anime</button>
  <button onclick="filter('Games',this)">🎮 Games</button>
  <button onclick="filter('Natureza',this)">🌄 Natureza</button>
  <button onclick="filter('Abstrato',this)">🌌 Abstratos</button>
  <button onclick="showFavorites(this)">❤️ Favoritos</button>
</nav>

<main>
  <h2 class="section-title" id="sectionTitle">
    🔥 Wallpapers disponíveis
  </h2>

  <div class="gallery" id="gallery"></div>
  <div class="empty" id="empty">
    Nenhum wallpaper encontrado.
  </div>
</main>

<footer>
  <h2>WALLPIX</h2>
  <p>Transforme sua tela em algo extraordinário.</p>
  <p style="margin-top:15px">© 2026 WALLPIX</p>
</footer>

<script>

const wallpapers = [

{
 name:"BMW M4",
 category:"Carros",
 type:"PC",
 image:"https://images.unsplash.com/photo-1555215695-3004980ad54e?w=1200"
},

{
 name:"Porsche 911",
 category:"Carros",
 type:"PC",
 image:"https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=1200"
},

{
 name:"Lamborghini",
 category:"Carros",
 type:"Celular",
 image:"https://images.unsplash.com/photo-1544829099-b9a0c07fad1a?w=1200"
},

{
 name:"Carro Esportivo",
 category:"Carros",
 type:"PC",
 image:"https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=1200"
},

{
 name:"Nissan Skyline",
 category:"Carros",
 type:"Celular",
 image:"https://images.unsplash.com/photo-1511919884226-fd3cad34687c?w=1200"
},

{
 name:"Anime Japonês",
 category:"Anime",
 type:"Celular",
 image:"https://images.unsplash.com/photo-1578632767115-351597cf2477?w=1200"
},

{
 name:"Anime Neon",
 category:"Anime",
 type:"PC",
 image:"https://images.unsplash.com/photo-1614583225154-5fcdda07019e?w=1200"
},

{
 name:"Arte Anime",
 category:"Anime",
 type:"Celular",
 image:"https://images.unsplash.com/photo-1607604276583-eef5d076aa5f?w=1200"
},

{
 name:"Universo Gamer",
 category:"Games",
 type:"PC",
 image:"https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=1200"
},

{
 name:"Setup Gamer",
 category:"Games",
 type:"PC",
 image:"https://images.unsplash.com/photo-1593305841991-05c297ba4575?w=1200"
},

{
 name:"Montanhas",
 category:"Natureza",
 type:"PC",
 image:"https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1200"
},

{
 name:"Lago e Montanhas",
 category:"Natureza",
 type:"Celular",
 image:"https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1200"
},

{
 name:"Espaço Sideral",
 category:"Abstrato",
 type:"PC",
 image:"https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=1200"
},

{
 name:"Galáxia",
 category:"Abstrato",
 type:"Celular",
 image:"https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=1200"
}

];

let current = "Todos";
let favorites = JSON.parse(localStorage.getItem("wallpix_favorites") || "[]");
let onlyFavorites = false;

function render() {

 const gallery = document.getElementById("gallery");
 const search = document.getElementById("search").value.toLowerCase();

 gallery.innerHTML = "";

 const filtered = wallpapers.filter((w,index) => {

  const categoryMatch =
   current === "Todos" || w.category === current;

  const searchMatch =
   w.name.toLowerCase().includes(search) ||
   w.category.toLowerCase().includes(search) ||
   w.type.toLowerCase().includes(search);

  const favoriteMatch =
   !onlyFavorites || favorites.includes(index);

  return categoryMatch && searchMatch && favoriteMatch;

 });

 document.getElementById("empty").style.display =
  filtered.length ? "none" : "block";

 filtered.forEach(w => {

  const index = wallpapers.indexOf(w);

  const card = document.createElement("article");
  card.className = "wallpaper";

  const img = document.createElement("img");
  img.src = w.image;
  img.alt = w.name;
  img.loading = "lazy";

  img.onerror = () => {
   img.alt = "Imagem indisponível";
  };

  const info = document.createElement("div");
  info.className = "info";

  const title = document.createElement("h3");
  title.textContent = w.name;

  const description = document.createElement("p");
  description.textContent = w.category + " • " + w.type;

  const actions = document.createElement("div");
  actions.className = "actions";

  const download = document.createElement("a");
  download.className = "download";
  download.href = w.image;
  download.target = "_blank";
  download.rel = "noopener";
  download.textContent = "Ver / Baixar";

  const favorite = document.createElement("button");
  favorite.className = "favorite";
  favorite.textContent =
   favorites.includes(index) ? "♥" : "♡";

  favorite.onclick = () => toggleFavorite(index);

  actions.append(download, favorite);
  info.append(title, description, actions);
  card.append(img, info);

  gallery.appendChild(card);

 });

}

function filter(category, button) {

 current = category;
 onlyFavorites = false;

 document.querySelectorAll(".categories button")
 .forEach(b => b.classList.remove("active"));

 button.classList.add("active");

 document.getElementById("sectionTitle").textContent =
  category === "Todos" ? "🔥 Wallpapers disponíveis" :
  "✨ Wallpapers de " + category;

 render();

}

function toggleFavorite(index) {

 if (favorites.includes(index)) {
  favorites = favorites.filter(i => i !== index);
 } else {
  favorites.push(index);
 }

 localStorage.setItem(
  "wallpix_favorites",
  JSON.stringify(favorites)
 );

 render();

}

function showFavorites(button) {

 onlyFavorites = true;
 current = "Todos";

 document.querySelectorAll(".categories button")
 .forEach(b => b.classList.remove("active"));

 button.classList.add("active");

 document.getElementById("sectionTitle").textContent =
  "❤️ Meus favoritos";

 render();

}

document.getElementById("search")
.addEventListener("input", render);

render();

</script>

</body>
</html>
