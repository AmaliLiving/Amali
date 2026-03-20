<!DOCTYPE html>
<html lang="it">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>AMALI Living</title>

<meta name="description" content="AMALI Living - Case vacanze e immobili">

<meta http-equiv="X-Content-Type-Options" content="nosniff">
<meta http-equiv="X-Frame-Options" content="DENY">
<meta http-equiv="X-XSS-Protection" content="1; mode=block">

<style>

body{
font-family:Arial;
margin:0;
background:#f2f2f2;
}

header{
background:#0f766e;
color:white;
padding:40px;
text-align:center;
}

header h1{
margin:0;
font-size:40px;
}

.container{
max-width:1200px;
margin:auto;
padding:40px;
}

.search{
width:100%;
padding:12px;
font-size:16px;
margin-bottom:30px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.card{
background:white;
border-radius:10px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

.card img{
width:100%;
height:200px;
object-fit:cover;
}

.card-content{
padding:20px;
}

button{
background:#14b8a6;
border:none;
padding:12px 18px;
color:white;
border-radius:6px;
cursor:pointer;
}

button:hover{
background:#0ea5a4;
}

.section{
margin-top:60px;
text-align:center;
}

footer{
background:#134e4a;
color:white;
text-align:center;
padding:30px;
margin-top:60px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:16px;
border-radius:50%;
text-decoration:none;
font-weight:bold;
}

.email{
margin-top:10px;
}

</style>

</head>

<body>

<header>

<h1>AMALI Living</h1>
<p>Holiday Homes & Property</p>

</header>

<div class="container">

<input class="search" id="search" placeholder="Cerca casa o città">

<div class="grid" id="houses"></div>

<div class="section">

<h2>Inserisci la tua casa</h2>

<p>Se sei proprietario puoi proporre la tua casa.</p>

<a href="https://forms.google.com">
<button>Inserisci casa</button>
</a>

</div>

</div>

<a class="whatsapp" href="https://wa.me/34600000000">WA</a>

<footer>

<p>AMALI Living</p>

<p class="email">
Email: amaliliving@email.com
</p>

<p>
WhatsApp: +34 600000000
</p>

</footer>

<script>

const houses=[

{
name:"Villa Mare Ibiza",
price:"120€ notte",
description:"Villa con piscina vicino al mare",
image:"https://images.unsplash.com/photo-1564013799919-ab600027ffc6",
contact:"https://wa.me/34600000000",
pay:"https://paylink.example.com/villaibiza"
},

{
name:"Casa Relax Tenerife",
price:"90€ notte",
description:"Casa tranquilla vicino alla spiaggia",
image:"https://images.unsplash.com/photo-1600585154340-be6161a56a0c",
contact:"https://wa.me/34600000000",
pay:"https://paylink.example.com/casatenerife"
},

{
name:"Villa Costa Brava",
price:"150€ notte",
description:"Villa moderna con vista mare",
image:"https://images.unsplash.com/photo-1572120360610-d971b9d7767c",
contact:"https://wa.me/34600000000",
pay:"https://paylink.example.com/villacostabrava"
},

{
name:"Appartamento Barcellona",
price:"210000€",
description:"Appartamento moderno in centro città",
image:"https://images.unsplash.com/photo-1501183638710-841dd1904471",
contact:"mailto:amaliliving@email.com",
pay:"#"
}

];

const container=document.getElementById("houses");

function showHouses(list){

container.innerHTML="";

list.forEach(house=>{

const card=document.createElement("div");

card.className="card";

card.innerHTML=`

<img src="${house.image}">

<div class="card-content">

<h3>${house.name}</h3>

<p>${house.price}</p>

<p>${house.description}</p>

<a href="${house.contact}">
<button>Contatta</button>
</a>

<br><br>

<a href="${house.pay}">
<button>Paga / Prenota</button>
</a>

</div>

`;

container.appendChild(card);

});

}

showHouses(houses);

document.getElementById("search").addEventListener("keyup",function(){

const value=this.value.toLowerCase();

const filtered=houses.filter(h=>h.name.toLowerCase().includes(value));

showHouses(filtered);

});

</script>

</body>

</html>
