<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Manzanillo, Colima</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:linear-gradient(180deg,#0077b6,#00b4d8);
color:white;
transition:.4s;
}

body.light{
background:#eef8ff;
color:#111;
}

.hero{
text-align:center;
padding:100px 20px;
}

.hero h1{
font-size:clamp(2.5rem,8vw,5rem);
margin-bottom:10px;
}

.hero p{
font-size:1.2rem;
margin-bottom:20px;
}

#themeBtn{
padding:12px 25px;
border:none;
border-radius:30px;
cursor:pointer;
font-size:1rem;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
padding:50px 8%;
}

.card{
background:rgba(255,255,255,.15);
padding:25px;
border-radius:20px;
backdrop-filter:blur(10px);
transition:.3s;
}

.card:hover{
transform:translateY(-8px);
}

.stats{
display:flex;
justify-content:center;
gap:40px;
flex-wrap:wrap;
padding:60px 20px;
}

.stat{
text-align:center;
}

.stat h2{
font-size:3rem;
}

footer{
text-align:center;
padding:30px;
margin-top:40px;
}
</style>

</head>
<body>

<header class="hero">
<h1>🌴 Manzanillo, Colima</h1>
<p>La Puerta del Pacífico Mexicano</p>
<button id="themeBtn">🌙 Cambiar tema</button>
</header>

<section class="cards">

<div class="card">
<h2>🏖️ Playas</h2>
<p>Miramar, Santiago y La Audiencia son algunas de las playas más visitadas.</p>
</div>

<div class="card">
<h2>🚢 Puerto</h2>
<p>El puerto de Manzanillo es uno de los más importantes de México.</p>
</div>

<div class="card">
<h2>🎣 Pez Vela</h2>
<p>Uno de los símbolos más reconocidos de la ciudad.</p>
</div>

</section>

<section class="stats">

<div class="stat">
<h2 id="playas">0</h2>
<p>Playas</p>
</div>

<div class="stat">
<h2 id="atractivos">0</h2>
<p>Atractivos</p>
</div>

<div class="stat">
<h2 id="dias">0</h2>
<p>Días soleados al año</p>
</div>

</section>

<footer>
<p>Manzanillo • Colima • México 🌊</p>
</footer>

<script>
const themeBtn = document.getElementById("themeBtn");

themeBtn.addEventListener("click", () => {
document.body.classList.toggle("light");
});

function contador(id, objetivo, velocidad){

let actual = 0;

const intervalo = setInterval(() => {

actual++;

document.getElementById(id).textContent = actual;

if(actual >= objetivo){
clearInterval(intervalo);
}

}, velocidad);

}

contador("playas",15,80);
contador("atractivos",25,50);
contador("dias",320,5);
</script>

</body>
</html>
