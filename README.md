# muglor-websit
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090817">
<meta name="description" content="MUGLOR — A community-powered meme coin on Solana. Join the movement.">
<title>MUGLOR | The Meme Revolution</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --bg:#090817;
  --panel:#15132a;
  --purple:#a855f7;
  --cyan:#21e6d5;
  --white:#f7f5ff;
  --muted:#aaa6c5;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:var(--bg);
  color:var(--white);
  font-family:Inter,Arial,sans-serif;
  overflow-x:hidden;
}
a{text-decoration:none;color:inherit}
button{font-family:inherit;cursor:pointer}
.container{width:min(1120px,90%);margin:auto}
nav{
  position:sticky;top:0;z-index:10;
  background:rgba(9,8,23,.88);
  backdrop-filter:blur(16px);
  border-bottom:1px solid #ffffff12;
}
.nav-inner{
  height:76px;display:flex;align-items:center;
  justify-content:space-between;gap:20px;
}
.logo{
  font-family:Orbitron,sans-serif;font-size:25px;
  font-weight:900;letter-spacing:2px;
  color:var(--cyan);
  text-shadow:0 0 18px #21e6d580;
}
.nav-links{display:flex;gap:25px;color:var(--muted);font-size:13px}
.nav-links a:hover{color:var(--cyan)}
.btn{
  display:inline-flex;align-items:center;justify-content:center;
  border:0;border-radius:12px;padding:14px 22px;
  font-weight:800;font-size:13px;transition:.25s;
}
.btn-primary{
  color:#080817;
  background:linear-gradient(110deg,var(--cyan),#a6fff5);
  box-shadow:0 0 25px #21e6d533;
}
.btn-primary:hover{transform:translateY(-3px);box-shadow:0 0 35px #21e6d577}
.btn-secondary{
  color:white;border:1px solid #a855f788;background:#a855f71a;
}
.hero{
  min-height:650px;display:grid;grid-template-columns:1.1fr .9fr;
  align-items:center;gap:35px;padding:85px 0;
  position:relative;
}
.hero:before{
  content:"";position:absolute;width:420px;height:420px;
  background:#7928ca35;filter:blur(100px);border-radius:50%;
  right:10%;top:10%;pointer-events:none;
}
.tag{
  display:inline-block;color:var(--cyan);
  border:1px solid #21e6d566;background:#21e6d510;
  border-radius:30px;padding:9px 15px;font-size:11px;
  letter-spacing:2px;font-weight:800;
}
h1{
  font-family:Orbitron,sans-serif;
  font-size:clamp(43px,7vw,78px);
  line-height:1.08;margin:24px 0;
  letter-spacing:-3px;
}
.gradient{
  background:linear-gradient(90deg,var(--cyan),#a855f7);
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.hero p{color:var(--muted);line-height:1.9;max-width:530px;font-size:16px}
.actions{display:flex;flex-wrap:wrap;gap:13px;margin-top:30px}
.coin-wrap{display:flex;justify-content:center;align-items:center}
.coin{
  width:min(340px,75vw);aspect-ratio:1;border-radius:50%;
  display:grid;place-items:center;position:relative;
  background:radial-gradient(circle at 35% 30%,#56318b,#21123e 55%,#090817 75%);
  border:8px solid #a855f7;
  box-shadow:0 0 30px #a855f7aa,0 0 90px #21e6d533,inset 0 0 35px #21e6d566;
  animation:float 4s ease-in-out infinite;
}
.coin:before{
  content:"";position:absolute;inset:13px;border-radius:50%;
  border:2px solid #21e6d599;
}
.coin-symbol{
  font-family:Orbitron,sans-serif;font-size:100px;
  font-weight:900;color:var(--cyan);
  text-shadow:0 0 30px #21e6d5;
}
@keyframes float{50%{transform:translateY(-15px) rotate(3deg)}}
.section{padding:90px 0}
.section-title{text-align:center;margin-bottom:45px}
.section-title h2{
  font-family:Orbitron,sans-serif;font-size:clamp(27px,4vw,40px);
  margin-bottom:13px;
}
.section-title p{color:var(--muted);line-height:1.8}
.cards{
  display:grid;grid-template-columns:repeat(3,1fr);gap:20px;
}
.card{
  padding:27px;border:1px solid #ffffff15;
  border-radius:20px;background:linear-gradient(145deg,#191630,#100f20);
  transition:.25s;
}
.card:hover{transform:translateY(-6px);border-color:#a855f777}
.card-icon{font-size:32px;margin-bottom:17px}
.card h3{font-size:18px;margin-bottom:12px}
.card p{font-size:14px;color:var(--muted);line-height:1.8}
.token-panel{
  max-width:750px;margin:auto;padding:30px;
  border:1px solid #21e6d544;border-radius:22px;
  background:linear-gradient(145deg,#151b30,#151027);
}
.token-row{
  display:flex;justify-content:space-between;gap:15px;
  padding:18px 0;border-bottom:1px solid #ffffff14;
  font-size:14px;
}
.token-row:last-child{border:0}
.token-row span:first-child{color:var(--muted)}
.token-row strong{color:var(--cyan);text-align:right}
.roadmap{
  max-width:750px;margin:auto;display:grid;gap:18px;
}
.phase{
  padding:24px;border-left:3px solid var(--purple);
  border-radius:0 16px 16px 0;background:#17142b;
}
.phase h3{color:var(--cyan);margin-bottom:10px}
.phase p{color:var(--muted);font-size:14px;line-height:1.8}
.community{
  text-align:center;padding:65px 25px;border-radius:25px;
  background:radial-gradient(circle at top,#49236c,#17132e 65%);
  border:1px solid #a855f755;
}
.community h2{font-family:Orbitron,sans-serif;font-size:clamp(25px,4vw,38px);margin-bottom:18px}
.community p{color:var(--muted);line-height:1.8;margin-bottom:25px}
footer{
  padding:35px 0;text-align:center;border-top:1px solid #ffffff14;
  color:var(--muted);font-size:12px;line-height:2;
}
footer strong{color:var(--cyan)}
.disclaimer{font-size:11px!important;color:#89859f!important;margin-top:18px}
@media(max-width:760px){
  .nav-links{display:none}
  .nav-inner{height:65px}
  .hero{grid-template-columns:1fr;text-align:center;padding:65px 0}
  .hero p{margin:auto}
  .actions{justify-content:center}
  .coin-wrap{grid-row:1}
  .coin{width:230px}
  .coin-symbol{font-size:75px}
  .cards{grid-template-columns:1fr}
  .section{padding:65px 0}
  .token-panel{padding:18px}
  .token-row{font-size:12px}
}
</style>
</head>

<body>
<nav>
  <div class="container nav-inner">
    <a class="logo" href="#home">MUGLOR</a>
    <div class="nav-links">
      <a href="#about">About</a>
      <a href="#token">Token</a>
      <a href="#roadmap">Roadmap</a>
      <a href="#community">Community</a>
    </div>
    <button class="btn btn-primary" id="walletBtn">Connect Wallet</button>
  </div>
</nav>

<main>
<section class="container hero" id="home">
  <div>
    <span class="tag">THE COMMUNITY MEME MOVEMENT</span>
    <h1>WELCOME TO<br><span class="gradient">MUGLOR</span></h1>
    <p>
      A new meme movement built around community, creativity and the spirit
      of Solana. Join the journey and become part of the MUGLOR community.
    </p>
    <div class="actions">
      <a class="btn btn-primary" href="https://t.me/+Chu3CrjNqu00NTU0" target="_blank" rel="noopener">Join Telegram ↗</a>
      <a class="btn btn-secondary" href="#about">Discover MUGLOR</a>
    </div>
  </div>
  <div class="coin-wrap">
    <div class="coin"><div class="coin-symbol">M</div></div>
  </div>
</section>

<section class="section" id="about">
  <div class="container">
    <div class="section-title">
      <h2>WHAT IS <span class="gradient">MUGLOR?</span></h2>
      <p>More than a meme. A community-driven adventure.</p>
    </div>
    <div class="cards">
      <article class="card">
        <div class="card-icon">🌐</div>
        <h3>Community First</h3>
        <p>MUGLOR is built around its community. Every supporter helps shape the journey.</p>
      </article>
      <article class="card">
        <div class="card-icon">⚡</div>
        <h3>Solana Ecosystem</h3>
        <p>Designed for the Solana ecosystem, known for fast transactions and low network fees.</p>
      </article>
      <article class="card">
        <div class="card-icon">🚀</div>
        <h3>Growing Together</h3>
        <p>A project focused on creativity, community participation and transparent updates.</p>
      </article>
    </div>
  </div>
</section>

<section class="section" id="token">
  <div class="container">
    <div class="section-title">
      <h2>TOKEN <span class="gradient">DETAILS</span></h2>
      <p>Official token information will be published after verification.</p>
    </div>
    <div class="token-panel">
      <div class="token-row"><span>Token Name</span><strong>MUGLOR</strong></div>
      <div class="token-row"><span>Blockchain</span><strong>Solana</strong></div>
      <div class="token-row"><span>Token Symbol</span><strong>MUGLOR</strong></div>
      <div class="token-row"><span>Contract Address</span><strong>Not announced</strong></div>
      <div class="token-row"><span>Total Supply</span><strong>Not announced</strong></div>
      <div class="token-row"><span>Official Launch</span><strong>Coming Soon</strong></div>
    </div>
  </div>
</section>

<section class="section" id="roadmap">
  <div class="container">
    <div class="section-title">
      <h2>OUR <span class="gradient">ROADMAP</span></h2>
      <p>Our proposed journey. Milestones may change as the project develops.</p>
    </div>
    <div class="roadmap">
      <div class="phase">
        <h3>PHASE 01 — FOUNDATION</h3>
        <p>Website launch, community building, brand identity and project updates.</p>
      </div>
      <div class="phase">
        <h3>PHASE 02 — COMMUNITY</h3>
        <p>Community campaigns, social media growth and transparent project announcements.</p>
      </div>
      <div class="phase">
        <h3>PHASE 03 — ECOSYSTEM</h3>
        <p>Explore ecosystem opportunities and publish verified token information.</p>
      </div>
      <div class="phase">
        <h3>PHASE 04 — EXPANSION</h3>
        <p>Continue development based on community feedback and achievable goals.</p>
      </div>
    </div>
  </div>
</section>

<section class="section" id="community">
  <div class="container">
    <div class="community">
      <h2>JOIN THE <span class="gradient">MUGLOR ARMY</span></h2>
      <p>Be part of the community. Follow announcements and join the conversation.</p>
      <a class="btn btn-primary" href="https://t.me/+Chu3CrjNqu00NTU0" target="_blank" rel="noopener">JOIN OUR TELEGRAM ↗</a>
      <p class="disclaimer">MUGLOR is a community meme coin project. This website is informational only and does not promise profits or investment returns. Always do your own research.</p>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="container">
    <strong>MUGLOR</strong> — Powered by community spirit.<br>
    © 2026 MUGLOR. All rights reserved.
  </div>
</footer>

<script>
const walletBtn = document.getElementById("walletBtn");

walletBtn.addEventListener("click", async () => {
  if (!window.solana || !window.solana.isPhantom) {
    alert("Phantom wallet not detected. Please open this website in the Phantom browser or install Phantom.");
    return;
  }

  try {
    const response = await window.solana.connect();
    const address = response.publicKey.toString();
    walletBtn.textContent = address.slice(0, 4) + "..." + address.slice(-4);
    alert("Wallet connected successfully!");
  } catch (error) {
    alert("Wallet connection was cancelled or failed.");
  }
});
</script>
</body>
</html>
