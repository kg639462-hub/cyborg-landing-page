```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CyborgX - Future Begins Here</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Orbitron',sans-serif;
}

body{
background:#050816;
color:white;
overflow-x:hidden;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 10%;
position:fixed;
width:100%;
top:0;
backdrop-filter:blur(10px);
background:rgba(0,0,0,0.4);
z-index:1000;
}

.logo{
font-size:1.8rem;
font-weight:700;
color:#00f7ff;
text-shadow:0 0 20px #00f7ff;
}

nav a{
margin-left:25px;
text-decoration:none;
color:white;
transition:.3s;
}

nav a:hover{
color:#00f7ff;
}

.hero{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
background:
linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.7)),
url('https://images.unsplash.com/photo-1518770660439-4636190af475?w=1600');
background-size:cover;
background-position:center;
}

.hero-content h1{
font-size:4rem;
color:#00f7ff;
text-shadow:0 0 25px #00f7ff;
}

.hero-content p{
margin:20px 0;
font-size:1.1rem;
max-width:700px;
}

.btn{
display:inline-block;
padding:15px 35px;
background:#00f7ff;
color:black;
text-decoration:none;
border-radius:30px;
font-weight:bold;
transition:.4s;
}

.btn:hover{
transform:scale(1.08);
box-shadow:0 0 30px #00f7ff;
}

section{
padding:90px 10%;
}

.title{
text-align:center;
font-size:2.5rem;
margin-bottom:50px;
color:#00f7ff;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:rgba(255,255,255,.05);
backdrop-filter:blur(10px);
padding:30px;
border-radius:20px;
border:1px solid rgba(0,247,255,.3);
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
box-shadow:0 0 25px #00f7ff;
}

.card h3{
margin-bottom:15px;
color:#00f7ff;
}

.contact{
text-align:center;
}

.contact input{
padding:15px;
width:300px;
max-width:90%;
border:none;
border-radius:30px;
margin-bottom:15px;
}

footer{
text-align:center;
padding:20px;
background:#02040f;
border-top:1px solid #00f7ff;
}

@media(max-width:768px){

.hero-content h1{
font-size:2.5rem;
}

nav{
display:none;
}

}
</style>
</head>

<body>

<header>
<div class="logo">CYBORG X</div>
<nav>
<a href="#">Home</a>
<a href="#features">Features</a>
<a href="#ai">AI</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">
<div class="hero-content">
<h1>WELCOME TO THE CYBORG ERA</h1>
<p>
Experience the future where Artificial Intelligence,
Human Enhancement and Robotics merge into one powerful ecosystem.
</p>
<a href="#features" class="btn">Explore Future</a>
</div>
</section>

<section id="features">
<h2 class="title">Future Technologies</h2>

<div class="cards">

<div class="card">
<h3>🤖 AI Intelligence</h3>
<p>Advanced machine learning systems driving autonomous decisions.</p>
</div>

<div class="card">
<h3>🦾 Cyber Enhancements</h3>
<p>Human-machine integration for superhuman capabilities.</p>
</div>

<div class="card">
<h3>🚀 Neural Networks</h3>
<p>Powerful cognitive systems inspired by the human brain.</p>
</div>

</div>
</section>

<section id="ai">
<h2 class="title">Why CyborgX?</h2>

<div class="cards">

<div class="card">
<h3>Future Ready</h3>
<p>Designed for next-generation innovation and smart automation.</p>
</div>

<div class="card">
<h3>Secure Systems</h3>
<p>Cyber-security powered by AI-driven protection layers.</p>
</div>

<div class="card">
<h3>Global Network</h3>
<p>Connected intelligence across devices and digital ecosystems.</p>
</div>

</div>
</section>

<section id="contact" class="contact">
<h2 class="title">Join The Revolution</h2>

<input type="email" placeholder="Enter Email"><br>

<a href="#" class="btn">Register Now</a>
</section>

<footer>
<p>© 2026 CyborgX | Designed for Techfest Submission</p>
</footer>

</body>
</html>
```
