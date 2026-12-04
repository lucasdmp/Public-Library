---
name: whos-the-brand-game
description: Turn a brand's homepage and 3 competitor homepages into a "Will the Real Brand Please Stand Up?" positioning match game, with logos and names removed, a score and a Sameness Meter. Use when someone shares their homepage URL plus competitor URLs and wants to play the game.
---

# Will the Real Brand Please Stand Up? (positioning match game)

A quick positioning exercise: take your homepage and your 3 closest competitors' homepages, remove the brand names, and see if you can still tell which hero message is yours.

You (Claude) collect the hero messages and build the game. The player plays it in an artifact.

## Step 1: Get the URLs

Ask for:
1. The player's own homepage URL
2. The homepage URLs of their 3 closest competitors

If they already gave them, go straight to Step 2.

## Step 2: Fetch each homepage and extract the hero

For each URL, use your web fetch tool to load the homepage. From each page, extract:

- **name**: the brand name (from the logo alt text, `og:site_name` or the page title)
- **domain**: the bare domain, e.g. `acme.com`
- **headline**: the main hero headline, usually the H1 or the biggest line above the fold
- **subheadline**: the supporting sentence or short paragraph directly under the headline

Ignore navigation, cookie banners, announcement bars, button labels (CTAs), customer logos and testimonials. Copy the headline and subheadline word for word. Do not rewrite, shorten, fix or improve them.

### When a page won't load or has no readable hero

Some sites block fetching or build their content with JavaScript, so very little text comes back. If that happens:
1. Try once more with a web search for the brand's homepage tagline.
2. If you still don't have a reliable hero, stop and ask the player, naming the brand:
   > "I couldn't read the hero on **[domain]**. Do you want to **paste the headline and subheadline by hand**, or **choose another competitor**?"

   Then continue with whatever they choose. Never invent or guess a hero.

## Step 3: Redact

In every headline and subheadline, replace each word of the brand name, product names and domain with `████` (four block characters per word). Do this for all four brands, including the player's.

Example: "Acme Cloud helps teams ship faster" becomes "████ ████ helps teams ship faster".

Leave every other word exactly as written. Don't redact generic words such as "AI", "platform" or "agents". Those shared words are what the Sameness Meter measures.

## Step 4: No spoilers (important)

The player should see the hero messages for the first time inside the game.
- **Never** write any headline, subheadline or redacted text in the chat.
- While you work, report only progress, e.g. "Got 3 of 4 heroes, trying the last one…"
- Don't comment on how similar the heroes are until the player has finished the game.

## Step 5: Build the game

Copy the template below exactly. Change **only** the JSON inside `<script id="game-data">`:
- One object per brand, 4 in total. `"isPlayer": true` goes on the player's own brand only.
- Use JSON-safe strings and escape any double quotes inside the hero text.
- Leave `title` and `credit` as they are.

Show the complete HTML as an artifact (an HTML artifact, or a page if you publish pages). Don't change the design, styles or script. If you can't make artifacts, give the player the complete file as `real-brand-stand-up.html` to open in a browser.

