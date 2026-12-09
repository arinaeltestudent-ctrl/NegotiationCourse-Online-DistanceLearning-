
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Negotiating Across Cultures</title>
<meta name="claude:search" content="A complete short online HR course website about cross-cultural negotiation. Eleven pages: home, five lesson modules with study cards and instant-feedback quizzes, a final readiness check, assessment details, community, teacher contact and help. Teal and sand colours, plain English. Also called an e-learning site or course microsite.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800&family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
<style>
/* Layout: sticky top bar, hero band per page, lesson pages = side step list + content column. */
:root{
  --bg:#F5EFE6; --surface:#ffffff; --ink:#1d2b2e; --muted:#46565a; --line:#e3d9c9; --soft:#F5EFE6;
  --brand:#1F5F6B; --on-brand:#ffffff; --accent:#1F5F6B; --cta:#C2410C; --on-cta:#ffffff;
  --a:#2F6FB5; --on-a:#ffffff; --b:#D9822B; --on-b:#1d2b2e;
  --ok-bg:#e3f1e8; --ok-bd:#2a7a4b; --bad-bg:#fbe9dd; --bad-bd:#C2410C; --head:#1F5F6B; --on-head:#fff;
  --f-head:'Montserrat',system-ui,sans-serif; --f-body:'Open Sans',system-ui,sans-serif;
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){
  --bg:#121a1c; --surface:#1b2629; --ink:#ece6da; --muted:#b3bfc0; --line:#2f3d40; --soft:#223033;
  --brand:#16434b; --accent:#7fcbd6; --cta:#E4572E; --on-cta:#1a0f0a;
  --a:#7aa9e0; --on-a:#0f1a2a; --b:#E8A04E; --on-b:#1d1405;
  --ok-bg:#17301f; --ok-bd:#5cc489; --bad-bg:#3a1d12; --bad-bd:#f08a5d; --head:#2b7482; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#121a1c; --surface:#1b2629; --ink:#ece6da; --muted:#b3bfc0; --line:#2f3d40; --soft:#223033;
  --brand:#16434b; --accent:#7fcbd6; --cta:#E4572E; --on-cta:#1a0f0a;
  --a:#7aa9e0; --on-a:#0f1a2a; --b:#E8A04E; --on-b:#1d1405;
  --ok-bg:#17301f; --ok-bd:#5cc489; --bad-bg:#3a1d12; --bad-bd:#f08a5d; --head:#2b7482; color-scheme:dark}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--ink);font-family:var(--f-body);font-size:17px;line-height:1.6;margin:0}
h1,h2,h3,h4{font-family:var(--f-head);margin:0;line-height:1.25;text-wrap:balance}
p{margin:0 0 .8em}
a{color:var(--accent)}
:focus-visible{outline:3px solid var(--cta);outline-offset:2px}
.wrap{max-width:1120px;margin:0 auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.skip{position:absolute;left:-999px;top:0;background:var(--cta);color:var(--on-cta);padding:10px 14px;z-index:50}
.skip:focus{left:8px}
/* top bar */
header.top{background:var(--surface);border-bottom:1px solid var(--line);position:sticky;top:env(safe-area-inset-top,0px);z-index:20}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--surface);z-index:21}
.bar{display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:60px;flex-wrap:wrap}
.brand{font-family:var(--f-head);font-weight:800;color:var(--accent);font-size:18px;text-decoration:none;padding:8px 0}
.menu-btn{display:none;font:600 15px var(--f-body);background:none;border:2px solid var(--accent);color:var(--accent);border-radius:8px;padding:8px 14px;min-height:44px;cursor:pointer}
nav.main{display:flex;align-items:center;gap:6px;flex-wrap:wrap}
nav.main a.nl,nav.main button.nl{font:600 15px var(--f-body);color:var(--ink);text-decoration:none;background:none;border:0;padding:10px 12px;min-height:44px;cursor:pointer;border-radius:8px}
nav.main a.nl:hover,nav.main button.nl:hover{background:var(--soft)}
nav.main [aria-current="page"],nav.main .on{color:var(--accent);box-shadow:inset 0 -3px 0 var(--accent)}
.dd{position:relative}
.dd-list{display:none;position:absolute;right:0;top:100%;background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:6px;min-width:250px;box-shadow:0 8px 24px rgba(0,0,0,.14)}
.dd.open .dd-list{display:block}
.dd-list a{display:block;padding:10px 12px;color:var(--ink);text-decoration:none;font-size:15px;border-radius:6px}
.dd-list a:hover{background:var(--soft)}
.dd-list a[aria-current="page"]{color:var(--accent);font-weight:700}
@media(max-width:820px){
  .menu-btn{display:inline-block}
  nav.main{display:none;width:100%;flex-direction:column;align-items:stretch;padding-bottom:12px}
  nav.main.open{display:flex}
  .dd-list{position:static;box-shadow:none;border:0;padding:0 0 0 14px}
  nav.main a.nl,nav.main button.nl{text-align:left}
}
/* hero */
.hero{background:var(--brand);color:var(--on-brand)}
.hero .wrap{padding-block:44px;display:flex;flex-direction:column;gap:10px}
.hero h1{font-size:clamp(28px,5vw,40px);font-weight:800}
.hero .crumb{font-size:14px;opacity:.85}
.hero .sub{font-size:19px}
.hero.big .wrap{padding-block:64px;flex-direction:row;flex-wrap:wrap;gap:40px;align-items:center}
.hero.big h1{font-size:clamp(32px,6vw,48px)}
.eyebrow{font:700 13px var(--f-head);letter-spacing:.09em;text-transform:uppercase}
.btn{display:inline-block;font:700 15px var(--f-head);text-decoration:none;padding:13px 24px;border-radius:8px;border:2px solid transparent;cursor:pointer;min-height:44px}
.btn.cta{background:var(--cta);color:var(--on-cta)}
.btn.light{background:#fff;color:#1F5F6B}
.btn.ghost{border-color:currentColor;background:none;color:inherit}
.btn.line{border-color:var(--accent);color:var(--accent);background:none}
.btn.small{padding:8px 16px;font-size:14px}
.row{display:flex;flex-wrap:wrap;gap:12px}
/* content */
main{padding-block:32px 56px;display:flex;flex-direction:column;gap:24px}
.lesson{display:flex;flex-wrap:wrap;gap:28px;align-items:flex-start}
.side{flex:1 1 230px;max-width:290px;min-width:0;background:var(--surface);border-radius:12px;padding:18px;position:sticky;top:calc(80px + env(safe-area-inset-top,0px))}
.side h2{font-size:15px;color:var(--accent);margin-bottom:8px}
.side a{display:block;padding:8px 6px;font-size:15px;text-decoration:none;border-radius:6px;min-height:40px}
.side a:hover{background:var(--soft)}
.side .time{font-size:14px;color:var(--muted);margin-top:8px}
@media(max-width:820px){.side{position:static;max-width:none;flex-basis:100%}}
.col{flex:999 1 560px;min-width:0;display:flex;flex-direction:column;gap:20px}
.card{background:var(--surface);border-radius:12px;padding:26px}
.step{scroll-margin-top:calc(90px + env(safe-area-inset-top,0px))}
.step>h2,.card>h2{font-size:22px;display:flex;gap:12px;align-items:center;margin-bottom:14px;color:var(--ink)}
.num{font:800 16px var(--f-head);background:var(--brand);color:#fff;border-radius:99px;min-width:34px;height:34px;display:inline-flex;align-items:center;justify-content:center}
h3{font-size:18px;margin:18px 0 8px;color:var(--accent)}
h3:first-child{margin-top:0}
ul,ol{margin:0 0 .8em;padding-left:1.3em}
li{margin-bottom:.3em}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr));gap:16px}
.tile{background:var(--surface);border-radius:12px;padding:22px;border-top:6px solid var(--brand);display:flex;flex-direction:column;gap:6px}
.tile .big{font:800 32px var(--f-head);color:var(--accent)}
.tile h3{margin:0;color:var(--ink);font-size:18px}
a.mod{text-decoration:none;color:var(--ink);background:var(--surface);border-radius:12px;padding:18px;display:flex;flex-direction:column;gap:6px;border:2px solid transparent;min-width:0}
a.mod:hover{border-color:var(--accent)}
a.mod b{font-family:var(--f-head);font-size:17px;line-height:1.3}
.mins{font:700 13px var(--f-head);color:var(--accent)}
.chip{display:inline-block;font:700 12px var(--f-head);padding:3px 10px;border-radius:99px;align-self:flex-start}
.chip.a{background:var(--a);color:var(--on-a)}
.chip.b{background:var(--b);color:var(--on-b)}
.note{background:var(--soft);border-radius:10px;padding:14px 16px;font-size:16px}
.note.warm{border:2px dashed var(--accent)}
.what{border-left:0;background:var(--soft);border-radius:10px;padding:14px 16px}
.what b:first-child,.note b:first-child{color:var(--accent)}
.case{background:var(--soft);border-radius:10px;padding:16px 18px;margin-bottom:12px}
.case b.t{font-family:var(--f-head);display:block;margin-bottom:4px}
.src{font-size:14px;color:var(--muted)}
.scroll{overflow-x:auto;margin-bottom:14px}
table{border-collapse:collapse;width:100%;min-width:560px;font-size:15px;line-height:1.5}
th,td{padding:11px 13px;text-align:left;vertical-align:top;border-bottom:1px solid var(--line)}
th{background:var(--head);color:var(--on-head);font:700 14px var(--f-head)}
th.a{background:var(--a);color:var(--on-a)} th.b{background:var(--b);color:var(--on-b)}
tbody th{background:var(--soft);color:var(--ink);font-weight:700}
.vid{display:flex;flex-wrap:wrap;gap:16px;align-items:center;background:var(--soft);border-radius:12px;padding:14px;margin-bottom:14px}
.vid .frame{flex:1 1 260px;aspect-ratio:16/9;max-width:100%;background:#25363a;color:#e8e2d6;border-radius:10px;display:flex;align-items:center;justify-content:center;text-align:center;padding:14px;font-size:14px}
.vid .meta{flex:1 1 260px;min-width:0;font-size:15px}
.vid .meta b{font-family:var(--f-head);display:block;margin-bottom:4px}
.flow{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,150px),1fr));gap:10px;counter-reset:f;margin-bottom:12px}
.flow div{background:var(--soft);border-radius:10px;padding:12px;font-size:15px;counter-increment:f}
.flow div::before{content:counter(f);display:inline-flex;align-items:center;justify-content:center;width:26px;height:26px;border-radius:99px;background:var(--brand);color:#fff;font:700 13px var(--f-head);margin-right:8px}
textarea,input[type=text]{width:100%;font:16px var(--f-body);color:var(--ink);background:var(--surface);border:2px solid var(--line);border-radius:8px;padding:10px 12px}
textarea{min-height:80px;resize:vertical}
label.l{display:block;font-weight:700;font-size:15px;margin:12px 0 4px}
.saved{font-size:13px;color:var(--muted)}
/* cards */
.deck{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,210px),1fr));gap:12px}
.fc{font:inherit;text-align:left;border:2px solid var(--accent);background:var(--surface);color:var(--ink);border-radius:12px;padding:16px;min-height:130px;cursor:pointer;display:flex;flex-direction:column;gap:8px;justify-content:space-between}
.fc .k{font:700 12px var(--f-head);letter-spacing:.06em;text-transform:uppercase;color:var(--accent)}
.fc .tx{font-size:16px;line-height:1.45}
.fc.flip{background:var(--brand);color:#fff;border-color:var(--brand)}
.fc.flip .k{color:#cfe6ea}
.fc .hint{font-size:13px;color:var(--muted)}
.fc.flip .hint{color:#cfe6ea}
/* quiz */
.q{border:1px solid var(--line);border-radius:12px;padding:18px;margin-bottom:14px;background:var(--surface)}
.q .qt{font-weight:700;margin-bottom:10px}
.opts{display:flex;flex-direction:column;gap:8px}
.opt{font:16px var(--f-body);text-align:left;color:var(--ink);background:var(--surface);border:2px solid var(--line);border-radius:8px;padding:11px 14px;min-height:44px;cursor:pointer}
.opt:hover:not(:disabled){border-color:var(--accent)}
.opt:disabled{cursor:default}
.opt.right{background:var(--ok-bg);border-color:var(--ok-bd)}
.opt.wrong{background:var(--bad-bg);border-color:var(--bad-bd)}
.fb{margin-top:10px;border-radius:10px;padding:12px 14px;font-size:16px}
.fb.ok{background:var(--ok-bg);border:2px solid var(--ok-bd)}
.fb.no{background:var(--bad-bg);border:2px solid var(--bad-bd)}
.score{font:800 20px var(--f-head);padding:14px 0}
.checks{list-style:none;padding:0}
.checks li{display:flex;gap:10px;align-items:flex-start}
.checks input{margin-top:6px;width:20px;height:20px;flex:none}
.pager{display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between}
footer.foot{background:#1d2b2e;color:#e8e2d6;font-size:14px;margin-top:auto}
footer.foot .wrap{padding-block:26px;display:flex;flex-wrap:wrap;gap:12px 32px;justify-content:space-between}
footer.foot a{color:#9fd7df}
.tbc{background:var(--b);color:var(--on-b);font:700 12px var(--f-head);padding:2px 8px;border-radius:6px;white-space:nowrap}
.theme{font:600 14px var(--f-body);background:none;border:2px solid var(--line);color:var(--ink);border-radius:8px;padding:8px 12px;min-height:44px;cursor:pointer}
@media(prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}
</style>

</head>
<body>
<a class="skip" href="#content">Skip to content</a>
<header class="top"><div class="wrap bar">
  <a class="brand" href="#home">Negotiating Across Cultures</a>
  <button class="menu-btn" id="menuBtn" aria-expanded="false" aria-controls="mainNav">Menu</button>
  <nav class="main" id="mainNav" aria-label="Main">
    <a class="nl" href="#home" data-r="home">Home</a>
    <div class="dd" id="ddMod"><button class="nl" aria-expanded="false" aria-haspopup="true">Modules &#9662;</button>
      <div class="dd-list">
        <a href="#module-0" data-r="module-0">Module 0 &middot; Why it matters</a>
        <a href="#module-1" data-r="module-1">Module 1 &middot; Negotiation basics</a>
        <a href="#module-2" data-r="module-2">Module 2 &middot; Group A cultures</a>
        <a href="#module-3" data-r="module-3">Module 3 &middot; Group B cultures</a>
        <a href="#module-4" data-r="module-4">Module 4 &middot; Putting it together</a>
      </div></div>
    <a class="nl" href="#readiness" data-r="readiness">Readiness check</a>
    <div class="dd" id="ddMore"><button class="nl" aria-expanded="false" aria-haspopup="true">More &#9662;</button>
      <div class="dd-list">
        <a href="#assessment" data-r="assessment">Assessment</a>
        <a href="#community" data-r="community">Community</a>
        <a href="#teacher" data-r="teacher">Meet your teacher</a>
        <a href="#help" data-r="help">Help and accessibility</a>
      </div></div>
    <button class="theme" id="themeBtn" aria-label="Switch light or dark theme">Theme</button>
  </nav>
</div></header>
<div id="content" tabindex="-1" style="outline:0"></div>
<footer class="foot"><div class="wrap">
  <div>Questions? <span class="tbc">Add</span> Teacher name &middot; email &middot; see <a href="#teacher">Meet your teacher</a>.</div>
  <div>Captions on all videos. Need help? <a href="#help">Help and accessibility</a>.</div>
</div></footer>

<script>
(function(){
"use strict";
var $=function(s,r){return (r||document).querySelector(s)};
var $$=function(s,r){return Array.prototype.slice.call((r||document).querySelectorAll(s))};
function store(k,v){try{if(v===undefined)return localStorage.getItem(k);localStorage.setItem(k,v)}catch(e){return null}}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}

/* ---------- helpers that build html ---------- */
function tbl(head,rows,cls){
  var h='<div class="scroll"><table><thead><tr>'+head.map(function(x,i){return '<th scope="col"'+(cls&&cls[i]?' class="'+cls[i]+'"':'')+'>'+x+'</th>'}).join('')+'</tr></thead><tbody>';
  rows.forEach(function(r){h+='<tr>'+r.map(function(c,i){return i===0?'<th scope="row">'+c+'</th>':'<td>'+c+'</td>'}).join('')+'</tr>'});
  return h+'</tbody></table></div>';
}
function tblPlain(head,rows){
  var h='<div class="scroll"><table><thead><tr>'+head.map(function(x){return '<th scope="col">'+x+'</th>'}).join('')+'</tr></thead><tbody>';
  rows.forEach(function(r){h+='<tr>'+r.map(function(c){return '<td>'+c+'</td>'}).join('')+'</tr>'});
  return h+'</tbody></table></div>';
}
function step(n,t,body){return '<section class="card step" id="step-'+n+'"><h2><span class="num">'+n+'</span>'+t+'</h2>'+body+'</section>'}
function vid(title,len,aim){return '<div class="vid"><div class="frame" role="img" aria-label="Video placeholder">Video: '+title+'<br>(embed in Google Sites. Captions on.)</div><div class="meta"><b>'+title+'</b>'+(len?len+'<br>':'')+aim+'<br><span class="src">Captions and a text version are available.</span></div></div>'}
function what(t){return '<div class="what"><b>What to notice:</b> '+t+'</div>'}
function think(t){return '<div class="note"><b>Think about it:</b> '+t+'</div>'}
function warm(t){return '<div class="note warm"><b>Optional role-play warm-up (2 minutes):</b> '+t+'</div>'}
function kase(t,b,s){return '<div class="case"><b class="t">'+t+'</b>'+b+(s?'<div class="src">'+s+'</div>':'')+'</div>'}
function ta(key,label){var v=store('note:'+key)||'';return '<label class="l" for="n-'+key+'">'+label+'</label><textarea id="n-'+key+'" data-note="'+key+'">'+esc(v)+'</textarea>'}
function reads(list){return '<ul>'+list.map(function(x){return '<li>'+x+'</li>'}).join('')+'</ul><p class="src">Links to add before publishing. Each reading is optional.</p>'}
function cards(id,arr){
  return '<p>Try to answer before you flip the card. Not graded.</p><div class="deck">'+arr.map(function(c,i){
    return '<button class="fc" data-fc="'+i+'" aria-pressed="false"><span class="k">Front</span><span class="tx">'+c[0]+'</span><span class="hint">Click to flip</span></button>'}).join('')+'</div>';
}
var FC={};

/* ---------- quizzes ---------- */
function Q(q,opts,m,s,t){return {q:q,o:opts,m:m,s:s,t:t}}
var QUIZ={
 m0:[
  Q('Which sentence best describes low-context communication?',['Messages are said clearly and directly','Meaning is read between the lines','Silence is the main tool','Only written messages count'],0,2,'Learn, and the Meyer video'),
  Q('Which is one of Erin Meyer\'s two traps?',['Treating a person as only their nationality','Asking too many questions','Arriving too early','Using video calls'],0,2,'Learn, "Two traps"'),
  Q('What does research report about negotiations between different cultures?',['They often end with lower joint results','They always give better results','They never differ from same-culture talks','They are always shorter'],0,2,'Learn, second paragraph'),
  Q('In Scene B (Beijing), why was the employee not impressed?',['She felt the manager was talking down to the team','The talk was too short','She did not understand English','There were no slides'],0,3,'See it in real life, Scene B')],
 m1:[
  Q('What does BATNA mean?',['Best alternative to a negotiated agreement','Basic agreement on terms and actions','Best answer to a new approach','Bargain at the normal amount'],1,2,'key words table'),
  Q('What is the ZOPA?',['The zone where both sides could say yes','The first price offered','The last offer before walking away','The list of all interests'],1,2,'key words table'),
  Q('A company can pay up to 3,600 euro. The candidate needs at least 3,000. What is the ZOPA?',['3,000 to 3,600','3,600 to 4,000','2,500 to 3,000','There is none'],1,4,'Find the zone'),
  Q('The same candidate gets another offer of 3,200. This is the candidate\'s:',['BATNA','ZOPA','Interest','Concession'],1,4,'Find the zone, question 2'),
  Q('Which sentence states an interest, not a position?',['"I need job security for my family."','"I want 3,500."','"I will not accept less than five weeks off."','"Offer me a bonus."'],1,2,'key words table, Interests row')],
 m2:[
  Q('Which country does Erin Meyer describe as the lowest-context in the world?',['USA','Netherlands','Hungary','India'],2,2,'big idea'),
  Q('How does the Cultural Atlas describe typical Dutch communication?',['Frank and to the point','Very indirect','Full of long silences','Always formal'],2,2,'guide table, Netherlands'),
  Q('In Hungary, where should you avoid giving criticism?',['In public or in front of a senior person','In writing','In a private meeting','By phone'],2,2,'guide table, Hungary, and Case 2'),
  Q('In all three Group A countries, steady direct eye contact usually shows:',['Sincerity or honesty','Anger','Boredom','Lack of respect'],2,2,'Eye contact and face row'),
  Q('Which sentence about Dutch tone is correct?',['Friendly and short sentences, and sarcasm is often not appreciated','Very indirect and full of long pauses','Always formal','Sarcasm is the usual way to joke'],2,2,'Pauses and tone row'),
  Q('What does Hungary show us?',['A culture can be direct but still have a clear hierarchy','Direct cultures are always flat','Hungary is high-context','Hierarchy does not matter'],2,2,'big idea, second paragraph')],
 m3:[
  Q('In India, "I\'ll do my best" can mean:',['A likely refusal','A firm promise','A joke','That the person is angry'],3,2,'guide table, India, Words'),
  Q('In India, a "yes" may only mean:',['"I\'m listening"','"I agree fully"','"I will sign today"','"I do not understand"'],3,2,'guide table, India, Words'),
  Q('In China, why may bad news come with smiling or laughter?',['To ease the tension','The person finds it funny','The person is not serious','It means agreement'],3,2,'Pauses, silence and smiles row'),
  Q('In South Korea, a smile after a mistake can show:',['Embarrassment','Happiness only','Anger','Pride'],3,2,'Pauses, silence and smiles row'),
  Q('In China, to "give face" to someone usually means:',['To show respect, for example by praising them publicly','To criticise them kindly','To ask for a favour','To avoid them'],3,3,'Case 2'),
  Q('A South Korean colleague\'s words stay polite, but their face shows disagreement. What is the best move?',['Ask open questions several times to find the real meaning','Ignore the face','Assume they agree','End the talk'],3,2,'How to check row')],
 m4:[
  Q('In the Gap Check, step 3 asks you to:',['Find the biggest difference','Pick a country','Write your BATNA','Say goodbye'],4,2,'part B, Gap Check'),
  Q('What is over-adapting?',['Changing your style too far towards the other side','Not preparing at all','Talking too little','Being too direct'],4,2,'part C, Avoid the two big traps'),
  Q('Why use country scores carefully?',['They are old, debated, and describe tendencies, not people','They are always wrong','They only apply to managers','They are secret'],4,2,'part C, "The numbers are debated"'),
  Q('A candidate from a Group B country goes silent after your offer. Best first move?',['Ask an open follow-up question to check what it means','Assume they agree','End the meeting','Raise the offer at once'],4,2,'part A, Silence row'),
  Q('Which matters most, according to Meyer?',['The gap between the two cultures','The country\'s rank on a scale','Your own country\'s score','The size of the company'],4,2,'part B, Gap Check')],
 ready:[
  Q('A candidate holds two other job offers. This mainly strengthens the candidate\'s:',['BATNA','ZOPA','Concessions','Silence'],1,2,'key words'),
  Q('A company can pay up to 4,200 and the candidate needs 3,800. The ZOPA is:',['3,800 to 4,200','4,200 to 4,600','3,000 to 3,800','None'],1,4,'Find the zone'),
  Q('A candidate says, "I want five weeks of holiday." Which question best explores the interest?',['"What would the extra time help you do?"','"Why so greedy?"','"Take it or leave it."','"Everyone gets three."'],1,2,'Interests'),
  Q('In the Microsoft and Nokia case, what helped Nokia\'s position?',['A strong alternative to the deal','A very low price','Silence','A new CEO'],1,3,'See it in real life'),
  Q('A US manager says, "I disagree, and here is why." This is typical of:',['A low-context, direct style','A high-context style','Avoiding conflict','Hierarchy only'],2,2,'Learn'),
  Q('A Dutch colleague gives you blunt feedback. The best HR reading is:',['A normal direct style, not necessarily rude','Clear anger','A sign of distrust','A formal warning'],2,2,'Learn, and Case 1'),
  Q('Which statement about Hungary is correct?',['Communication is direct, but firms tend to be hierarchical','It is high-context and indirect','Firms are fully flat','People avoid eye contact'],2,2,'Learn'),
  Q('"Bad news may come with smiling or laughter to ease the tension." Which country does this describe?',['China','USA','Netherlands','Hungary'],3,2,'Learn'),
  Q('A candidate from India says "yes" to a start date but pauses and looks unsure. Best response?',['Ask an open follow-up question','Record it as agreed','Pressure for a firm answer','Skip the question'],3,2,'Learn'),
  Q('A South Korean candidate looks away while you give critical feedback. Most likely meaning?',['Respect for your senior status, not dishonesty','They are lying','They are bored','They want to leave'],3,2,'Eye contact row'),
  Q('Which statement about India, China and South Korea is correct?',['All rarely say a flat "no" but show it in different ways','They are identical in every way','All say no openly','None value hierarchy'],3,2,'big idea'),
  Q('Which is the stereotyping trap?',['Assuming every person from a country acts like the country description','Asking about the person\'s views','Listening before judging','Checking your guess'],4,2,'part C'),
  Q('In the INSEAD case, the German manager did every Chinese adjustment but got no cooperation. What was the advice?',['Focus on the person and check if it is win-win or win-lose','Adapt even more','Stop negotiating','Bring a translator'],4,3,'See it in real life'),
  Q('Gap Check step 4 asks you to choose:',['One adjustment and one question to check','Five adjustments','A country score','A deadline'],4,2,'part B'),
  Q('In the bike case, why did the entrepreneur ask the manager to go for a test ride?',['To raise the problem indirectly and avoid loss of face','To test the brakes','To end the deal','To take a photo'],3,3,'Case 1')]
};
var QSTATE={};
var STEPNAME={0:'Module 0',1:'Module 1',2:'Module 2',3:'Module 3',4:'Module 4'};
function order(qi,n){var k=(qi*2+1)%n;var a=[];for(var i=0;i<n;i++)a.push((i+k)%n);return a}
function quiz(id,intro){
  var qs=QUIZ[id];QSTATE[id]={a:{}};
  var h=(intro?'<p>'+intro+'</p>':'')+'<div class="quiz" data-quiz="'+id+'">';
  qs.forEach(function(q,qi){
    h+='<div class="q" data-qi="'+qi+'"><div class="qt">'+(qi+1)+'. '+esc(q.q)+'</div><div class="opts">';
    order(qi,q.o.length).forEach(function(oi){h+='<button class="opt" data-oi="'+oi+'">'+esc(q.o[oi])+'</button>'});
    h+='</div><div class="fb-slot" aria-live="polite"></div></div>';
  });
  return h+'<div class="score-slot" aria-live="polite"></div></div>';
}
function answer(btn){
  var qz=btn.closest('.quiz'),id=qz.getAttribute('data-quiz'),qEl=btn.closest('.q'),qi=+qEl.getAttribute('data-qi'),oi=+btn.getAttribute('data-oi');
  var q=QUIZ[id][qi];if(QSTATE[id].a[qi]!==undefined)return;
  QSTATE[id].a[qi]=oi;
  $$('.opt',qEl).forEach(function(b){b.disabled=true;var i=+b.getAttribute('data-oi');if(i===0)b.classList.add('right');else if(i===oi)b.classList.add('wrong')});
  var slot=$('.fb-slot',qEl);
  if(oi===0){slot.innerHTML='<div class="fb ok"><b>Correct.</b> Well done.</div>'}
  else{
    var where=q.m===undefined?'':'<a href="#module-'+q.m+'" data-step="'+q.s+'">'+STEPNAME[q.m]+', step '+q.s+' ('+esc(q.t)+')</a>';
    slot.innerHTML='<div class="fb no"><b>Not yet.</b> The correct answer is: <b>'+esc(q.o[0])+'</b><br><b>Go back to:</b> '+where+'</div>';
  }
  var n=QUIZ[id].length,done=Object.keys(QSTATE[id].a).length;
  if(done===n){
    var sc=0;Object.keys(QSTATE[id].a).forEach(function(k){if(QSTATE[id].a[k]===0)sc++});
    var msg=sc===n?'Great. You are ready for the next step.':(sc/n>=.7?'Good. Review the links above, then try again.':'Use the links above to review, then try again.');
    $('.score-slot',qz).innerHTML='<div class="score">Your score: '+sc+' / '+n+'</div><p>'+msg+' This quiz is not graded.</p><button class="btn line small" data-retry="'+id+'">Try again</button>';
  }
}

/* ---------- modules ---------- */
var A='<span class="chip a">Group A</span>',B='<span class="chip b">Group B</span>';
var MOD={};
MOD[0]={t:'Why culture matters in HR',min:20,work:'Outcome 1 (Interpret): background ideas.',steps:['Why it matters','Learn','See it in real life','Try it','Study cards','Check yourself','Go further (optional)'],
 body:function(){return ''
 +step(1,'Why it matters','<p>As an HR person, you make offers, explain pay, give feedback and solve conflicts. All of these are small negotiations. If you read a candidate\'s silence or a colleague\'s "yes" wrongly, you can lose a good person or damage trust.</p>')
 +step(2,'Learn','<ul><li><b>Culture changes how we talk and bargain.</b> Researchers studied job-offer negotiations in American pairs, Chinese pairs and mixed pairs to see how culture and status change what people do at the table.</li><li><b>Mixed-culture negotiations are harder.</b> Research reports that negotiations between cultures often end with lower joint results than negotiations within one culture.</li><li><b>Culture matters more online.</b> Erin Meyer, a professor who studies this, says that when we work through video, email or phone, we notice culture less, but it still affects us.</li><li><b>Two traps to avoid (Meyer):</b> treating a person as only their nationality, and believing a problem is personal when it may be cultural.</li></ul>'
  +vid('Erin Meyer on low-context and high-context societies','Short video','See the idea in her own words.')
  +what('How does she explain "low-context" and "high-context" in simple words? Write one sentence in your own words. Optional: post it in Discord #learning-content, or send it to the teacher.')
  +ta('m0-notice','Your sentence (saved only in this browser)'))
 +step(3,'See it in real life: two meeting scenes','<p>These two scenes are told by Erin Meyer in a keynote talk.</p>'
  +kase('Scene A, Paris','An American attends a meeting in Paris. At the end, the host stands up, claps her hands and says "Et voila!" Everyone smiles, shakes hands and leaves. The American is confused: what was agreed, and when?')
  +kase('Scene B, Beijing','A Swiss manager gives a 40-minute presentation to his team in Beijing, with an agenda, recaps and summaries. Later, one employee tells a colleague she was not impressed. She felt he was talking down to them and did not say much of substance.')
  +think('In both scenes, nobody did anything "wrong" by their own rules. What did each person expect?'))
 +step(4,'Try it: Spot the gap (10 minutes)','<p>Read Scene A and Scene B again. For each scene, write two short answers: (a) What did the person expect? (b) What would you say or do next if you were their HR partner?</p>'
  +ta('m0-a','Scene A (Paris)')+ta('m0-b','Scene B (Beijing)')
  +'<p></p><p>Optional: share one of your own cross-cultural moments in the Discord room #negotiation-stories. Sharing is never required or graded.</p>'
  +warm('Say out loud one sentence you could use after Scene A to check what the host meant, without sounding rude. For example: "Could we confirm together what we agreed and by when?" Notice how your voice and face sound: calm and curious.'))
 +step(5,'Study cards (about 3 minutes)',cards('m0',FC.m0))
 +step(6,'Check yourself',quiz('m0','Practice quiz (4 questions). Not graded. You get instant feedback.'))
 +step(7,'Go further (optional)',reads(['Erin Meyer, "Navigating the Cultural Minefield" (Harvard Business Review, May 2014)','SHRM interview with Erin Meyer on using her Culture Map in HR']))}};
FC.m0=[['Low-context communication','Messages are clear and said directly.'],['High-context communication','Meaning is read between the lines: tone, silence, what is not said.'],['Meyer\'s two traps','Seeing a person only as their nationality. Believing a problem is personal when it may be cultural.'],['Research on negotiations between cultures','They often end with lower joint results.'],['Scene B (Beijing)','A long, detailed talk felt clear to the Swiss manager but patronising to the team.']];

MOD[1]={t:'Negotiation basics',min:30,work:'Outcome 1 (Interpret): background ideas.',steps:['Why it matters','Learn','See it in real life','Try it','Study cards','Check yourself','Go further (optional)'],
 body:function(){return ''
 +step(1,'Why it matters','<p>Before we compare cultures, we need a shared map of what a negotiation is. In HR you will use these ideas in salary talks, contract changes and conflicts.</p>')
 +step(2,'Learn','<h3>Four key words</h3>'
  +tbl(['Word','Simple meaning','HR example'],[['Interests','What each side really needs, not only what they ask for','A candidate asks for more pay, but really needs security for a family'],['BATNA','Your best alternative if there is no deal','The candidate has another job offer'],['ZOPA','The zone where both sides could say yes','The company can pay up to 3,600 and the candidate needs at least 3,000, so the zone is 3,000 to 3,600'],['Concession','Something you give up to reach a deal','Offering more holidays instead of more pay']])
  +'<p class="src">BATNA comes from the book Getting to Yes by Roger Fisher and William Ury of Harvard\'s Program on Negotiation. ZOPA is the overlap between the buyer\'s and seller\'s ranges.</p>'
  +'<h3>A simple negotiation process (our course model)</h3><div class="flow"><div><b>Prepare</b><br>Know your goal, your BATNA and the other side\'s likely interests.</div><div><b>Open</b><br>Greet, build a first connection, set the tone.</div><div><b>Share information</b><br>Ask questions, listen, find interests.</div><div><b>Make offers</b><br>Trade ideas and concessions.</div><div><b>Close</b><br>Agree clearly and say who does what.</div><div><b>Follow up</b><br>Confirm in the way that suits both sides.</div></div>'
  +'<p>The cultural differences in Modules 2 and 3 mostly change steps 2, 3 and 5.</p>'
  +vid('BATNA and ZOPA (Program on Negotiation library)','Short video','Choose one short video and check the link opens before publishing.')
  +what('Does the speaker start with the price or with the other side\'s interests? Why might that matter? Optional: post your answer in Discord #learning-content, or send it to the teacher.')
  +ta('m1-notice','Your answer (saved only in this browser)'))
 +step(3,'See it in real life: Microsoft and Nokia',kase('Two companies, one phone call','In January 2013, Microsoft\'s CEO Steven Ballmer phoned Nokia\'s board chairman Risto Siilasmaa about buying parts of Nokia. The two companies had been partners since 2011. Microsoft\'s first price offer was far too low, and Nokia lost interest. Nokia then built a strong alternative: it could switch from Windows Phone to Android, and it shared this with Microsoft. Nokia also set conditions for continuing, and Microsoft accepted them. Under the deal, 32,000 Nokia employees would move to Microsoft, which makes it an HR story too.','Source: Program on Negotiation, "For Business Negotiators, Patience Can Be a Virtue".')
  +think('Which side had the stronger BATNA? How did that change the talk?'))
 +step(4,'Try it: Find the zone (10 minutes)','<p class="src">This is a practice example made for the course.</p><ol><li>A company can pay a new employee up to 3,600 euro per month. The candidate needs at least 3,000. Write down the ZOPA.</li><li>The candidate gets a second offer of 3,200 from another company. Write down the candidate\'s BATNA and say how it changes the zone.</li><li>Write one interest, not a number, that the company could explore with the candidate.</li></ol>'
  +ta('m1-zone','Your answers (saved only in this browser)')
  +'<p></p><button class="btn line small" data-reveal="m1-model" aria-expanded="false">Show the model answer</button><div id="m1-model" class="note" hidden style="margin-top:12px"><b>Model answer.</b><br>1. ZOPA: 3,000 to 3,600 euro.<br>2. BATNA: the 3,200 offer. The candidate will not accept less than 3,200 now, so the zone becomes 3,200 to 3,600.<br>3. Example interest: job security, learning chances, or flexible hours. Ask: "What would help you most in this offer?"</div><p></p>'
  +warm('Say two sentences out loud. (a) One open question that explores an interest, for example "What would help you most in this offer?" (b) One clear closing sentence, for example "So we agree on this start date, and I will send it in writing by Friday."'))
 +step(5,'Study cards (about 3 minutes)',cards('m1',FC.m1))
 +step(6,'Check yourself',quiz('m1','Practice quiz (5 questions). Not graded. You get instant feedback.'))
 +step(7,'Go further (optional)',reads(['Program on Negotiation, "For Business Negotiators, Patience Can Be a Virtue" (Microsoft and Nokia)','Program on Negotiation, "What is a BATNA?"','Book: Getting to Yes by Roger Fisher and William Ury']))}};
FC.m1=[['BATNA','Best alternative to a negotiated agreement.'],['ZOPA','The zone where both sides could say yes.'],['Interest vs position','An interest is what you need. A position is what you ask for.'],['Concession','Something you give up to reach a deal.'],['The six steps of our process','Prepare, open, share information, make offers, close, follow up.']];

function countryTbl(head,cls,rows){return tbl(head,rows,cls)}
MOD[2]={t:'Group A cultures: USA, Netherlands, Hungary',min:25,work:'Outcome 1 (Interpret).',group:'a',steps:['Why it matters','Learn','See it in real life','Try it','Study cards','Check yourself','Go further (optional)'],
 body:function(){return ''
 +step(1,'Why it matters','<p>These three countries tend to say things out loud. If you come from a more indirect culture, their words can feel blunt. Knowing the style helps you read the other person, and yourself.</p>')
 +step(2,'Learn','<p><b>Group A leans towards direct, explicit, task-focused talk.</b></p><ul><li>The USA is the lowest-context culture in the world, says Erin Meyer: very little is left unsaid. The Netherlands is also low-context and egalitarian: the distance between boss and employee is small.</li><li>Hungary is direct too, but companies tend to have a clear hierarchy. So "direct" and "flat" are not the same thing.</li></ul><p class="src">Old individualism scores (USA 91, Netherlands 80, Hungary 80) are debated. We come back to this in Module 4.</p>'
  +vid('Getting to Yes Across Cultures (Harvard Business Review)','2 minutes 17 seconds','If it does not open, read the summary of Meyer\'s talk instead.')
  +what('Write down one signal Meyer says to watch for. Optional: post it in Discord #learning-content, or send it to the teacher.')
  +ta('m2-notice','Your signal (saved only in this browser)')
  +'<h3>Country guide</h3>'
  +countryTbl(['','USA','Netherlands','Hungary'],['','a','a','a'],[['Words','Direct and clear. First names. Frank talk is normal.','Frank and to the point. Too much politeness can seem insincere.','Direct. Opinions and disagreement are said openly. Formal "ön" for strangers and seniors.'],['Eye contact and face','Direct eye contact shows warmth and honesty. People smile often, even at strangers.','Steady eye contact shows sincerity. Looking away sometimes is normal. Few gestures, so words carry the message.','Direct eye contact shows sincerity. Avoiding it can look dishonest. Expressive, but little affection in public.'],['Pauses and tone','Long silences feel uncomfortable, so people often fill them. A nod means "I\'m listening".','Friendly tone and short sentences. Sarcasm is often not appreciated.','Criticism can be blunt, but not in public or in front of someone senior.']])
  +'<p class="src">Source: Cultural Atlas.</p>')
 +step(3,'See it in real life: two mini-cases',kase('Case 1: "Please give me feedback" (Netherlands, real)','Fons Trompenaars, a Dutch cross-cultural consultant, says he avoids asking Dutch audiences for criticism after workshops, because it arrives fast and hard.','Source: IamExpat, "The perks of Dutch directness".')
  +kase('Case 2: "Blunt in public" (Hungary, practice scenario made for this course)','A Hungarian team leader tells a new colleague in front of the team that a report is weak. The leader thinks this is honest feedback. But in Hungary, criticism should not be given in public or in front of someone senior.','Based on Cultural Atlas notes.')
  +think('What did each person expect? What would you say to them as HR?'))
 +step(4,'Try it: Culture card (10 minutes)','<ol><li>Pick one Group A country.</li><li>Fill four boxes below.</li><li>Mark the biggest gap between this country and your own culture.</li></ol>'
  +ta('m2-1','How people speak')+ta('m2-2','How they show disagreement')+ta('m2-3','Eye contact')+ta('m2-4','One tip for an HR conversation')
  +'<p></p>'+warm('Say one piece of feedback in two clear, direct sentences. Then say it again in a softer way. Notice how your tone and face change. Which version would suit a Group A colleague? Which would suit a Group B colleague?'))
 +step(5,'Study cards (about 5 minutes)',cards('m2',FC.m2))
 +step(6,'Check yourself',quiz('m2','Practice quiz (6 questions). Not graded. Wrong answers show the section to review.'))
 +step(7,'Go further (optional)',reads(['Cultural Atlas pages for the USA, Netherlands and Hungary','Erin Meyer, "Getting to Si, Ja, Oui, Hai, and Da", Harvard Business Review, December 2015']))}};
FC.m2=[['Which culture is the lowest-context in the world (Meyer)?','The USA. Very little is left unsaid.'],['Dutch style in one phrase?','Frank and to the point. It is openness, not rudeness.'],['Dutch tone?','Friendly, short sentences. Sarcasm is often not appreciated.'],['Hungary: direct or indirect?','Direct. But companies tend to be hierarchical.'],['Where should you not criticise someone in Hungary?','In public or in front of a senior person.'],['What does steady eye contact usually show in these three countries?','Sincerity or honesty.']];

MOD[3]={t:'Group B cultures: India, China, South Korea',min:25,work:'Outcome 1 (Interpret).',group:'b',steps:['Why it matters','Learn','See it in real life','Try it','Study cards','Check yourself','Go further (optional)'],
 body:function(){return ''
 +step(1,'Why it matters','<p>In these three countries, a lot of meaning sits between the words. A "yes" may not mean yes, and silence can be a message. If you only listen to the words, you can miss what a candidate or colleague is really telling you.</p>')
 +step(2,'Learn','<p><b>Group B leans towards indirect, high-context, hierarchy-aware communication.</b></p><ul><li>Erin Meyer places India and China (and Korea) on the high-context side: people read meaning from tone, posture and what is not said. India and China are also described as hierarchical.</li><li><b>Similar but not the same.</b> All three rarely say a flat "no", but each shows it in a different way. When two different high-context cultures meet, misunderstanding can be especially likely. Check, don\'t assume.</li></ul><p class="src">Old individualism scores (China 20, South Korea 18, India 48) are debated. See Module 4.</p>'
  +vid('The Importance of Face in China (Saylor Academy)','','There is no video for India. Use the table below.')
  +what('How do people show respect without saying it? Write down two signals. Optional: post them in Discord #learning-content, or send them to the teacher.')
  +ta('m3-notice','Your two signals (saved only in this browser)')
  +'<h3>Country guide</h3>'
  +countryTbl(['','India','China','South Korea'],['','b','b','b'],[['Words','Polite and indirect. "Maybe" or "I\'ll do my best" can mean no. "Yes" may only mean "I\'m listening".','Indirect. Meaning comes from tone and expression. People rarely say no outright.','Indirect. Points are understated to keep harmony. People rarely say a flat no.'],['Eye contact','Usually low, especially between genders. Fine if the gaze is broken from time to time.','Indirect eye contact is polite. Lowering the gaze shows respect to seniors.','Full eye contact in friendly talk. Look away when scolded by someone older or senior.'],['Pauses, silence and smiles','Silence can mean disagreement. A nod is often just polite, not agreement.','A pause before answering shows careful thought. Bad news may come with a smile or laughter to ease the tension.','A pause shows respect and thought. A smile can show embarrassment, not only happiness.'],['How to check','Ask open questions, more than once. Do not treat a nod or "yes" as final.','Avoid embarrassing anyone in public. "Giving face" (for example, praising someone publicly) builds trust.','Ask open questions several times. Watch the face: it can show disagreement even when the words stay polite.']])
  +'<p class="src">Source: Cultural Atlas.</p>')
 +step(3,'See it in real life: three mini-cases',kase('Case 1: "The rattling bikes" (China, real)','An American entrepreneur noticed that bikes made by a Chinese manufacturer rattled. Instead of criticising, he asked the plant manager to go for a test ride and mentioned the rattle during the ride. The manager understood and fixed the bikes.','Source: research by Jeanne Brett, Kristin Behfar and Jeffrey Sanchez-Burks, reported in Inc.')
  +kase('Case 2: "Giving face at work" (China, HR example)','In China, mianzi ("face") is as much about giving face to others as protecting your own. So recognition works best when the message is about the person being praised, not the person praising.','Source: Workhuman, "Recognizing Across Cultures: China".')
  +kase('Case 3: "Indecision or alignment?" (India, illustrative example)','A US team sent a roadmap to an Indian partner and expected a quick sign-off. They saw several rounds of internal feedback instead and read it as indecision. The article explains it as the partner aligning internally. Treat it as a story to think with.','Source: Greg Lakloufi, "Unlock the Cultural Codes" (Medium).')
  +think('In each case, what signal did the person need to notice?'))
 +step(4,'Try it: Decode the message (10 minutes)','<p>Four moments. For each, choose the most likely meaning and write one open follow-up question to check it.</p><ol><li>"Maybe, I\'ll do my best" (India)</li><li>A long pause (China)</li><li>A smile after a mistake (South Korea)</li><li>A candidate looking away while you give feedback (South Korea)</li></ol>'
  +ta('m3-1','Moment 1: meaning and question')+ta('m3-2','Moment 2: meaning and question')+ta('m3-3','Moment 3: meaning and question')+ta('m3-4','Moment 4: meaning and question')+ta('m3-5','Which moment is most risky in a job interview, and why?')
  +'<p></p>'+warm('Imagine a candidate says "Maybe, I\'ll do my best." Say out loud one open question you could ask in a friendly voice. Notice your tone: calm, curious, not pushy.'))
 +step(5,'Study cards (about 5 minutes)',cards('m3',FC.m3))
 +step(6,'Check yourself',quiz('m3','Practice quiz (6 questions). Not graded. Wrong answers show the section to review.'))
 +step(7,'Go further (optional)',reads(['Cultural Atlas pages for India, China and South Korea','Inc., "The fine art of negotiating with different cultures"']))}};
FC.m3=[['India: "I\'ll do my best"','Often a polite refusal.'],['India: "Yes" or a nod','May only mean "I\'m listening". Check with an open question.'],['China: smiling or laughing with bad news','To ease the tension, not because it is funny.'],['China: "giving face"','Showing respect, for example by praising someone publicly.'],['South Korea: a smile after a mistake','Often embarrassment.'],['South Korea: looking away when a senior gives feedback','Respect, not dishonesty. Watch the face: it can show disagreement even when words stay polite.']];

MOD[4]={t:'Putting it together',min:40,work:'Outcomes 2 and 3 (Apply, Plan).',steps:['Why it matters','Learn','See it in real life','Try it','Plan for your own work','Study cards','Check yourself','Go further (optional)'],
 body:function(){return ''
 +step(1,'Why it matters','<p>You now know two broad styles. The real skill is using that knowledge without turning people into stereotypes and without losing your own style. This module gives you a simple tool and prepares you for the live role-play.</p>')
 +step(2,'Learn','<h3>A. Compare the two groups (tendencies, not rules)</h3>'
  +tbl(['','Group A (USA, Netherlands, Hungary)','Group B (India, China, South Korea)'],[['Words','Direct, explicit','Indirect, meaning between the lines'],['Saying "no"','Disagreement is often said openly','A flat "no" is rare. Watch for hesitation and "maybe"'],['Silence','Often feels uncomfortable (USA)','Often a sign of thought or respect, sometimes of disagreement'],['Hierarchy','Flatter (Netherlands, USA) but Hungary is more formal','Status and age shape who speaks and who decides'],['Good HR move','Be clear and give reasons. Do not take bluntness personally','Ask open questions more than once. Protect face. Find the real decision-maker']],['','a','b'])
  +'<h3>B. The Gap Check (our tool for the role-play)</h3><p>Erin Meyer says the gap between two cultures matters more than where either one sits on a scale. Use four quick questions:</p><div class="grid"><div class="note"><b>Me</b><br>How direct am I? How do I show respect?</div><div class="note"><b>Them</b><br>What is this person\'s culture likely to expect? (a guess, not a fact)</div><div class="note"><b>Gap</b><br>Where is the biggest difference?</div><div class="note"><b>Move</b><br>One small adjustment I will make, and one question I will ask to check.</div></div>'
  +'<h3>C. Avoid the two big traps</h3><ul><li><b>Stereotyping.</b> Not everyone in a culture behaves the same way. Treat country notes as a starting guess, then listen to the person in front of you.</li><li><b>Over-adapting.</b> A study reported by Harvard\'s Program on Negotiation found that American and Japanese negotiators often adjusted their style too far towards the other culture. INSEAD researchers also say it is good to be aware of cultural differences, but you do not have to copy the other side\'s behaviour.</li><li><b>The numbers are debated.</b> A 2025 study of 102 countries argued that the old Hofstede scores (based on surveys from around 1970) exaggerate the gap between East and West, and Hofstede\'s own company revised its scores in 2023. Use scores to start a conversation, never to label a person.</li></ul>'
  +'<p>Optional: revisit the Harvard Business Review video from Module 2 and notice what Meyer suggests you adjust, and what you do not need to change.</p>')
 +step(3,'See it in real life: "I did everything and he still will not cooperate"',kase('A German manager and a Chinese counterpart','A former student of an INSEAD professor, a German manager, called him in distress. He was negotiating with a Chinese counterpart and said he had done the guanxi and every Chinese cultural adjustment he could think of, but the man still would not cooperate. He was sure the problem was cultural. The professor\'s advice: focus on the person across the table, not the flag, and check whether you are really facing a win-win or a win-lose approach.','Source: INSEAD Knowledge, "Negotiating the Cultural Minefield".')
  +think('Which trap (stereotyping or over-adapting) do you see here? What would you ask the counterpart?'))
 +step(4,'Try it: Prepare for the live role-plays (25 minutes)','<p>In the live role-plays you pick a ready-made prompt card at random (see the <a href="#assessment">Assessment page</a>). Prepare with the three sample cards below. They are different from the real ones. Cultural notes are tendencies, not rules.</p>'
  +tbl(['Sample card','Your role','The other person\'s role','Goal'],[['A. Job offer','HR manager. You made an offer of 3,200 euro to a strong candidate from a Group B culture.','Candidate. You have another offer. The salary is lower than you hoped, but a direct "no" feels rude.','Find out what the candidate really thinks and agree a next step.'],['B. Working conditions','Team leader from a Group A culture. You want the team in the office four days a week.','Employee from a Group B culture. You have family duties and this is hard, but you do not want to disagree openly with a leader.','Find a solution both can accept.'],['C. Conflict','HR partner. Two colleagues, one from each group, disagree about a deadline.','One of the two colleagues. You feel disrespected but have said little so far.','Understand both sides and agree what happens next.']])
  +'<ol><li>Choose one sample card and fill in the Gap Check card.</li><li>Write three culture-aware tactics you will try, for example: slow down, ask an open question twice, give feedback privately.</li><li>Write your BATNA and one interest of the other side.</li><li>Optional warm-up (3 minutes, alone): say your opening sentence and one open question out loud.</li></ol>'
  +ta('m4-me','Gap Check: Me')+ta('m4-them','Gap Check: Them')+ta('m4-gap','Gap Check: Gap')+ta('m4-move','Gap Check: Move')+ta('m4-tactics','Three culture-aware tactics')+ta('m4-batna','My BATNA and one interest of the other side')
  +'<h3>Required peer practice (5 minutes plus a 3-line log)</h3><p>Practise one sample card with a partner on Teams, in a Discord voice room, or in writing by email or chat. Swap roles if you have time. Then write your log. It is not graded, but you need it to join the role-plays.</p>'
  +ta('m4-log1','1. One signal I noticed')+ta('m4-log2','2. One tactic I tried')+ta('m4-log3','3. One thing I would change')
  +'<p></p><div class="row"><button class="btn cta small" data-copylog="1">Copy my 3-line log</button><span class="saved" id="copymsg" role="status"></span></div><p class="src">Send your log through the course short form, or paste it into an email to the teacher.</p>'
  +'<div class="note"><b>Optional:</b> join one of the two live practice sessions with the teacher on Teams (suggested 3 and 10 February 2027). A session counts as your peer practice.</div><p></p><p>Check your plan against the role-play checklist on the <a href="#assessment">Assessment page</a>.</p>')
 +step(5,'Plan for your own work','<p>Write 3 or 4 sentences: Where in your work will you use one idea from this course? What will you do differently? What will you avoid? This becomes the base of your final reflection.</p>'+ta('m4-plan','My plan (saved only in this browser)'))
 +step(6,'Study cards (about 5 minutes)',cards('m4',FC.m4))
 +step(7,'Check yourself',quiz('m4','Practice quiz (5 questions). Not graded. Then take the <a href="#readiness">readiness check</a> when you are ready.'))
 +step(8,'Go further (optional)',reads(['Program on Negotiation, "How to Deal with Cultural Differences in Negotiation"','INSEAD Knowledge, "Negotiating the Cultural Minefield"','University of Sussex, news on the 2025 study of individualism and collectivism']))}};
FC.m4=[['The four questions of the Gap Check','Me, Them, Gap, Move.'],['Stereotyping','Treating every person as if they match the country description.'],['Over-adapting','Changing your style too far towards the other side.'],['Group A and Group B in one line each','A: direct and explicit. B: indirect, meaning between the lines.'],['A candidate from Group B goes silent. What do you do?','Do not assume agreement. Ask an open follow-up question.']];

/* ---------- pages ---------- */
function hero(title,sub,crumb){return '<section class="hero"><div class="wrap">'+(crumb?'<div class="crumb">'+crumb+'</div>':'')+'<h1>'+title+'</h1>'+(sub?'<div class="sub">'+sub+'</div>':'')+'</div></section>'}
function modPage(n){
  var m=MOD[n];
  var side='<aside class="side" aria-label="In this module"><h2>In this module</h2>'+m.steps.map(function(s,i){return '<a href="#module-'+n+'" data-step="'+(i+1)+'">'+(i+1)+'. '+s+'</a>'}).join('')+'<div class="time">About '+m.min+' minutes</div></aside>';
  var pager='<div class="pager">'+(n>0?'<a class="btn line" href="#module-'+(n-1)+'">&larr; Module '+(n-1)+'</a>':'<a class="btn line" href="#home">&larr; Home</a>')+(n<4?'<a class="btn cta" href="#module-'+(n+1)+'">Module '+(n+1)+' &rarr;</a>':'<a class="btn cta" href="#readiness">Readiness check &rarr;</a>')+'</div>';
  return hero('Module '+n+': '+m.t,'About '+m.min+' minutes. You will work on: '+m.work,'<a href="#home" style="color:#fff">Home</a> &rsaquo; Modules &rsaquo; Module '+n)
   +'<div class="wrap"><main><div class="lesson">'+side+'<div class="col">'+m.body()+pager+'</div></div></main></div>';
}
function home(){
  var mods=[[0,'Why culture matters in HR','20 MIN','Real cases and research.',''],[1,'Negotiation basics','30 MIN','Interests, BATNA, ZOPA.',''],[2,'Group A cultures','25 MIN','USA, Netherlands, Hungary.',A],[3,'Group B cultures','25 MIN','India, China, South Korea.',B],[4,'Putting it together','40 MIN','Plan and practise with a partner.','']];
  return '<section class="hero big"><div class="wrap"><div style="flex:1 1 460px;display:flex;flex-direction:column;gap:18px"><div class="eyebrow">Short online course &middot; About 2.5 hours</div><h1>Negotiating Across Cultures</h1><p class="sub" style="margin:0">Learn how to talk about job offers, work rules and conflicts with people from different cultures.</p><div class="row"><a class="btn light" href="#module-0">Start with Module 0</a><a class="btn ghost" href="#assessment">How you are assessed</a></div></div>'
   +'<div class="card" style="flex:1 1 300px;background:var(--surface);color:var(--ink)"><h2 style="font-size:18px;color:var(--accent);margin-bottom:10px">Welcome video</h2><div class="vid" style="padding:0;background:none;margin:0"><div class="frame" style="flex-basis:100%">Teacher welcome video, 2 minutes<br>(captions and text version)</div></div><p class="src" style="margin:10px 0 0">A short hello from your teacher. See <a href="#teacher">Meet your teacher</a>.</p></div></div></section>'
  +'<div class="wrap"><main>'
  +'<div class="grid"><div class="card"><h2 style="font-size:22px;color:var(--accent)">Who is this for?</h2><p style="margin:0">HR professionals, recruiters and team leaders, and students preparing for these roles, who work with colleagues, candidates or clients from other countries. English can be simple.</p></div><div class="card"><h2 style="font-size:22px;color:var(--accent)">Why do you need it?</h2><p style="margin:0">In HR, many important talks are negotiations: job offers, pay, working conditions and conflicts. The same words, silence or smile can mean different things in different cultures. That can cost you good candidates and cause tension in teams. This course helps you notice, check and adjust, without falling back on stereotypes.</p></div></div>'
  +'<section><h2 style="font-size:28px;margin-bottom:14px">After this course, you can:</h2><div class="grid">'
   +'<div class="tile"><div class="big" aria-hidden="true">1</div><h3>Interpret signals</h3><p style="margin:0">Notice words, silence and pauses, tone and facial expressions in cases and clips from six countries. Then choose how to check what they mean.</p></div>'
   +'<div class="tile"><div class="big" aria-hidden="true">2</div><h3>Apply tactics</h3><p style="margin:0">Use at least three culture-aware negotiation tactics in a live role-play about a real HR situation: a job offer, working conditions or a conflict.</p></div>'
   +'<div class="tile"><div class="big" aria-hidden="true">3</div><h3>Plan your approach</h3><p style="margin:0">Plan how you will adjust your approach at work. Explain why cultural "rules" are tendencies, not facts about every person.</p></div></div></section>'
  +'<section><h2 style="font-size:28px;margin-bottom:6px">Course map</h2><p>Follow the order, or choose your own order for Modules 2 and 3. Each module has the same seven steps.</p><div class="grid" style="grid-template-columns:repeat(auto-fit,minmax(min(100%,190px),1fr))">'
   +mods.map(function(m){return '<a class="mod" href="#module-'+m[0]+'"><span class="mins">'+m[2]+'</span><b>Module '+m[0]+' &middot; '+m[1]+'</b><span style="font-size:15px">'+m[3]+'</span>'+m[4]+'</a>'}).join('')+'</div></section>'
  +'<section class="card"><h2 style="font-size:22px;color:var(--accent)">The 7 steps in every module</h2><div class="flow"><div><b>Why it matters</b></div><div><b>Learn</b></div><div><b>See it in real life</b></div><div><b>Try it</b></div><div><b>Study cards</b></div><div><b>Check yourself</b></div><div><b>Go further</b> (optional)</div></div></section>'
  +'<section class="card"><h2 style="font-size:22px;color:var(--accent)">Quick facts</h2>'+tblPlain(['Topic','Details'],[['<b>Format</b>','Fully online, self-paced website, with two live role-plays'],['<b>Time needed</b>','About 2.5 hours of lessons over 1 to 2 weeks, plus the role-plays'],['<b>Live part</b>','Two role-plays on Microsoft Teams, 17 February 2027 (several time slots)'],['<b>Practice</b>','Optional warm-up in every module, one required peer practice in Module 4, and two optional live practice sessions (suggested 3 and 10 February 2027)'],['<b>Community</b>','Optional Discord group, plus email and Teams for everyone'],['<b>Language</b>','Simple English. Captions on all videos']])
   +'<div class="row"><a class="btn cta" href="#module-0">Start here: Module 0</a><a class="btn line" href="#readiness">Readiness check</a><a class="btn line" href="#assessment">Assessment</a></div></section>'
  +'</main></div>';
}
function readiness(){
  return hero('Readiness check','15 questions. About 15 minutes. Not graded.','<a href="#home" style="color:#fff">Home</a> &rsaquo; Readiness check')
  +'<div class="wrap"><main><div class="card"><p>New questions, same topics as the modules. You see your score straight away and, for every wrong answer, the exact section to review. Use it to see if you are ready for the role-plays. You can take it as many times as you like. Please do not share answers, so everyone can test themselves honestly.</p></div><div class="card"><h2>Questions</h2>'+quiz('ready','')+'</div><div class="pager"><a class="btn line" href="#module-4">&larr; Module 4</a><a class="btn cta" href="#assessment">Read about the role-plays &rarr;</a></div></main></div>';
}
function assessment(){
  var chk=['I did my peer practice and wrote my 3-line log.','I filled in a Gap Check card for a sample card.','I know my BATNA and one interest of the other side.','I have three culture-aware tactics ready.','I have one open question to check what a signal means.','I will not assume the person is "typical" of their country.','I know how I will close clearly and say what happens next.'];
  return hero('How you are assessed','Three graded tasks, 100 points. Everything else is practice.','<a href="#home" style="color:#fff">Home</a> &rsaquo; More &rsaquo; Assessment')
  +'<div class="wrap"><main><p class="note">All dates below are proposals. The teacher will confirm them.</p>'
  +'<div class="grid"><div class="tile"><div class="big">35</div><h3>Role-play 1: with another learner</h3><p style="margin:0">Live on Teams. Both learners get a grade.</p></div><div class="tile"><div class="big">35</div><h3>Role-play 2: with the teacher</h3><p style="margin:0">Live on Teams, right after Role-play 1. A new prompt card.</p></div><div class="tile"><div class="big">30</div><h3>Short reflection</h3><p style="margin:0">150 to 250 words, or a 2-minute voice recording.</p></div></div>'
  +'<section class="card"><h2>The three tasks</h2>'+tbl(['Task','Points','What it shows','Outcomes','When'],[['1. Role-play 1, with another learner','35','You can read signals and use culture-aware tactics with a peer','1 and 2','17 February 2027 on Microsoft Teams (several time slots)'],['2. Role-play 2, with the teacher','35','The same skills with a different prompt card','1 and 2','Same day, right after Role-play 1'],['3. Short reflection','30','You can plan how to use the ideas in your own work','3','Due 24 February 2027']])
   +'<p><b>Not graded, but helpful:</b> study cards, practice quizzes, the readiness check, the optional warm-ups, and the two optional practice sessions (suggested 3 and 10 February 2027).</p><p><b>Required before the role-plays (not graded):</b> your 3-line peer practice log from <a href="#module-4" data-step="4">Module 4</a>. A practice session with the teacher also counts.</p><p><b>Why is there no graded quiz?</b> The role-plays already show whether you know the key ideas, so we do not test them separately.</p></section>'
  +'<section class="card"><h2>Tasks 1 and 2: Live role-plays (35 points each)</h2><p>The role-plays are held live on Microsoft Teams, one after the other on the same day. Each one takes about 10 minutes plus 3 minutes of feedback.</p>'
   +tbl(['Part','With whom','Who is graded'],[['Role-play 1','Another learner, chosen at random','Both learners, each on their own performance, with the same grid'],['Role-play 2','The teacher, who plays the other role','You']])
   +'<h3>Ready-made prompt cards</h3><p>At the start of each role-play you pick one card at random. Each card has a situation, your role, the other person\'s role, a goal, and a culture setting (one '+A+' and one '+B+' culture). The cards cover three situations: a job offer, working conditions, and a conflict between colleagues. You get 2 minutes to read the card, then the role-play starts. You cannot memorise a script, so prepare with the sample cards in <a href="#module-4" data-step="4">Module 4</a> and the Gap Check.</p>'
   +'<h3>What we look at</h3><p>Your words, pauses and silence, tone, and facial expressions (smiling, nodding, eye contact). Please keep your face and shoulders visible, in good light. We do not assess body movement or posture.</p>'
   +'<h3>Practical details</h3><ul><li><b>Time slots:</b> we plan 2 or 3 slots on 17 February (for example 09:00, 14:00 and 19:00 Central European Time). Choose one in the sign-up form. More dates can be added if many learners ask.</li><li><b>If your partner does not show up:</b> the teacher steps in, and you are graded in the same way.</li><li><b>If you cannot join any slot:</b> email the teacher at least 7 days before to agree another time.</li><li><b>Fairness and privacy:</b> in Role-play 2 only you and the teacher are present. With your permission, a second marker may join or the session may be recorded, only to make marking fair. You can say no.</li><li><b>Camera or internet problems:</b> tell the teacher at once. We will give you another time or way.</li></ul>'
   +'<h3>Role-play checklist</h3><p class="src">Tick the boxes while you prepare. Ticks are saved only in this browser.</p><ul class="checks">'+chk.map(function(c,i){var on=store('chk'+i)==='1';return '<li><input type="checkbox" id="chk'+i+'" data-chk="'+i+'"'+(on?' checked':'')+'><label for="chk'+i+'">'+c+'</label></li>'}).join('')+'</ul>'
   +'<h3>Marking grid for each role-play (35 points)</h3>'
   +tbl(['Criterion','Strong','Good','Developing','Not yet'],[['A. Reading and checking signals (10 points)','9 to 10: Notices several signals (words, pauses, tone, face) and checks their meaning with questions','7 to 8: Notices some signals and checks at least one','4 to 6: Notices signals but does not check them','0 to 3: Misses or misreads signals'],['B. Culture-aware tactics (15 points)','13 to 15: Uses at least three fitting tactics and adjusts as the talk changes','10 to 12: Uses two fitting tactics','6 to 9: Uses one tactic, or tactics do not fit','0 to 5: No clear tactic'],['C. Clear negotiation and respect (10 points)','9 to 10: Explores interests, uses BATNA or ZOPA ideas, closes clearly, treats the person as an individual','7 to 8: Covers most of this, small gaps','4 to 6: Covers some, may rely on stereotypes','0 to 3: Unclear process, or relies on stereotypes']])+'</section>'
  +'<section class="card"><h2>Task 3: Short reflection (30 points)</h2><ul><li><b>What to write:</b> 150 to 250 words, or a voice recording of up to 2 minutes. Your choice.</li><li><b>Questions:</b> Where in your own work will you use one idea from this course? What will you do differently? What will you avoid, and why?</li><li><b>Submit:</b> through the reflection form or by email. Due 24 February 2027.</li><li><b>Feedback:</b> the teacher gives you personal feedback within 7 days.</li></ul>'
   +tbl(['Criterion','Full points','Some points','Few points'],[['Real example from your own work or study (12 points)','10 to 12: A clear, specific situation','5 to 9: A general situation','0 to 4: No example'],['Uses at least two course ideas correctly (9 points)','8 to 9: Two or more, used correctly','4 to 7: One idea, or small mistakes','0 to 3: None, or used wrongly'],['Shows the limits, for example avoiding stereotypes (9 points)','8 to 9: Clearly explains why country notes are only tendencies','4 to 7: Mentions it briefly','0 to 3: Not mentioned']])+'</section>'
  +'<section class="card"><h2>If something goes wrong</h2><ul><li>Unclear instructions, a technical problem, or a missed date: email the teacher or book a Teams meeting (see <a href="#teacher">Meet your teacher</a>). If the proposed time does not work, the teacher will tell you and you can agree on another one.</li><li>Platform not working: tell us at once. We will give you another way or another time.</li><li>Need an adjustment (for example extra time, or if you cannot use a camera): ask before the deadline.</li></ul></section></main></div>';
}
function community(){
  var rooms=[['Welcome','#welcome-and-rules','Rules, and a short pinned guide on how to use Discord'],['Welcome','#announcements','Teacher only: weekly update and encouragement'],['Ask','#ask-the-teacher','Questions about the course for the teacher'],['Ask','#ask-the-community','Questions for other learners'],['Ask','#tech-help','Problems with the website, Discord or Teams'],['Learn','#learning-content','Talk about the lessons together'],['Learn','#recommendations','Share other useful videos and reading'],['Learn','#notes-exchange','Share your own notes (private to the group)'],['Culture','#where-i-am-from','Say where you are from and how you communicate (optional)'],['Culture','#negotiation-stories','Share a negotiation or cross-cultural story (optional)'],['Practice','#role-play-prep','Find a practice partner and prepare'],['Practice','#17-february','Questions and tips for the role-play day'],['Social','#introductions-and-chat','Say hello and chat'],['Social','Voice rooms','Optional live chat with study partners']];
  return hero('Community','Optional. Never graded.','<a href="#home" style="color:#fff">Home</a> &rsaquo; More &rsaquo; Community')
  +'<div class="wrap"><main><div class="card"><p>You do not need Discord to finish this course. The community is optional and never graded. It is a friendly place to ask questions, share stories and practise. If you prefer, you can reach the teacher by email or Microsoft Teams instead.</p><p><b>How to join:</b> the private Discord invite link is sent to enrolled learners by email. <span class="tbc">Add</span> Invite link shared with enrolled learners.</p></div>'
  +'<section class="card"><h2>The rooms</h2>'+tbl(['Group','Room','What it is for'],rooms)+'</section>'
  +'<section class="card"><h2>Rules</h2><ul><li>Be kind and respectful. No jokes about people\'s countries or cultures.</li><li>Share only what you want to share. Nothing here is required or graded.</li><li><b>Do not share quiz answers.</b> This includes the practice quizzes and the readiness check, so everyone can test themselves honestly.</li><li>Keep it simple. Use short, clear English. It is fine to ask for help with words.</li><li>No private information about other people.</li><li>Ask the teacher if you are unsure.</li></ul></section>'
  +'<section class="card"><h2>Weekly tasks (optional)</h2><p>Every task comes right after something you read or watched. If you do not use Discord, send your answer to the teacher by email or Teams instead.</p>'+tbl(['When','Task','Where'],[['Before Module 0','Say where you are from and one thing about how people communicate there','#where-i-am-from'],['After each module\'s video','Post your "What to notice" answer, then reply to one other learner','#learning-content'],['After Modules 2 and 3','Post one signal you would watch for in a job interview','#negotiation-stories'],['In Module 4','Find a partner for your peer practice (post your free times)','#role-play-prep'],['Before 17 February','Post one question or tip about the role-play day','#17-february']])
   +'<p><b>The only required social activity is the peer practice in Module 4.</b> You can do it on Teams, in a Discord voice room, or in writing by email or chat.</p><p>Fun extras (proposal): simple badges (Discord roles) such as "Explorer" for posting in #where-i-am-from or "Practice partner" for joining a practice session. Badges never count towards your grade.</p></section>'
  +'<section class="card"><h2>Not comfortable with Discord?</h2><ul><li>Email the teacher.</li><li>Book a Teams meeting (see <a href="#teacher">Meet your teacher</a>).</li><li>Ask for a short guided session where the teacher shows you how to use Discord, the website and Teams step by step.</li></ul><p>The required parts are the peer practice in Module 4 (any channel you like) and the live role-plays on Teams, not Discord.</p></section></main></div>';
}
function teacher(){
  var v=[['1. Welcome','2 minutes','Who I am. Why this course exists. What you will be able to do at the end, in simple words. This course is about tendencies, not rules about countries.','Create a friendly teacher presence and lower worry'],['2. How the course works','2 minutes','The five modules and the seven steps in each. Study cards and quizzes are for practice. The optional community. How long it takes.','Give a clear path through the course'],['3. What you need to do','2 minutes','Two live role-plays, prompt cards, the required peer practice, the reflection, the dates, and where to get help.','Make expectations and dates clear'],['4. Before the role-play','2 minutes','What happens on the day. Camera and light. How the prompt cards work. Reminder to use the Gap Check and ask open questions.','Reduce stress and help you prepare']];
  return hero('Meet your teacher','And how to reach me.','<a href="#home" style="color:#fff">Home</a> &rsaquo; More &rsaquo; Meet your teacher')
  +'<div class="wrap"><main><p class="note"><span class="tbc">Add</span> Items marked like this, and text in [square brackets], are for the course owner to fill in.</p>'
  +'<section class="card"><h2>Meet your teacher</h2><div class="row" style="align-items:flex-start;gap:24px"><div role="img" aria-label="Photo placeholder" style="flex:0 0 150px;height:150px;border-radius:99px;background:var(--soft);display:flex;align-items:center;justify-content:center;text-align:center;font-size:13px;padding:14px;color:var(--muted)">[Photo, illustration or initials]</div><div style="flex:1 1 320px;min-width:0"><h3>[Teacher name], course teacher</h3><p>Hello! I am [name]. I work in [HR / recruiting / training] and I have worked with colleagues and candidates from [countries or regions]. I made this course because [one honest sentence about why: for example, a misunderstanding you saw or experienced].</p><p>Outside work, I enjoy [hobby 1] and [hobby 2]. I like to keep our course relaxed but well organised, so please ask me anything.</p><p><b>My own cross-cultural moment:</b> [two or three sentences about a time a cultural difference surprised you.]</p></div></div></section>'
  +'<section class="card"><h2>Welcome videos</h2><p>Each video has captions and a transcript. For this course design the cards are placeholders that show how the page would look.</p><div class="grid">'+v.map(function(x){return '<div class="vid" style="flex-direction:column;align-items:stretch;margin:0"><div class="frame" role="img" aria-label="Video placeholder" style="flex:none">'+x[0]+'<br>'+x[1]+'</div><div class="meta"><b>'+x[0]+'</b><b style="font-weight:600;font-family:var(--f-body)">What I would say:</b>'+x[2]+'<br><span class="src"><b>Aim:</b> '+x[3]+'. Captions and transcript available.</span></div></div>'}).join('')+'</div></section>'
  +'<section class="card"><h2>What to expect from me</h2><ul><li>A weekly announcement in Discord and by email: what to do this week, plus a word of encouragement.</li><li>Replies within 2 working days to emails and questions in #ask-the-teacher.</li><li>Two optional live practice sessions before the role-play (suggested 3 and 10 February 2027).</li><li>The role-play on 17 February 2027 and personal feedback after each part.</li><li>Personal written feedback on your reflection within 7 days.</li><li>Reminders about dates by Discord, email and Teams.</li></ul></section>'
  +'<section class="card"><h2>Contact and book a meeting</h2><p>Choose what suits you. All three are fine for questions about the course, content, technical problems, Discord, or accessibility.</p>'+tbl(['Way','Best for','How'],[['Email','Any question, any time','[teacher email address]'],['Discord #ask-the-teacher','Quick questions that others may also have','Link on the <a href="#community">Community page</a>'],['Book a Teams meeting','Longer talks, a walk-through of Discord, or help with the website','Fill in the booking request below']])
   +'<h3>Booking request</h3><form id="bookForm"><label class="l" for="bk-name">Your name</label><input type="text" id="bk-name"><label class="l" for="bk-topic">What do you want to talk about?</label><input type="text" id="bk-topic"><label class="l" for="bk-times">Three times that suit you</label><input type="text" id="bk-times"><label class="l" for="bk-tz">Your time zone</label><input type="text" id="bk-tz"><p></p><div class="row"><button class="btn cta" type="submit">Copy my request</button><span class="saved" id="bkmsg" role="status"></span></div><p class="src">This form does not send anything. It copies your request so you can paste it into an email.</p></form>'
   +'<p>Please note: if the time you suggest does not work for me, I will tell you and we will find another time that suits both of us.</p></section></main></div>';
}
function help(){
  var src=[['Cultural Atlas: USA, Netherlands, Hungary, India, China, South Korea (communication)','Modules 2, 3 and 4','Opened'],['Inc., The fine art of negotiating with different cultures (Brett, Behfar, Sanchez-Burks)','Module 3, Case 1','Opened'],['HBR video, Getting to Yes Across Cultures','Module 2','Check'],['Erin Meyer, Low Context vs. High Context (Weber State video)','Module 0','Check'],['Meyer talk summary, Nordic Business Forum','Modules 0 and 2','Check'],['Meyer, Navigating the Cultural Minefield, HBR','Module 0, optional','Check'],['SHRM interview with Erin Meyer','Module 0, optional','Check'],['Program on Negotiation: Microsoft and Nokia; BATNA and ZOPA videos; How to Deal with Cultural Differences in Negotiation','Modules 1 and 4','Check'],['Saylor Academy, The Importance of Face in China','Module 3','Check'],['INSEAD Knowledge, Negotiating the Cultural Minefield','Module 4, case','Check'],['University of Sussex news, 2025 study on individualism','Module 4','Check'],['Hofstede Insights country scores','Modules 2 and 3','Check'],['Study of job-offer negotiations in American, Chinese and mixed pairs (Negotiation and Conflict Management Research)','Module 0','Check: exact citation needed'],['IamExpat articles on Dutch directness','Module 2, Case 1','Check: exact link needed'],['Workhuman, Recognizing Across Cultures: China','Module 3, Case 2','Check: exact link needed'],['Greg Lakloufi, Unlock the Cultural Codes (Medium)','Module 3, Case 3','Check: exact link needed']];
  return hero('Help and accessibility','Everyone learns differently. Tell us what would help you.','<a href="#home" style="color:#fff">Home</a> &rsaquo; More &rsaquo; Help and accessibility')
  +'<div class="wrap"><main><div class="card"><p>This course gives you choices in how you learn, how you show what you learned, and how you stay motivated. Learners are welcome to suggest more accessibility options.</p>'
  +tbl(['Idea','What we do'],[['Many ways to take in information','Captions and a transcript for every video. Audio versions of videos and key text. Short text, tables and diagrams. Simple English and a small glossary. More languages are coming soon.'],['Many ways to show what you learned','Live role-plays with a choice of time slots, and a reflection that can be written or recorded as a voice message. Study cards and quizzes are for practice. Discord is optional. Email and Teams are always available.'],['Many ways to stay interested','Real HR scenarios. A suggested order, but you can choose your own order for Modules 2 and 3. Optional community and badges. Study cards and practice quizzes with instant feedback.']])
  +'<p><b>Page design:</b> clear headings, one or two readable fonts, strong contrast, no meaning shown by colour alone, short paragraphs, and a description for every image. The button in the top bar switches between light and dark.</p></div>'
  +'<section class="card"><h2>Help with tools</h2><p>If Discord, Teams or the website feels hard, we can help:</p><ul><li>Book a short guided session. The teacher shows you step by step and you practise together.</li><li>Ask in #tech-help on Discord, or email the teacher.</li><li>Use the course without Discord. Nothing required happens only on Discord.</li></ul><p><b>Need an adjustment?</b> For example extra time, a different format, another way to join the role-play, or help if you cannot use a camera. Email the teacher before the deadline and we will agree on a solution together.</p><p>Contact: see <a href="#teacher">Meet your teacher</a> for email, Discord and the Teams booking request.</p></section>'
  +'<section class="card"><h2>How the course fits together</h2><p>The course was designed backwards: first the outcomes, then the assessment, then the activities.</p>'+tbl(['Outcome','Modules','How you practise it','How you show it'],[['1. Interpret signals','0 to 3','Video prompts, mini-cases, Decode the message, study cards, practice quizzes, readiness check, optional warm-ups','Both role-plays, criterion A (10 of 35 points each)'],['2. Apply culture-aware tactics','4 (with ideas from 1 to 3)','Gap Check, sample prompt cards, required peer practice, optional practice sessions','Both role-plays, criteria B and C (25 of 35 points each)'],['3. Plan and explain limits','4','Plan for your own work, discussion prompts','Reflection (30 points)']])+'</section>'
  +'<section class="card"><h2>Sources</h2><p>"Opened" means the page was read in full while building the course. "Check" means it must be opened and confirmed before publishing. Real cases and research are used as reported by these sources. Nothing is invented.</p>'+tbl(['Source','Used for','Status'],src)+'</section></main></div>';
}
var ROUTES={home:home,readiness:readiness,assessment:assessment,community:community,teacher:teacher,help:help};
for(var i=0;i<5;i++)(function(n){ROUTES['module-'+n]=function(){return modPage(n)}})(i);
var TITLES={home:'Home',readiness:'Readiness check',assessment:'Assessment',community:'Community',teacher:'Meet your teacher',help:'Help and accessibility'};

/* ---------- router ---------- */
var pending=null;
function route(){
  var r=(location.hash||'#home').slice(1);
  if(!ROUTES[r])r='home';
  var el=$('#content');
  el.innerHTML=ROUTES[r]();
  var m=/^module-(\d)$/.exec(r);
  document.title=(m?'Module '+m[1]:TITLES[r])+' - Negotiating Across Cultures';
  $$('nav.main [data-r]').forEach(function(a){a.removeAttribute('aria-current');if(a.getAttribute('data-r')===r)a.setAttribute('aria-current','page')});
  $('#ddMod>button').classList.toggle('on',!!m);
  $('#ddMore>button').classList.toggle('on',['assessment','community','teacher','help'].indexOf(r)>=0);
  closeMenus();
  if(pending){var s=document.getElementById('step-'+pending);pending=null;if(s){s.scrollIntoView();var h=$('h2',s);return}}
  window.scrollTo(0,0);
}
function closeMenus(){$$('.dd').forEach(function(d){d.classList.remove('open');$('button',d).setAttribute('aria-expanded','false')});$('#mainNav').classList.remove('open');$('#menuBtn').setAttribute('aria-expanded','false')}
window.addEventListener('hashchange',route);

document.addEventListener('click',function(e){
  var t=e.target;
  var sl=t.closest('a[data-step]');
  if(sl){pending=sl.getAttribute('data-step');var href=sl.getAttribute('href');if(location.hash===href){e.preventDefault();route()}return}
  var fc=t.closest('.fc');
  if(fc){var deck=fc.closest('.deck'),i=+fc.getAttribute('data-fc');var flipped=fc.classList.toggle('flip');fc.setAttribute('aria-pressed',flipped?'true':'false');
    var id=null;var sec=fc.closest('.step');var mm=/^module-(\d)$/.exec((location.hash||'').slice(1));var arr=mm?FC['m'+mm[1]]:null;
    if(arr){$('.k',fc).textContent=flipped?'Back':'Front';$('.tx',fc).textContent=flipped?arr[i][1]:arr[i][0];$('.hint',fc).textContent=flipped?'Click to flip back':'Click to flip'}
    return}
  var o=t.closest('.opt');if(o){answer(o);return}
  var rt=t.closest('[data-retry]');
  if(rt){var qid=rt.getAttribute('data-retry');var qz=rt.closest('.quiz');var wrap=document.createElement('div');wrap.innerHTML=quiz(qid,'');qz.replaceWith(wrap.firstChild);return}
  var rv=t.closest('[data-reveal]');
  if(rv){var box=document.getElementById(rv.getAttribute('data-reveal'));box.hidden=!box.hidden;rv.setAttribute('aria-expanded',box.hidden?'false':'true');rv.textContent=box.hidden?'Show the model answer':'Hide the model answer';return}
  var cp=t.closest('[data-copylog]');
  if(cp){var txt='Peer practice log\n1. One signal I noticed: '+($('#n-m4-log1').value||'')+'\n2. One tactic I tried: '+($('#n-m4-log2').value||'')+'\n3. One thing I would change: '+($('#n-m4-log3').value||'');copyText(txt,$('#copymsg'));return}
  if(t.closest('#menuBtn')){var n=$('#mainNav');var on=n.classList.toggle('open');$('#menuBtn').setAttribute('aria-expanded',on?'true':'false');return}
  var dd=t.closest('.dd>button');
  if(dd){var d=dd.parentNode;var was=d.classList.contains('open');$$('.dd').forEach(function(x){x.classList.remove('open');$('button',x).setAttribute('aria-expanded','false')});if(!was){d.classList.add('open');dd.setAttribute('aria-expanded','true')}return}
  if(!t.closest('.dd')){$$('.dd').forEach(function(x){x.classList.remove('open');$('button',x).setAttribute('aria-expanded','false')})}
  if(t.closest('#themeBtn')){var cur=document.documentElement.getAttribute('data-theme');var dark=cur?cur==='dark':window.matchMedia('(prefers-color-scheme: dark)').matches;document.documentElement.setAttribute('data-theme',dark?'light':'dark');return}
});
document.addEventListener('input',function(e){
  var n=e.target.getAttribute&&e.target.getAttribute('data-note');if(n)store('note:'+n,e.target.value);
});
document.addEventListener('change',function(e){var c=e.target.getAttribute&&e.target.getAttribute('data-chk');if(c!==null&&c!==undefined)store('chk'+c,e.target.checked?'1':'0')});
document.addEventListener('submit',function(e){
  if(e.target.id==='bookForm'){e.preventDefault();var g=function(i){return document.getElementById(i).value};
    copyText('Teams meeting request\nName: '+g('bk-name')+'\nTopic: '+g('bk-topic')+'\nThree times: '+g('bk-times')+'\nTime zone: '+g('bk-tz'),$('#bkmsg'))}
});
document.addEventListener('keydown',function(e){if(e.key==='Escape')closeMenus()});
function copyText(txt,msgEl){
  function ok(){msgEl.textContent='Copied. Paste it into an email.'}
  function fail(){var t=document.createElement('textarea');t.value=txt;document.body.appendChild(t);t.select();var done=false;try{done=document.execCommand('copy')}catch(x){}t.remove();msgEl.textContent=done?'Copied. Paste it into an email.':'Could not copy. Select and copy your text by hand.'}
  try{navigator.clipboard.writeText(txt).then(ok,fail)}catch(x){fail()}
}
route();
})();
</script>

</body>
</html>
