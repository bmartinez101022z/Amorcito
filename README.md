# Amorcito
Aniverdario
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex, nofollow">
<title>Para mi amorcito</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&family=Great+Vibes&display=swap">
<style>
:root{--crema:#fbf5ec;--rosa:#ecd0cc;--vino:#6e1f35;--tinta:#43282c}
*{box-sizing:border-box;margin:0}
body{background:var(--crema);color:var(--tinta);font:500 21px/1.6 "Cormorant Garamond",Georgia,serif}
body.cerrado{overflow:hidden}
button{font:inherit;color:inherit;cursor:pointer}
h1,h2,.mano{font-family:"Great Vibes",cursive;font-weight:400;line-height:1.2}
h2{font-size:2.7rem;color:var(--vino);text-align:center;margin-bottom:32px}
#portada{position:fixed;inset:0;z-index:9;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;text-align:center;padding:24px 24px 64px;color:#fff6ea;background:linear-gradient(#2a0d1420 25%,#2a0d14f2 85%),url("92a3d1041c8721dbb49bc8ee0c9ee3769c9f52e1.jpeg") center/cover,url("portada.jpg") center/cover,url("portada.jpeg") center/cover,#4a1a26;transition:opacity 1.2s,visibility 1.2s}
#portada.abierta{opacity:0;visibility:hidden}
#portada h1{font-size:3.4rem}
#portada p{margin:8px 0 24px}
.boton{background:var(--vino);color:#fff6ea;border:1px solid #e5b98a;border-radius:40px;padding:12px 30px}
section{padding:76px 20px}
section:nth-of-type(even){background:#f6e6e1}
.caja{max-width:760px;margin:auto;opacity:0;transform:translateY(30px);transition:opacity 1s,transform 1s}
.caja.visible{opacity:1;transform:none}
.papel{background:#fffdf8;border:1px solid #e6d3bd;padding:38px 26px;box-shadow:0 12px 34px #6e1f3524}
.papel p{margin-bottom:18px}
.papel .mano{font-size:2.1rem;color:var(--vino);margin:0}
#fotos{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:26px}
figure{background:#fff;padding:12px 12px 16px;box-shadow:0 8px 22px #43282c26}
figure img{display:block;width:100%;aspect-ratio:4/5;object-fit:cover;background:var(--rosa)}
figcaption{text-align:center;margin-top:10px;font-style:italic}
figcaption small{display:block;color:#8a5a62}
.cancion{margin-bottom:36px}
.cancion h3{font-size:1.4rem;color:var(--vino)}
.cancion p{margin-bottom:12px}
iframe{width:100%;height:152px;border:0;border-radius:12px}
#contador{text-align:center;font-size:1.4rem;margin-bottom:32px}
#linea{border-left:2px solid #c98d92;margin-left:8px;padding-left:28px}
.momento{position:relative;margin-bottom:36px}
.momento::before{content:"";position:absolute;left:-36px;top:10px;width:14px;height:14px;border-radius:50%;background:var(--vino)}
.momento small{color:#8a4654;font-style:italic;font-size:1rem}
.momento h3{font-size:1.5rem;color:var(--vino);line-height:1.2}
#razones{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px}
.razon{min-height:160px;padding:16px;border:0;border-radius:10px;background:var(--vino);color:#fff6ea;line-height:1.35;transition:background .5s,color .5s}
.razon.vista{background:#fff;color:var(--tinta);box-shadow:0 6px 20px #6e1f3524}
#sorpresa{text-align:center}
#sobre{width:260px;height:165px;border:0;border-radius:6px;background:#e8c9a4;position:relative;overflow:hidden;box-shadow:0 14px 34px #43282c44}
#sobre::before{content:"";position:absolute;inset:0;background:#d6ae83;clip-path:polygon(0 0,100% 0,50% 62%)}
#sobre span{position:absolute;left:50%;top:60%;width:56px;height:56px;line-height:56px;border-radius:50%;transform:translate(-50%,-50%);background:var(--vino);color:#fff6ea;font-size:26px}
#mensaje{animation:aparecer 1.4s}
@keyframes aparecer{from{opacity:0;transform:translateY(30px)}}
[hidden]{display:none!important}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
</style>
</head>
<body class="cerrado">
<div id="portada">
  <h1 id="titulo"></h1>
  <p id="subtitulo"></p>
  <button class="boton" id="abrir">Abrir mi carta</button>
</div>
<main>
  <section><div class="caja"><h2>Una carta para ti</h2>
    <div class="papel"><p class="mano" id="saludo"></p><br><div id="texto"></div><p class="mano" id="firma"></p></div>
  </div></section>
  <section><div class="caja"><h2>Nuestra historia en fotografías</h2><div id="fotos"></div></div></section>
  <section><div class="caja"><h2>Canciones que me recuerdan a ti</h2><div id="canciones"></div></div></section>
  <section><div class="caja"><h2>365 días de nosotros</h2><p id="contador"></p><div id="linea"></div></div></section>
  <section><div class="caja"><h2>Pequeñas razones por las que te amo</h2><div id="razones"></div></div></section>
  <section id="sorpresa"><div class="caja"><h2>Una última cosa…</h2>
    <button id="sobre" aria-label="Abrir la sorpresa final"><span>♥</span></button>
    <div id="mensaje" class="papel" hidden></div>
  </div></section>
</main>
<script>
const datos = {
  titulo: "Para mi amorcito",
  subtitulo: "Un año de nosotros",
  inicio: "2025-12-27",
  saludo: "Amorcito:",
  carta: [
    "Quise juntar en un solo lugar un pedacito de lo que hemos vivido este año, para que puedas volver a él cuando quieras.",
    "Al ver nuestras fotos me di cuenta de algo: mis mejores días de este año te tienen a ti. En la playa, viendo el atardecer abrazados. Bajo las luces del Salvador del Mundo. En un desayuno, tomados de la mano sobre la mesa.",
    "Gracias por estar en los días grandes. Estuviste a mi lado cuando me gradué, cuando recibí mi reconocimiento y cuando cumplí años. Esos logros se sintieron más bonitos porque pude voltear y encontrarte ahí.",
    "Pero también gracias por los días sencillos: por caminar conmigo, por apoyar tu cabeza en mi hombro, por esos besos en la mejilla que me hacen sonreír sin querer.",
    "No sé todo lo que viene, pero sé con quién quiero vivirlo. Quiero más atardeceres, más desayunos y más fotos contigo."
  ],
  firma: "Con todo mi amor, Brandon",
  fotos: [
    { archivo: "IMG_6521.jpeg", texto: "Tu lugar favorito: mi hombro", fecha: "" },
    { archivo: "7ef24784-146a-40ff-98a7-cbef52dca301.jpeg", texto: "El atardecer y tú", fecha: "Agosto" },
    { archivo: "5730a4a7-1c93-4e6f-acd2-fc87751af2ce.jpeg", texto: "De tu mano, a donde sea", fecha: "" },
    { archivo: "67ef5eee-169b-4cb6-9309-7e49171a7eb8.jpeg", texto: "Celebrando juntos", fecha: "Septiembre" },
    { archivo: "350b82d8-3f1d-4e54-9ea4-0bd48fb1abc4.jpeg", texto: "Mi graduación, contigo a mi lado", fecha: "" },
    { archivo: "IMG_8345.jpeg", texto: "Hasta combinamos", fecha: "" },
    { archivo: "IMG_8665.jpeg", texto: "La ciudad de fondo, tú conmigo", fecha: "" },
    { archivo: "IMG_8668.jpeg", texto: "Un beso con vista a la ciudad", fecha: "" },
    { archivo: "IMG_8816.jpeg", texto: "Esa sonrisa tuya", fecha: "" },
    { archivo: "IMG_8906.jpeg", texto: "Mis 25, contigo", fecha: "15 de octubre" },
    { archivo: "IMG_9014.jpeg", texto: "Un beso y este cielo", fecha: "" },
    { archivo: "IMG_9041.jpeg", texto: "Borrosa, pero de mis favoritas", fecha: "" },
    { archivo: "IMG_9112.jpeg", texto: "Una noche en el centro", fecha: "" },
    { archivo: "IMG_9149.jpeg", texto: "Tú y yo entre tanto verde", fecha: "" },
    { archivo: "IMG_9421.jpeg", texto: "Luces, Navidad y nosotros", fecha: "4 de diciembre" },
    { archivo: "IMG_9423.jpeg", texto: "El mejor regalo de esa noche", fecha: "4 de diciembre" },
    { archivo: "IMG_9570.jpeg", texto: "Otra noche de lucitas", fecha: "" },
    { archivo: "IMG_0006.jpeg", texto: "La mejor vista del lugar", fecha: "24 de diciembre" },
    { archivo: "8a1fed1d-ca17-4e85-862d-b57761a36f62.jpeg", texto: "Café, sol y tu mano", fecha: "24 de diciembre" },
    { archivo: "e3f0ea0c-b4bf-4392-bca1-92d26d91eeee.jpeg", texto: "Nosotros", fecha: "24 de diciembre", pos: "80% center" }
  ],
  canciones: [
    { nombre: "Contigo Aprendí · Armando Manzanero", motivo: "Por todo lo que he descubierto a tu lado.", id: "1WpVNGu96nRoVeeUNthWkt" },
    { nombre: "Mi Persona Favorita · Alejandro Sanz", motivo: "El título ya dice quién eres para mí.", id: "3eB9M6owEHwk4nNrZRNUwd" },
    { nombre: "Eres Tú · Morat", motivo: "Por si alguna vez te preguntas quién.", id: "7493NC66pNTxxU5Uc6nsDm" },
    { nombre: "Mi Suerte · Morat", motivo: "Porque haberte encontrado fue la mía.", id: "2kVtMvrlcK5SRxZvdHgTzn" },
    { nombre: "San Lucas · Kevin Kaarl", motivo: "Para escucharla juntos, sin prisa.", id: "3aZxnqYFM8UI2jLgUD3B2a" }
  ],
  momentos: [
    { fecha: "27 de diciembre de 2025", titulo: "El día que empezamos", texto: "Aquí comenzó mi historia favorita: la nuestra." },
    { fecha: "14 de febrero", titulo: "Nuestro primer San Valentín", texto: "Un día para celebrar el amor, y yo ya tenía con quién." },
    { fecha: "25 de febrero", titulo: "Tu cumpleaños", texto: "El día en que celebro que existes." },
    { fecha: "Vacaciones de agosto", titulo: "Dos días de playa", texto: "El mar, el atardecer y tú. No me hacía falta nada más." },
    { fecha: "15 de agosto", titulo: "Un día solo nuestro", texto: "Hay recuerdos que no necesitan explicación. Este lo guardamos tú y yo." },
    { fecha: "15 de octubre", titulo: "Mi cumpleaños", texto: "Pedí un deseo, aunque ya te tenía a mi lado." },
    { fecha: "4 de diciembre", titulo: "Las luces del Salvador del Mundo", texto: "Miles de luces, y yo viéndote a ti." },
    { fecha: "24 de diciembre", titulo: "Desayuno y regalos", texto: "La ciudad a nuestros pies y tu mano en la mía." },
    { fecha: "27 de diciembre de 2026", titulo: "Nuestro primer año", texto: "365 días después, te sigo eligiendo." }
  ],
  razones: [
    "Por tus besos en la mejilla",
    "Porque celebras mis logros como si fueran tuyos",
    "Porque siempre buscas mi mano",
    "Porque te encargas de que tengamos fotos de todo",
    "Por cómo apoyas tu cabeza en mi hombro",
    "Por esa sonrisa que me desarma",
    "Porque haces especial hasta un desayuno",
    "Porque a tu lado me siento en casa"
  ],
  sorpresa: [
    "Si llegaste hasta aquí, quiero que sepas algo:",
    "De todos los lugares a los que fuimos este año, mi favorito siempre fue a tu lado.",
    "Si pudiera volver a aquel 27 de diciembre, te elegiría otra vez.",
    "Feliz primer aniversario, amorcito. Esto apenas comienza."
  ]
};

const $ = id => document.getElementById(id);
const crear = (tag, texto = "", clase = "") => {
  const e = document.createElement(tag);
  e.textContent = texto;
  if (clase) e.className = clase;
  return e;
};
["titulo", "subtitulo", "saludo", "firma"].forEach(k => $(k).textContent = datos[k]);
datos.carta.forEach(t => $("texto").append(crear("p", t)));
datos.sorpresa.forEach(t => $("mensaje").append(crear("p", t)));

datos.fotos.forEach(f => {
  const fig = crear("figure"), img = crear("img"), pie = crear("figcaption", f.texto);
  const base = f.archivo.replace(/\.\w+$/, "");
  const otras = [".jpg", ".JPG", ".JPEG", ".png", ".PNG"];
  img.alt = f.texto;
  if (f.pos) img.style.objectPosition = f.pos;
  img.onerror = () => otras.length ? img.src = base + otras.shift() : fig.remove();
  img.src = f.archivo;
  if (f.fecha) pie.append(crear("small", f.fecha));
  fig.append(img, pie);
  $("fotos").append(fig);
});

datos.canciones.forEach(c => {
  const d = crear("div", "", "cancion"), r = crear("iframe");
  r.src = "https://open.spotify.com/embed/track/" + c.id;
  r.title = c.nombre;
  r.allow = "encrypted-media";
  d.append(crear("h3", c.nombre), crear("p", c.motivo), r);
  $("canciones").append(d);
});

datos.momentos.forEach(m => {
  const d = crear("div", "", "momento");
  d.append(crear("small", m.fecha), crear("h3", m.titulo), crear("p", m.texto));
  $("linea").append(d);
});

const [a, m, d] = datos.inicio.split("-").map(Number), h = new Date();
const dias = Math.round((Date.UTC(h.getFullYear(), h.getMonth(), h.getDate()) - Date.UTC(a, m - 1, d)) / 864e5);
$("contador").textContent = "Hoy llevamos " + dias + " días juntos";

datos.razones.forEach((r, i) => {
  const b = crear("button", "♥ Razón " + (i + 1), "razon");
  b.onclick = () => { b.textContent = r; b.classList.add("vista"); };
  $("razones").append(b);
});

$("sobre").onclick = () => { $("sobre").hidden = true; $("mensaje").hidden = false; };

const observador = new IntersectionObserver(lista => lista.forEach(e => {
  if (e.isIntersecting) { e.target.classList.add("visible"); observador.unobserve(e.target); }
}), { threshold: 0.01 });

$("abrir").onclick = () => {
  $("portada").classList.add("abierta");
  document.body.classList.remove("cerrado");
  document.querySelectorAll(".caja").forEach(c => observador.observe(c));
};
</script>
</body>
</html>