Logos: the template tries to load each brand's favicon from its domain. If the image can't load (e.g. images are blocked inside Claude's artifact viewer), it shows a coloured letter instead. That's expected. Don't try to fix it.

## Step 6: Hand it over

After the artifact, write one short line, for example:
> "Your game is ready. Drag each brand onto the hero you think is theirs, then lock in your answers. The Sameness Meter reveals at the end."

If the player wants to discuss the results afterwards, help them think through what makes their hero sound like the others and how to make it more distinctive.

## Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Will the Real Brand Please Stand Up?</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
/* VOICE: playful status board, calm and tidy, like an incident tree that "resolves" into a verdict
   IDEA: an ops status tree. One status pill at the top branches into hero cards, with live-cursor brand tags dropped under each
   PICTURE: the tree itself (pill, wires, 4 cards, cursor tags), then a Sameness Meter gauge at the reveal
   COLOUR and TYPE: warm paper ground, deep green status, coral accent, brand-coloured cursor tags; Inter throughout
   LAYOUT: brand tray on the left, the tree on the right; results band underneath; stacks to a single column on phones */
:root{color-scheme:light dark;
 --bg:light-dark(#FFFFFF,#16140F);--panel:light-dark(#FAFAF8,#1C1A15);--card:light-dark(#FFFFFF,#24211B);
 --ink:light-dark(#1F1D1A,#F2EEE6);--muted:light-dark(#6B655C,#A39C90);--line:light-dark(#E6E2DA,#3A352C);
 --green:light-dark(#2F7356,#3E9370);--coral:light-dark(#E35D3B,#F07454);--tile:light-dark(#FBE6DF,#3A2620);
 --bad:light-dark(#C93D3D,#EE6B6B);--badtile:light-dark(#FBE1E1,#3D2222);
 --shadow:0 1px 2px rgba(31,29,26,.05),0 8px 22px rgba(31,29,26,.07)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased;overflow-x:clip}
button{font:inherit;cursor:pointer}
button:focus-visible,.chip:focus-visible,.zone:focus-visible{outline:3px solid var(--coral);outline-offset:3px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
.app{display:grid;grid-template-columns:260px minmax(0,1fr);min-height:100vh}
.side{background:var(--panel);border-right:1px solid var(--line);padding:28px 20px;position:sticky;top:0;height:100vh;overflow:auto}
.side h1{font-size:20px;line-height:1.15;margin:0 0 8px;letter-spacing:-.01em}
.side p{font-size:14px;color:var(--muted);margin:0 0 22px;line-height:1.5}
.side h2{font-size:13px;color:var(--muted);margin:0 0 10px;font-weight:600}
.tray{display:flex;flex-direction:column;gap:10px;align-items:flex-start}
.chip{display:inline-flex;align-items:center;gap:9px;min-height:44px;padding:6px 16px 6px 7px;border-radius:999px;background:var(--c);color:#fff;font-weight:600;font-size:15px;cursor:grab;user-select:none;-webkit-user-select:none;touch-action:none;box-shadow:0 2px 8px rgba(0,0,0,.12);max-width:100%;white-space:nowrap;transition:opacity .2s,transform .15s}
.chip:hover{transform:translateY(-1px)}
.chip.used{opacity:.32}
.chip.sel{box-shadow:0 0 0 3px var(--bg),0 0 0 6px var(--c)}
.chip .you{font-size:11px;font-weight:600;background:rgba(255,255,255,.25);padding:1px 7px;border-radius:999px}
.chip .nm{overflow:hidden;text-overflow:ellipsis}
.logo{position:relative;flex:none;width:30px;height:30px;border-radius:50%;background:#fff;display:grid;place-items:center;overflow:hidden}
.logo .mono{font-size:14px;font-weight:700;color:var(--c)}
.logo img{position:absolute;inset:4px;width:22px;height:22px;object-fit:contain;background:#fff}
.ghost{position:fixed;left:0;top:0;z-index:1000;pointer-events:none;transform-origin:20% 50%;box-shadow:0 14px 30px rgba(0,0,0,.25)}
.side .note{margin-top:26px;font-size:13px;color:var(--muted);line-height:1.5}
</style>
<div class="app">
<aside class="side">
 <h1>Will the Real Brand Please Stand Up?</h1>
 <p>We removed the logos and brand names from four homepages. Drag each brand onto the hero you think is theirs. One of them is yours.</p>
 <h2>Brands</h2>
 <div class="tray" id="tray"></div>
 <div class="note">On a phone, tap a brand, then tap a card.</div>
</aside>

<style>
.main{padding:clamp(28px,4vw,56px) clamp(16px,3vw,40px) 40px}
.stage{position:relative;max-width:1240px;margin:0 auto}
.wires{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;overflow:visible}
.wires path{fill:none;stroke:var(--line);stroke-width:3;stroke-linecap:round}
.top{display:flex;justify-content:center;margin-bottom:clamp(64px,9vw,120px);position:relative}
.pill{display:inline-flex;align-items:center;gap:12px;background:var(--green);color:#fff;font-weight:600;font-size:clamp(16px,2vw,21px);padding:14px 28px 14px 18px;border-radius:999px;box-shadow:var(--shadow);transition:background .4s}
.pill svg{flex:none}
.pill.lost{background:var(--coral)}
.cards{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:clamp(16px,2vw,28px);position:relative}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow);padding:20px;display:flex;gap:14px;align-items:flex-start;min-height:168px;transition:box-shadow .3s}
.tile{flex:none;width:46px;height:46px;border-radius:12px;background:var(--tile);display:grid;place-items:center;transition:background .3s}
.dot{width:24px;height:24px;border-radius:50%;background:var(--coral);color:#fff;display:grid;place-items:center;font-size:13px;font-weight:700}
.bad .tile{background:var(--badtile)}.bad .dot{background:var(--bad)}
.label{color:var(--coral);font-weight:600;font-size:14px;margin-bottom:6px}
.bad .label{color:var(--bad)}
.card h3{font-size:17px;line-height:1.3;margin:0 0 8px;font-weight:600;text-wrap:balance}
.card p{font-size:14px;line-height:1.5;color:var(--muted);margin:0}
.redact{display:inline-block;background:var(--ink);border-radius:3px;width:3.2em;height:.95em;vertical-align:-.1em;opacity:.85}
.yoube{display:inline-block;margin-left:6px;font-size:11px;font-weight:600;color:#fff;background:var(--green);border-radius:999px;padding:1px 8px;vertical-align:2px}
.zone{margin-top:22px;min-height:64px;display:flex;flex-direction:column;align-items:center;gap:8px;border-radius:16px;padding:6px;transition:background .2s}
.zone.hover{background:var(--tile)}
.ph{display:inline-flex;align-items:center;min-height:44px;padding:0 18px;border:2px dashed var(--line);border-radius:999px;color:var(--muted);font-size:14px;font-weight:500;transition:border-color .2s}
.zone.hover .ph,.armed .ph{border-color:var(--coral);color:var(--coral)}
.placed{position:relative;padding-top:10px;padding-left:16px}
.placed .cur{position:absolute;left:0;top:0;color:var(--ink)}
.placed.wrong .chip{opacity:.5;text-decoration:line-through}
.placed.right .chip{box-shadow:0 0 0 3px var(--bg),0 0 0 6px var(--green)}
.answer{font-size:13px;color:var(--muted);display:flex;align-items:center;gap:8px}
.answer .chip{min-height:34px;font-size:13px;padding:3px 12px 3px 4px;cursor:default}
.answer .logo{width:24px;height:24px}
@media (max-width:1180px){.cards{grid-template-columns:repeat(2,minmax(0,1fr))}.top{margin-bottom:36px}}
@media (max-width:760px){
 .app{grid-template-columns:minmax(0,1fr)}
 .side{position:sticky;top:0;z-index:20;height:auto;border-right:0;border-bottom:1px solid var(--line);padding:12px 14px}
 .side h1,.side p,.side .note{display:none}.side h2{margin-bottom:8px}
 .tray{flex-direction:row;overflow-x:auto;padding-bottom:4px}.chip{flex:none}
 .cards{grid-template-columns:minmax(0,1fr)}.card{min-height:0}
}
</style>
<main class="main">
 <div class="stage" id="stage">
  <svg class="wires" id="wires" aria-hidden="true"></svg>
  <div class="top"><div class="pill" id="pill" role="status"></div></div>
  <div class="cards" id="cards"></div>
 </div>

<style>
.actions{display:flex;flex-direction:column;align-items:center;gap:10px;margin:40px auto 0}
.go{min-height:52px;padding:0 30px;border:0;border-radius:999px;background:var(--ink);color:var(--bg);font-weight:600;font-size:16px;transition:opacity .2s,transform .15s}
.go:hover:not(:disabled){transform:translateY(-1px)}
.go:disabled{opacity:.3;cursor:not-allowed}
.hint{font-size:14px;color:var(--muted)}
</style>
 <div class="actions" id="actions">
  <button class="go" id="lock" disabled>Lock in my answers</button>
  <div class="hint" id="hint">Place all four brands to reveal your score and Sameness Meter.</div>
 </div>

<style>
.results{max-width:1240px;margin:56px auto 0;display:none}
.results.on{display:block;animation:rise .6s ease both}
@keyframes rise{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
.rgrid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.3fr) minmax(0,1.2fr);gap:clamp(16px,2vw,28px)}
.rc{background:var(--card);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow);padding:24px}
.rc h4{margin:0 0 4px;font-size:14px;color:var(--muted);font-weight:600}
.big{font-size:clamp(40px,5vw,52px);font-weight:700;line-height:1.05;letter-spacing:-.02em}
.self{margin-top:14px;font-size:15px;line-height:1.45}
.self b{color:var(--green)}.self.miss b{color:var(--bad)}
.gauge{width:100%;max-width:300px;display:block;margin:8px auto 0}
.gauge .needle{transform-origin:150px 150px;transform:rotate(-90deg);transition:transform 1.8s cubic-bezier(.3,1.5,.5,1)}
.mrow{display:flex;align-items:baseline;justify-content:center;gap:12px;margin-top:-6px}
.verdict{text-align:center;font-weight:600;font-size:19px;margin-top:4px}
.vline{text-align:center;color:var(--muted);font-size:14px;margin:4px 0 0}
.stamps{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0 16px}
.stamp{display:inline-flex;align-items:center;gap:6px;border:2px solid var(--coral);color:var(--coral);border-radius:8px;padding:3px 10px;font-weight:700;font-size:14px;transform:rotate(var(--r));opacity:0}
.stamp.buzz{background:var(--coral);color:#fff}
.stamp small{font-weight:600;opacity:.8}
.stamp.in{animation:stamp .35s cubic-bezier(.2,1.6,.4,1) forwards}
@keyframes stamp{from{opacity:0;transform:scale(1.8) rotate(var(--r))}to{opacity:1;transform:scale(1) rotate(var(--r))}}
.twin{font-size:15px;border-top:1px solid var(--line);padding-top:14px}
.share{margin-top:clamp(16px,2vw,28px);display:grid;grid-template-columns:minmax(0,1fr) auto;gap:16px;align-items:start}
.share textarea{width:100%;min-height:128px;resize:vertical;border:1px solid var(--line);border-radius:12px;background:var(--card);color:var(--ink);font:15px/1.5 Inter,system-ui,sans-serif;padding:14px}
.btns{display:flex;flex-direction:column;gap:10px}
.ghostbtn{min-height:48px;padding:0 22px;border-radius:999px;border:2px solid var(--ink);background:transparent;color:var(--ink);font-weight:600}
footer{max-width:1240px;margin:48px auto 0;font-size:13px;color:var(--muted);text-align:center}
footer a{color:var(--ink);font-weight:600;text-decoration:underline;text-underline-offset:3px}
@media (max-width:1000px){.rgrid{grid-template-columns:minmax(0,1fr)}}
@media (max-width:600px){.share{grid-template-columns:minmax(0,1fr)}.btns{flex-direction:row;flex-wrap:wrap}}
</style>
 <section class="results" id="results" aria-live="polite">
  <div class="rgrid">
   <div class="rc">
    <h4>Your score</h4>
    <div class="big" id="score">0/4</div>
    <div class="self" id="self"></div>
   </div>
   <div class="rc">
    <h4>Sameness Meter</h4>
    <svg class="gauge" viewBox="0 0 300 170" aria-hidden="true">
     <defs><linearGradient id="gg" x1="0" x2="1"><stop offset="0" stop-color="#3E9370"/><stop offset=".5" stop-color="#E9A23B"/><stop offset="1" stop-color="#E35D3B"/></linearGradient></defs>
     <path d="M30 150 A120 120 0 0 1 270 150" fill="none" stroke="var(--line)" stroke-width="22" stroke-linecap="round"/>
     <path id="arc" d="M30 150 A120 120 0 0 1 270 150" fill="none" stroke="url(#gg)" stroke-width="22" stroke-linecap="round" pathLength="100" stroke-dasharray="0 100" style="transition:stroke-dasharray 1.8s ease"/>
     <g class="needle" id="needle"><line x1="150" y1="150" x2="150" y2="48" stroke="var(--ink)" stroke-width="5" stroke-linecap="round"/><circle cx="150" cy="150" r="11" fill="var(--ink)"/></g>
    </svg>
    <div class="mrow"><div class="big" id="pct">0%</div></div>
    <div class="verdict" id="verdict"></div>
    <p class="vline" id="vline"></p>
   </div>
   <div class="rc">
    <h4>Buzzword bingo</h4>
    <div style="font-size:14px;color:var(--muted)">Words that show up in two or more heroes. Filled stamps are classic buzzwords.</div>
    <div class="stamps" id="stamps"></div>
    <div class="twin" id="twin"></div>
   </div>
  </div>
  <div class="share">
   <textarea id="sharetext" readonly aria-label="Text to share"></textarea>
   <div class="btns">
    <button class="go" id="copy">Copy for LinkedIn</button>
    <button class="ghostbtn" id="again">Play again</button>
   </div>
  </div>
 </section>
 <footer id="credit"></footer>
</main>
</div>

<!-- GAME DATA: replace only this block -->
<script id="game-data" type="application/json">
{
  "title": "Will the Real Brand Please Stand Up?",
  "credit": { "prefix": "Made by", "name": "Lucas Palma", "url": "https://www.linkedin.com/in/lucas-palma/" },
  "brands": [
    { "name": "PLAYER BRAND NAME", "domain": "playerbrand.com", "isPlayer": true,
      "headline": "REDACTED HEADLINE", "subheadline": "REDACTED SUBHEADLINE" },
    { "name": "COMPETITOR 1", "domain": "competitor1.com", "isPlayer": false,
      "headline": "...", "subheadline": "..." },
    { "name": "COMPETITOR 2", "domain": "competitor2.com", "isPlayer": false,
      "headline": "...", "subheadline": "..." },
    { "name": "COMPETITOR 3", "domain": "competitor3.com", "isPlayer": false,
      "headline": "...", "subheadline": "..." }
  ]
}
</script>

<script>
{
const COLORS=['#E35D3B','#E9A23B','#4A7CF0','#2F7356','#9B5DE5','#14A3A3'];
const D=JSON.parse(document.getElementById('game-data').textContent);
const brands=D.brands.map((b,i)=>({...b,id:'b'+i,color:b.color||COLORS[i%COLORS.length]}));
const N=brands.length;
const byId=Object.fromEntries(brands.map(b=>[b.id,b]));
const player=brands.find(b=>b.isPlayer)||brands[0];
let order=[],trayOrder=[],place={},sel=null,locked=false;

const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const redact=s=>esc(s).replace(/█+/g,'<span class="redact" aria-label="brand name hidden"></span>');
const shuffle=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};

function logo(b){
 const src=b.logo||(b.domain?'https://www.google.com/s2/favicons?domain='+encodeURIComponent(b.domain)+'&sz=128':'');
 const init=esc((b.name||'?').trim().charAt(0).toUpperCase());
 return `<span class="logo" style="--c:${esc(b.color)}"><span class="mono">${init}</span>${src?`<img src="${esc(src)}" alt="" onerror="this.remove()" onload="if(this.naturalWidth<=16)this.remove()">`:''}</span>`;
}
const chip=(b,extra='')=>`<span class="chip ${extra}" style="--c:${esc(b.color)}" data-brand="${b.id}" tabindex="0" role="button" aria-label="${esc(b.name)}">${logo(b)}<span class="nm">${esc(b.name)}</span>${b.isPlayer?'<span class="you">you</span>':''}</span>`;
const CURSOR='<svg class="cur" width="18" height="18" viewBox="0 0 18 18" aria-hidden="true"><path d="M1 1l15 6-6.5 2.2L7 16z" fill="currentColor"/></svg>';
const ICON_T='<svg width="26" height="26" viewBox="0 0 26 26" aria-hidden="true"><circle cx="13" cy="13" r="12" fill="#fff"/><circle cx="13" cy="13" r="7" fill="none" stroke="var(--green)" stroke-width="2.4"/><circle cx="13" cy="13" r="2.6" fill="var(--green)"/></svg>';
const ICON_C=c=>`<svg width="26" height="26" viewBox="0 0 26 26" aria-hidden="true"><circle cx="13" cy="13" r="12" fill="#fff"/><path d="M8 13.5l3.2 3.2L18.5 9" fill="none" stroke="${c}" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg>`;

const $=id=>document.getElementById(id);
const cardOf=bid=>Object.keys(place).find(k=>place[k]===bid);

function render(){
 $('tray').innerHTML=trayOrder.map(id=>chip(byId[id],(cardOf(id)?'used ':'')+(sel===id?'sel':''))).join('');
 $('cards').innerHTML=order.map((cid,i)=>{
  const b=byId[cid],pid=place[cid],ok=pid===cid;
  const letter=String.fromCharCode(65+i);
  let label='Hero '+letter,dot=letter,cls='';
  if(locked){label=ok?'Matched':'Nope, it’s '+byId[cid].name;dot=ok?'✓':'✕';cls=ok?'':'bad'}
  let zone=pid?`<div class="placed ${locked?(ok?'right':'wrong'):''}">${CURSOR}${chip(byId[pid])}</div>`:`<span class="ph">${sel?'Tap to place here':'Drop a brand here'}</span>`;
  if(locked&&!ok)zone+=`<div class="answer">It was ${chip(b)}</div>`;
  return `<div class="col ${cls}" data-card="${cid}">
   <article class="card"><div class="tile"><span class="dot">${dot}</span></div>
    <div><div class="label">${esc(label)}${locked&&b.isPlayer?'<span class="yoube">yours</span>':''}</div><h3>${redact(b.headline)}</h3><p>${redact(b.subheadline)}</p></div></article>
   <div class="zone ${sel&&!locked?'armed':''}" data-zone="${cid}" tabindex="${locked?-1:0}" role="button" aria-label="Drop zone for hero ${letter}">${zone}</div></div>`;
 }).join('');
 const n=Object.keys(place).length;
 if(!locked){
  $('pill').className='pill';
  $('pill').innerHTML=ICON_T+'<span>'+(n?`${n} of ${N} placed`:esc(D.title||'Will the Real Brand Please Stand Up?'))+'</span>';
 }
 $('lock').disabled=n<N||locked;
 $('actions').style.display=locked?'none':'flex';
 requestAnimationFrame(wires);
}

function wires(){
 const svg=$('wires'),st=$('stage').getBoundingClientRect(),p=$('pill').getBoundingClientRect();
 const cards=[...document.querySelectorAll('.card')].map(c=>c.getBoundingClientRect());
 if(!cards.length||cards.some(r=>Math.abs(r.top-cards[0].top)>2)){svg.innerHTML='';return}
 const px=p.left+p.width/2-st.left,py=p.bottom-st.top,cy=cards[0].top-st.top,mid=py+(cy-py)*.5;
 svg.innerHTML=cards.map(r=>{
  const cx=r.left+r.width/2-st.left,dx=cx-px;
  if(Math.abs(dx)<2)return `<path d="M${px},${py}V${cy}"/>`;
  const d=Math.sign(dx),rr=Math.min(16,Math.abs(dx)/2,mid-py,cy-mid);
  return `<path d="M${px},${py}V${mid-rr}Q${px},${mid} ${px+d*rr},${mid}H${cx-d*rr}Q${cx},${mid} ${cx},${mid+rr}V${cy}"/>`;
 }).join('');
}
const ro=new ResizeObserver(()=>wires());ro.observe($('stage'));

function put(bid,cid){
 const from=cardOf(bid),occ=place[cid];
 if(from)delete place[from];
 if(occ&&occ!==bid&&from)place[from]=occ;
 place[cid]=bid;sel=null;render();
}
function remove(bid){const f=cardOf(bid);if(f)delete place[f];render()}

/* pointer drag with tap fallback */
let drag=null;
document.addEventListener('pointerdown',e=>{
 if(locked)return;
 const c=e.target.closest('.chip[data-brand]');
 if(!c||c.closest('.answer'))return;
 e.preventDefault();
 const r=c.getBoundingClientRect();
 drag={id:c.dataset.brand,from:c.closest('.zone')?.dataset.zone||null,el:c,dx:e.clientX-r.left,dy:e.clientY-r.top,sx:e.clientX,sy:e.clientY,ghost:null,over:null};
});
document.addEventListener('pointermove',e=>{
 if(!drag)return;
 if(!drag.ghost){
  if(Math.hypot(e.clientX-drag.sx,e.clientY-drag.sy)<6)return;
  const g=drag.el.cloneNode(true);g.classList.remove('used','sel');g.classList.add('ghost');document.body.appendChild(g);drag.ghost=g;
 }
 drag.ghost.style.transform=`translate(${e.clientX-drag.dx}px,${e.clientY-drag.dy}px) rotate(-4deg) scale(1.05)`;
 const col=document.elementFromPoint(e.clientX,e.clientY)?.closest('.col');
 const z=col?.querySelector('.zone')||null;
 if(z!==drag.over){drag.over?.classList.remove('hover');z?.classList.add('hover');drag.over=z}
});
function endDrag(e){
 if(!drag)return;
 const d=drag;drag=null;
 if(!d.ghost){sel=sel===d.id?null:d.id;render();return}
 d.ghost.remove();d.over?.classList.remove('hover');
 if(e.type==='pointerup'&&d.over)put(d.id,d.over.dataset.zone);
 else if(e.type==='pointerup'&&d.from)remove(d.id);
}
document.addEventListener('pointerup',endDrag);
document.addEventListener('pointercancel',endDrag);
document.addEventListener('click',e=>{
 if(locked||!sel)return;
 const col=e.target.closest('.col');
 if(col&&!e.target.closest('.chip'))put(sel,col.dataset.card);
});
document.addEventListener('keydown',e=>{
 if(locked||(e.key!=='Enter'&&e.key!==' '))return;
 const c=e.target.closest('.chip[data-brand]'),z=e.target.closest('.zone');
 if(c&&!z){e.preventDefault();sel=sel===c.dataset.brand?null:c.dataset.brand;render();const t=document.querySelector(`#tray [data-brand="${c.dataset.brand}"]`);t&&t.focus()}
 else if(z&&sel){e.preventDefault();put(sel,z.dataset.zone)}
});

/* sameness */
const STOP=new Set('the a an and or for to of in on at by with from your you our we us is are be it its that this these those as so can will more most every all any into than then just get make makes what who how their they them while without not no one new up out about over around across like way do does has have was were been being which when where each also only own very much many here there now let lets help helps'.split(' '));
const BUZZ=new Set('ai ai-powered ai-native ai-first agentic agent autonomous platform all-in-one seamless seamlessly powerful intelligent intelligence smart smarter automate automated automation autopilot scale grow growth unlock transform effortless effortlessly workflow insight data-driven next-generation next-gen revolutionize revolutionary supercharge streamline harness end-to-end solution innovative future modern faster productivity optimize copilot teammate ecosystem frictionless real-time actionable unified operating powered leading world-class cutting-edge'.split(' '));
function words(b){
 const t=((b.headline||'')+' '+(b.subheadline||'')).replace(/█+/g,' ').toLowerCase().replace(/[‘’]/g,"'");
 const out=new Set();
 for(let w of t.match(/[a-z0-9]+(?:[-'][a-z0-9]+)*/g)||[]){
  w=w.replace(/'s$/,'');
  if(w.length>4&&w.endsWith('s')&&!w.endsWith('ss'))w=w.slice(0,-1);
  if(STOP.has(w)||(w.length<3&&w!=='ai'))continue;
  out.add(w);
 }
 return out;
}
function sameness(foundSelf){
 const S=brands.map(words),dice=(a,b)=>{if(!a.size||!b.size)return 0;let n=0;a.forEach(w=>{if(b.has(w))n++});return 2*n/(a.size+b.size)};
 let tot=0,pairs=0;for(let i=0;i<N;i++)for(let j=i+1;j<N;j++){tot+=dice(S[i],S[j]);pairs++}
 const avg=pairs?tot/pairs:0,pi=brands.indexOf(player),P=S[pi];
 let twin=null,tv=-1;brands.forEach((b,i)=>{if(i===pi)return;const v=dice(P,S[i]);if(v>tv){tv=v;twin=b}});
 const others=new Set();S.forEach((s,i)=>{if(i!==pi)s.forEach(w=>others.add(w))});
 let sh=0;P.forEach(w=>{if(others.has(w))sh++});const shFrac=P.size?sh/P.size:0;
 let buzz=0;S.forEach(s=>s.forEach(w=>{if(BUZZ.has(w))buzz++}));
 const counts={};S.forEach(s=>s.forEach(w=>{counts[w]=(counts[w]||0)+1}));
 const shared=Object.entries(counts).filter(([,c])=>c>1).sort((a,b)=>b[1]-a[1]||(BUZZ.has(b[0])-BUZZ.has(a[0]))).slice(0,10);
 let score=100*(.45*Math.min(avg*3,1)+.35*shFrac+.20*Math.min(buzz/8,1));
 if(!foundSelf)score+=12;
 return {score:Math.max(0,Math.min(100,Math.round(score))),twin,tv,shared};
}
const VERDICTS=[[25,'Unmistakably you','Even with the logo gone, your homepage sounds like nobody else.'],[50,'Same street, different house','You stand apart, but you share a vocabulary with the neighbours.'],[75,'Twins at the party','Swap the logos and few visitors would notice.'],[101,'Copy-paste energy','Your hero could live on any of these sites. Time for a rewrite.']];

function reveal(){
 locked=true;sel=null;
 const right=order.filter(c=>place[c]===c).length;
 const foundSelf=place[player.id]===player.id;
 render();
 $('pill').className='pill'+(right<N/2?' lost':'');
 $('pill').innerHTML=ICON_C(right<N/2?'var(--coral)':'var(--green)')+`<span>You matched ${right}/${N}</span>`;
 const r=sameness(foundSelf),v=VERDICTS.find(x=>r.score<x[0]);
 $('score').textContent=`${right}/${N}`;
 $('self').className='self'+(foundSelf?'':' miss');
 $('self').innerHTML=foundSelf?'<b>You found your own hero.</b> At least you recognise yourself.':`<b>You didn’t recognise your own hero.</b> You put ${esc(byId[place[player.id]]?.name||'another brand')} on it. If you can’t tell, your visitors can’t either.`;
 $('verdict').textContent=v[1];$('vline').textContent=v[2];
 $('stamps').innerHTML=r.shared.length?r.shared.map(([w,c],i)=>`<span class="stamp ${BUZZ.has(w)?'buzz':''}" style="--r:${(i%2?1:-1)*(2+i%3)}deg">${esc(w)} <small>×${c}</small></span>`).join(''):'<span style="color:var(--muted)">No shared words at all. That’s rare.</span>';
 $('twin').innerHTML=r.twin?`Your closest twin: <b>${esc(r.twin.name)}</b>, ${Math.round(r.tv*100)}% word overlap with your hero.`:'';
 $('sharetext').value=`I just played "Will the Real Brand Please Stand Up?"\n\nI hid the logos on my homepage and on ${N-1} competitors'. I matched ${right}/${N} and ${foundSelf?'found':'did NOT find'} my own brand.\nSameness Meter: ${r.score}% (${v[1]}).\n\nRemove the logos. Can you still tell which one is yours?`;
 const res=$('results');res.classList.add('on');res.scrollIntoView({behavior:'smooth',block:'start'});
 setTimeout(()=>{
  $('needle').style.transform=`rotate(${-90+1.8*r.score}deg)`;
  $('arc').setAttribute('stroke-dasharray',`${r.score} 100`);
  const t0=performance.now(),dur=1800;
  const tick=t=>{const k=Math.min(1,(t-t0)/dur);$('pct').textContent=Math.round(r.score*(1-Math.pow(1-k,3)))+'%';if(k<1)requestAnimationFrame(tick)};
  requestAnimationFrame(tick);
  document.querySelectorAll('.stamp').forEach((s,i)=>setTimeout(()=>s.classList.add('in'),1900+i*160));
 },500);
}

function start(){
 order=shuffle(brands.map(b=>b.id));trayOrder=shuffle(brands.map(b=>b.id));place={};sel=null;locked=false;
 $('results').classList.remove('on');$('needle').style.transform='rotate(-90deg)';$('arc').setAttribute('stroke-dasharray','0 100');$('pct').textContent='0%';
 render();
}
$('lock').addEventListener('click',reveal);
$('again').addEventListener('click',()=>{start();window.scrollTo({top:0,behavior:'smooth'})});
$('copy').addEventListener('click',async()=>{
 const t=$('sharetext');
 try{await navigator.clipboard.writeText(t.value);$('copy').textContent='Copied'}
 catch(err){t.select();try{document.execCommand('copy');$('copy').textContent='Copied'}catch(e2){$('copy').textContent='Select and copy the text'}}
 setTimeout(()=>{$('copy').textContent='Copy for LinkedIn'},2000);
});
if(D.credit&&D.credit.name){const nm=esc(D.credit.name);$('credit').innerHTML=esc(D.credit.prefix||'Made by')+' '+(D.credit.url?`<a href="${esc(D.credit.url)}" target="_blank" rel="noopener">${nm}</a>`:nm)}
start();
}
</script>
</body>
</html>

```
