<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mehran Mirzaee | Web Developer</title>
<style>
:root{
  --bg:#020b22; --panel:#061735; --cyan:#08c9f4; --blue:#0877f5;
  --white:#f5f8ff; --muted:#c9d6ec; --line:rgba(0,198,255,.65);
}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--white)}
body{display:grid;place-items:center;overflow-x:hidden}
.banner{
  position:relative; isolation:isolate; width:min(100%,2048px); aspect-ratio:2048/768;
  min-height:560px; overflow:hidden;
  background:
    radial-gradient(ellipse at 2% 48%,rgba(0,114,255,.48),transparent 25%),
    radial-gradient(ellipse at 88% 73%,rgba(0,102,255,.34),transparent 25%),
    linear-gradient(110deg,#06265b 0%,#03132f 23%,#020b20 53%,#031638 100%);
}
.banner:before{
  content:"";position:absolute;inset:0;z-index:-1;opacity:.34;
  background:repeating-linear-gradient(130deg,transparent 0 82px,rgba(0,115,255,.22) 84px 104px,transparent 108px 160px);
  clip-path:polygon(0 0,36% 0,12% 100%,0 100%);
}
.banner:after{
  content:"";position:absolute;inset:auto 0 0;height:18%;z-index:-1;
  background:linear-gradient(180deg,transparent,rgba(0,117,255,.18));
  border-top:1px solid rgba(0,175,255,.3);
}
.world{
  position:absolute;right:2%;top:1%;width:35%;height:43%;opacity:.23;
  background-image:radial-gradient(circle,#13aaff 1.8px,transparent 2.2px);
  background-size:10px 10px;
  clip-path:polygon(5% 13%,17% 5%,29% 14%,34% 30%,27% 44%,33% 59%,20% 67%,12% 52%,3% 42%,0 25%,40% 3%,55% 9%,61% 23%,74% 14%,91% 19%,100% 37%,91% 51%,77% 55%,71% 75%,57% 70%,49% 52%,42% 42%,39% 23%);
}
.content{
  position:absolute;left:25.5%;right:21%;top:15%;height:72%;
  display:flex;flex-direction:column;align-items:center;text-align:center;
}
.name{margin:0;font-size:clamp(36px,5.7vw,118px);line-height:1.04;font-weight:800;font-style:italic;letter-spacing:-3px;white-space:nowrap}
.name span{color:var(--cyan)}
.role{display:flex;align-items:center;gap:22px;margin-top:12px;font-size:clamp(20px,2.4vw,48px);letter-spacing:3px}
.code-mark{font-weight:800;color:var(--cyan);font-size:1.15em;letter-spacing:-5px}
.role .divider{height:1.1em;width:2px;background:#dcecff;opacity:.8}
.motto{display:flex;align-items:center;gap:24px;width:75%;margin:20px auto 28px;color:#d9e7fa;font-size:clamp(10px,1.15vw,23px);letter-spacing:.55em;white-space:nowrap}
.motto:before,.motto:after{content:"";height:1px;flex:1;background:var(--cyan);box-shadow:0 0 8px var(--cyan)}
.motto b{color:var(--cyan);padding:0 5px}
.skill-groups{display:grid;grid-template-columns:1fr 1fr;gap:28px;width:100%;align-items:start}
.group{min-width:0}
.group:first-child{border-right:1px solid rgba(0,205,255,.65);padding-right:25px}
.group:last-child{padding-left:0}
.group-title{
  display:inline-flex;align-items:center;gap:12px;padding:8px 18px;margin-bottom:12px;
  border:1px solid var(--cyan);border-radius:24px;background:rgba(0,80,150,.22);
  font-size:clamp(12px,1.25vw,24px);white-space:nowrap;
}
.group-title .mini{font-size:1.35em;color:var(--cyan)}
.skills{display:grid;grid-template-columns:repeat(4,1fr);gap:7px}
.group:last-child .skills{grid-template-columns:repeat(5,1fr)}
.skill{
  min-width:0;padding:10px 3px 8px;border:1px solid rgba(0,158,255,.5);border-radius:24px 24px 8px 8px;
  background:linear-gradient(145deg,rgba(5,30,66,.94),rgba(2,12,32,.96));
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:7px;
  box-shadow:inset 0 0 16px rgba(0,120,255,.08);
}
.logo{height:48px;display:grid;place-items:center;font-size:39px;font-weight:800;line-height:1}
.logo.python{color:#ffd447;text-shadow:-7px -5px 0 #258bd4}
.logo.js{color:#121a2a;background:#f7d52d;border-radius:6px;width:48px;height:48px;font-size:25px}
.logo.sql{color:#238de0}
.logo.cpp{color:#58b7ff}
.logo.html{color:#ff6330}
.logo.css{color:#339bff}
.logo.react{color:#39e4ff}
.logo.node{color:#79d35b}
.skill small{font-size:clamp(10px,.95vw,19px);font-weight:600;white-space:nowrap}
.left-scene{position:absolute;left:0;top:10%;width:25%;height:83%}
.shelf{position:absolute;left:34%;top:10%;width:30%;height:47%;border:10px solid rgba(0,53,121,.7);border-bottom-width:15px;background:linear-gradient(90deg,rgba(4,26,65,.4),rgba(0,0,0,.4));box-shadow:0 0 28px #003b91}
.shelf:before{content:"";position:absolute;left:0;right:0;top:56%;height:12px;background:#082c68}
.plant{position:absolute;left:0;bottom:5%;width:28%;height:57%}
.plant:before{content:"";position:absolute;bottom:0;left:20%;width:65%;height:27%;border-radius:5px 5px 18px 18px;background:linear-gradient(90deg,#d9e7f2,#7294b9,#eaf5ff);box-shadow:0 10px 20px #000}
.leaf{position:absolute;bottom:25%;left:44%;width:23%;height:42%;border-radius:100% 0 100% 0;background:linear-gradient(120deg,#1d9a54,#053b35);transform-origin:bottom}
.leaf:nth-child(1){transform:rotate(-54deg);left:20%;height:39%}
.leaf:nth-child(2){transform:rotate(35deg);left:56%;height:44%}
.leaf:nth-child(3){transform:rotate(-8deg);left:40%;height:53%}
.leaf:nth-child(4){transform:rotate(-85deg);left:3%;height:30%}
.lamp{position:absolute;left:7%;top:5%;width:43%;height:35%}
.lamp .stem{position:absolute;left:10%;top:17%;width:7px;height:70%;background:#172d50;transform:rotate(53deg);transform-origin:top;border-radius:8px}
.lamp .arm{position:absolute;left:9%;top:15%;width:70%;height:7px;background:#172d50;transform:rotate(-16deg);border-radius:8px}
.lamp .shade{position:absolute;right:0;top:18%;width:52%;height:35%;border-radius:8px 8px 50% 50%;background:linear-gradient(100deg,#152f55,#45658d);box-shadow:0 5px 15px #000}
.lamp .shade:after{content:"";position:absolute;left:5%;right:5%;bottom:-5px;height:9px;border-radius:50%;background:#fff5d8;box-shadow:0 0 18px #fff}
.laptop{
  position:absolute;left:24%;bottom:3%;width:72%;height:45%;transform:skewY(7deg);
}
.laptop .screen{position:absolute;left:0;top:0;width:69%;height:83%;border:9px solid #142b4c;border-bottom:15px solid #203e67;border-radius:12px 12px 5px 5px;background:linear-gradient(140deg,#061a3a,#020a1e);transform:skewY(-7deg);box-shadow:0 10px 22px #000}
.laptop .screen:after{content:"</>";position:absolute;left:35%;top:35%;font-size:clamp(22px,3vw,60px);font-weight:bold;color:#00d9ff;text-shadow:0 0 12px #00aaff}
.laptop .base{position:absolute;left:-4%;bottom:4%;width:100%;height:13%;background:linear-gradient(#8da8c4,#263e5e 55%,#0a1a33);clip-path:polygon(0 0,76% 0,100% 75%,12% 100%);border-radius:3px}
.right-scene{position:absolute;right:0;top:0;width:22%;height:100%}
.big-code{position:absolute;right:8%;top:38%;font-size:clamp(65px,10vw,190px);font-weight:800;letter-spacing:-.13em;color:#00caff;text-shadow:0 0 8px #00aaff,0 0 28px #006dff}
.portal{position:absolute;right:10%;bottom:13%;width:82%;height:11%;border-radius:50%;border:7px solid #087dff;box-shadow:0 0 18px #00bfff,inset 0 0 18px #00aaff;background:radial-gradient(ellipse,#06d9ff 0%,#0060d8 22%,#041a48 65%,transparent 70%)}
.portal:before{content:"";position:absolute;inset:-22px 10%;border:3px solid rgba(0,191,255,.65);border-radius:50%;filter:blur(2px)}
.floor{position:absolute;left:0;right:0;bottom:15%;height:2px;background:linear-gradient(90deg,transparent,#00aaff,transparent);box-shadow:0 0 16px #007bff}
.footer{
  position:absolute;left:28%;right:3%;bottom:3%;height:10%;display:flex;align-items:center;justify-content:space-between;
  gap:12px;color:#f0f5ff;font-size:clamp(10px,1.05vw,21px)
}
.traits{display:flex;align-items:center;gap:clamp(10px,1.5vw,30px);white-space:nowrap}
.trait{display:flex;align-items:center;gap:10px}
.trait .symbol{font-size:1.8em;color:#e8f4ff}
.separator{height:36px;width:1px;background:#e6f4ff;opacity:.8}
.socials{display:flex;gap:10px;align-items:center;padding-left:22px;border-left:1px solid var(--cyan)}
.social{width:clamp(30px,3vw,62px);height:clamp(30px,3vw,62px);border:2px solid #e8f5ff;border-radius:50%;display:grid;place-items:center;font-size:clamp(13px,1.5vw,29px);font-weight:bold}
@media(max-width:900px){
 .banner{aspect-ratio:auto;min-height:900px}
 .left-scene{width:25%;height:55%;top:15%}
 .content{left:20%;right:8%;top:9%;height:65%}
 .right-scene{width:18%;opacity:.65}
 .name{font-size:clamp(32px,6vw,58px);letter-spacing:-1px}
 .role{font-size:clamp(18px,3vw,28px)}
 .motto{margin:14px auto 20px}
 .skill-groups{gap:12px}
 .group:first-child{padding-right:10px}
 .skills{gap:4px}
 .skill{border-radius:14px 14px 6px 6px;padding:8px 2px}
 .logo{height:34px;font-size:28px}
 .logo.js{width:35px;height:35px;font-size:19px}
 .footer{left:5%;right:5%;bottom:2%;height:13%;justify-content:center;flex-wrap:wrap}
 .traits{justify-content:center;flex-wrap:wrap}
 .socials{border-left:0;padding-left:0}
 .big-code{right:1%;top:43%}
}
@media(max-width:560px){
 .banner{min-height:1000px}
 .left-scene{opacity:.28;width:38%;top:35%;height:35%}
 .right-scene{opacity:.32;width:27%}
 .content{left:4%;right:4%;top:8%;height:73%}
 .name{font-size:clamp(30px,8vw,46px)}
 .role{gap:12px;font-size:20px}
 .motto{width:95%;letter-spacing:.22em;font-size:11px}
 .skill-groups{grid-template-columns:1fr;gap:16px}
 .group:first-child{border-right:0;border-bottom:1px solid var(--line);padding:0 0 14px}
 .group-title{font-size:15px}
 .skills,.group:last-child .skills{grid-template-columns:repeat(4,1fr)}
 .group:last-child .skills .skill:last-child{grid-column:auto}
 .skill small{font-size:12px}
 .footer{bottom:1%;height:15%;font-size:12px}
 .traits{gap:8px}
 .trait{gap:5px}
 .separator{height:22px}
 .social{width:34px;height:34px}
}
</style>
</head>
<body>
<main class="banner">
  <div class="world"></div>
  <div class="left-scene" aria-hidden="true">
    <div class="shelf"></div>
    <div class="lamp"><i class="stem"></i><i class="arm"></i><i class="shade"></i></div>
    <div class="plant"><i class="leaf"></i><i class="leaf"></i><i class="leaf"></i><i class="leaf"></i></div>
    <div class="laptop"><div class="screen"></div><div class="base"></div></div>
  </div>

  <section class="content">
    <h1 class="name">Mehran <span>Mirzaee</span></h1>
    <div class="role"><span class="code-mark">&lt;/&gt;</span><i class="divider"></i><span>Web Developer</span></div>
    <div class="motto">Build <b>•</b> Code <b>•</b> Innovate</div>

    <div class="skill-groups">
      <section class="group">
        <div class="group-title"><span class="mini">▱</span> Programming Languages</div>
        <div class="skills">
          <div class="skill"><span class="logo python">●</span><small>Python</small></div>
          <div class="skill"><span class="logo js">JS</span><small>JavaScript</small></div>
          <div class="skill"><span class="logo sql">▤</span><small>SQL</small></div>
          <div class="skill"><span class="logo cpp">C+</span><small>C++</small></div>
        </div>
      </section>
      <section class="group">
        <div class="group-title"><span class="mini">&lt;/&gt;</span> Frontend &amp; Backend</div>
        <div class="skills">
          <div class="skill"><span class="logo html">▰</span><small>HTML</small></div>
          <div class="skill"><span class="logo css">▰</span><small>CSS</small></div>
          <div class="skill"><span class="logo js">JS</span><small>JavaScript</small></div>
          <div class="skill"><span class="logo react">✳</span><small>React</small></div>
          <div class="skill"><span class="logo node">⬡</span><small>Node.js</small></div>
        </div>
      </section>
    </div>
  </section>

  <div class="right-scene" aria-hidden="true">
    <div class="big-code">&lt;/&gt;</div>
    <div class="portal"></div>
  </div>
  <div class="floor"></div>

  <footer class="footer">
    <div class="traits">
      <div class="trait"><span class="symbol">♧</span>Problem Solving</div>
      <i class="separator"></i>
      <div class="trait"><span class="symbol">♙</span>Creative Thinking</div>
      <i class="separator"></i>
      <div class="trait"><span class="symbol">▥</span>Continuous Learning</div>
    </div>
    <div class="socials" aria-label="Social links">
      <span class="social">●</span><span class="social">in</span><span class="social">▶</span><span class="social">➤</span>
    </div>
  </footer>
</main>
</body>
</html>
