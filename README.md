# para-nataly
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Nataly ❤️</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background: url("noche_luna_flores.png") no-repeat center center fixed;
    background-size: cover;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    text-align:center;
    color:white;
}

/* Oscurecer fondo */
body::before{
    content:"";
    position:absolute;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.55);
    z-index:-1;
}

.container{
    background:rgba(255,255,255,0.15);
    backdrop-filter:blur(15px);
    padding:25px;
    border-radius:20px;
    width:90%;
    max-width:400px;
    box-shadow:0 8px 30px rgba(0,0,0,0.6);
}

/* Nombre */
.nombre{
    font-size:28px;
    font-weight:bold;
    margin-bottom:10px;
    animation: brillo 2s infinite alternate;
}

@keyframes brillo{
    from{letter-spacing:1px;}
    to{letter-spacing:4px;}
}

/* Foto */
.foto-principal{
    width:160px;
    height:160px;
    object-fit:cover;
    border-radius:50%;
    border:4px solid white;
    margin:15px 0;
}

/* Flores */
.flores{
    width:130px;
    border-radius:15px;
    margin-top:10px;
    box-shadow:0 5px 15px rgba(0,0,0,0.4);
}

/* Botón */
button{
    margin-top:15px;
    padding:10px 20px;
    border:none;
    border-radius:25px;
    background:white;
    color:#ff4e8a;
    font-weight:bold;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    transform:scale(1.05);
}

/* Corazones */
.corazon{
    position:absolute;
    font-size:18px;
    opacity:0.7;
    animation:flotar linear infinite;
}

@keyframes flotar{
    0%{transform:translateY(100vh);opacity:0;}
    50%{opacity:0.8;}
    100%{transform:translateY(-10vh);opacity:0;}
}
</style>
</head>

<body>

<div class="container">

<div class="nombre">Nataly ❤️</div>

<img src="foto_principal.png" class="foto-principal">

<p>
Groserota, TE QUIERO UN MONTÓN oiss 💕  
<br><br>
Gracias por haber aparecido esa mañana y haberme dado una confianza que no pensé tener con ninguna otra persona.
<br><br>
Me encanta tu forma de ser y todo lo que eres.
</p>

<img src="flores_rosadas.png" class="flores">

<br>

<button onclick="abrirMusica()">🎵 
Te dedico está canción</button>

</div>

<script>

/* Música */
function abrirMusica(){
    window.open("https://youtu.be/keXMvMaVSWI?si=aa6bdCaLlgPhDSXJ", "_blank");
}

/* Corazones flotando */
for(let i=0;i<25;i++){
    let c=document.createElement("div");
    c.classList.add("corazon");
    c.innerHTML="❤️";
    c.style.left=Math.random()*100+"vw";
    c.style.animationDuration=(Math.random()*4+3)+"s";
    document.body.appendChild(c);
}
</script>

</body>
</html>
