from pathlib import Path
import zipfile, textwrap

root = Path("/mnt/data/CustomCalculatorWeb")
root.mkdir(parents=True, exist_ok=True)

files = {
"index.html": r'''
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#101114">
<title>Custom Calculator</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="app">
  <header>
    <div>
      <div class="eyebrow">CUSTOM CALCULATOR</div>
      <h1>Calculator</h1>
    </div>
    <button id="settingsBtn" class="icon-btn" aria-label="Customize">⚙</button>
  </header>

  <section class="display">
    <div id="expression" class="expression"></div>
    <div id="result" class="result">0</div>
  </section>

  <section id="keys" class="keys" aria-label="Calculator keypad"></section>
</main>

<div id="settings" class="modal hidden">
  <div class="panel">
    <div class="panel-head">
      <h2>Customize</h2>
      <button id="closeSettings" class="icon-btn">✕</button>
    </div>

    <label class="label">Theme</label>
    <div class="chips">
      <button data-theme="light">☀ Light</button>
      <button data-theme="dark">☾ Dark</button>
      <button data-theme="image">▧ Image</button>
    </div>

    <label class="label">Wallpaper</label>
    <button id="wallpaperBtn" class="wide">Choose image from Files / Google Drive</button>
    <input id="wallpaperInput" type="file" accept="image/*" hidden>

    <label class="label">Key opacity <span id="opacityValue"></span></label>
    <input id="opacity" type="range" min="25" max="100" value="78">

    <label class="label">Key color</label>
    <div id="colors" class="colors"></div>

    <label class="row">
      <span>Button borders</span>
      <input id="borders" type="checkbox" checked>
    </label>

    <label class="label">Font</label>
    <div class="chips">
      <button data-font="system">System</button>
      <button data-font="serif">Serif</button>
      <button data-font="mono">Mono</button>
    </div>

    <button id="done" class="done">Done</button>
  </div>
</div>

<script src="app.js"></script>
</body>
</html>
''',

"style.css": r'''
:root {
  --bg: #101114;
  --fg: #fff;
  --key: #252525;
  --opacity: .78;
  --font: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
* { box-sizing: border-box; }
html, body { margin: 0; min-height: 100%; }
body {
  min-height: 100vh;
  background: var(--bg);
  color: var(--fg);
  font-family: var(--font);
  transition: background .25s, color .25s;
}
body.image-mode {
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
}
body.image-mode::before {
  content: "";
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.20);
  pointer-events: none;
}
.app {
  position: relative;
  z-index: 1;
  width: min(100%, 560px);
  min-height: 100vh;
  margin: auto;
  padding: max(18px, env(safe-area-inset-top)) 14px max(14px, env(safe-area-inset-bottom));
  display: flex;
  flex-direction: column;
}
header { display:flex; justify-content:space-between; align-items:center; }
.eyebrow { font-size:10px; letter-spacing:2px; opacity:.55; }
h1 { margin:3px 0; font-size:22px; }
.icon-btn {
  width:44px; height:44px; border:0; border-radius:14px;
  background: rgba(127,127,127,.16); color:var(--fg); font-size:21px;
}
.display {
  margin: auto 6px 18px;
  min-height:150px;
  display:flex; flex-direction:column; justify-content:flex-end;
  align-items:flex-end; overflow:hidden;
}
.expression { min-height:32px; font-size:23px; opacity:.55; white-space:nowrap; }
.result { font-size:56px; line-height:1.05; font-weight:650; white-space:nowrap; }
.keys {
  display:grid; grid-template-columns:repeat(4,1fr);
  gap:9px;
}
.key {
  height:66px; border-radius:18px; border:1px solid transparent;
  color:#fff; background:color-mix(in srgb, var(--key) calc(var(--opacity)*100%), transparent);
  font:inherit; font-size:22px; font-weight:600;
  box-shadow:0 5px 16px rgba(0,0,0,.12);
  -webkit-tap-highlight-color:transparent;
}
.key:active { transform:scale(.96); }
.key.operator { background:rgba(108,99,255,.90); }
.key.clear { background:rgba(224,90,71,.90); }
.key.border { border-color:rgba(255,255,255,.28); }
.modal {
  position:fixed; inset:0; z-index:5; background:rgba(0,0,0,.60);
  display:flex; align-items:flex-end; justify-content:center; padding:12px;
}
.hidden { display:none; }
.panel {
  width:min(100%,560px); max-height:90vh; overflow:auto;
  background:#202124; color:#fff; border-radius:26px; padding:20px;
  box-shadow:0 20px 60px rgba(0,0,0,.4);
}
.panel-head { display:flex; justify-content:space-between; align-items:center; }
.panel h2 { margin:0 0 12px; }
.label { display:block; margin:18px 0 8px; font-weight:650; }
.chips { display:flex; flex-wrap:wrap; gap:8px; }
.chips button, .wide, .done {
  border:0; border-radius:13px; padding:11px 13px; color:#fff;
  background:#35363a; font:inherit;
}
.chips button.active { outline:2px solid #8f87ff; }
.wide, .done { width:100%; margin-top:8px; }
.done { background:#6c63ff; font-weight:700; }
input[type=range] { width:100%; }
input[type=checkbox] { width:22px; height:22px; }
.row { display:flex; justify-content:space-between; align-items:center; margin-top:18px; }
.colors { display:flex; flex-wrap:wrap; gap:10px; }
.color {
  width:38px; height:38px; border-radius:11px; border:2px solid transparent;
}
.color.active { border-color:#fff; box-shadow:0 0 0 2px #6c63ff; }
@media (min-height:800px) { .key { height:72px; } }
'''
,
"app.js": r'''
const KEY_LABELS = ["C","⌫","%","÷","7","8","9","×","4","5","6","−","1","2","3","+","00","0",".","="];
const COLORS = ["#252525","#3949AB","#00695C","#6D4C41","#7B1FA2","#455A64","#37474F","#1B5E20"];

const $ = id => document.getElementById(id);
const state = {
  expression: "",
  result: "0",
  theme: localStorage.getItem("theme") || "dark",
  opacity: Number(localStorage.getItem("opacity") || 78),
  color: localStorage.getItem("keyColor") || "#252525",
  borders: localStorage.getItem("borders") !== "false",
  font: localStorage.getItem("font") || "system",
  wallpaper: localStorage.getItem("wallpaper") || ""
};

function save() {
  localStorage.setItem("theme", state.theme);
  localStorage.setItem("opacity", state.opacity);
  localStorage.setItem("keyColor", state.color);
  localStorage.setItem("borders", state.borders);
  localStorage.setItem("font", state.font);
  if (state.wallpaper) localStorage.setItem("wallpaper", state.wallpaper);
}
function apply() {
  document.documentElement.style.setProperty("--key", state.color);
  document.documentElement.style.setProperty("--opacity", state.opacity/100);
  document.documentElement.style.setProperty("--font",
    state.font === "serif" ? "Georgia, serif" :
    state.font === "mono" ? "ui-monospace, monospace" :
    'system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif');
  document.body.classList.toggle("image-mode", state.theme === "image");
  document.body.style.backgroundImage =
    state.theme === "image" && state.wallpaper ? `url("${state.wallpaper}")` : "";
  if (state.theme === "light") {
    document.documentElement.style.setProperty("--bg","#f4f4f4");
    document.documentElement.style.setProperty("--fg","#111");
  } else {
    document.documentElement.style.setProperty("--bg","#101114");
    document.documentElement.style.setProperty("--fg","#fff");
  }
  $("opacity").value = state.opacity;
  $("opacityValue").textContent = `${state.opacity}%`;
  $("borders").checked = state.borders;
  document.querySelectorAll("[data-theme]").forEach(b => b.classList.toggle("active", b.dataset.theme === state.theme));
  document.querySelectorAll("[data-font]").forEach(b => b.classList.toggle("active", b.dataset.font === state.font));
  document.querySelectorAll(".color").forEach(b => b.classList.toggle("active", b.dataset.color === state.color));
}
function render() {
  $("expression").textContent = state.expression;
  $("result").textContent = state.result;
  const box = $("keys");
  box.innerHTML = "";
  KEY_LABELS.forEach(label => {
    const b = document.createElement("button");
    b.className = "key";
    if (["÷","×","−","+","="].includes(label)) b.classList.add("operator");
    if (label === "C") b.classList.add("clear");
    if (state.borders) b.classList.add("border");
    b.textContent = label;
    b.onclick = () => press(label);
    box.appendChild(b);
  });
}
function readableKeyColor(hex) {
  const n = hex.replace("#","");
  const r=parseInt(n.slice(0,2),16), g=parseInt(n.slice(2,4),16), b=parseInt(n.slice(4,6),16);
  return (0.2126*r + 0.7152*g + 0.0722*b) > 148 ? "#111" : "#fff";
}
function updateKeyText() {
  const c = readableKeyColor(state.color);
  document.querySelectorAll(".key:not(.operator):not(.clear)").forEach(k => k.style.color = c);
}
function formatNumber(n) {
  if (!Number.isFinite(n)) throw Error();
  return Number.isInteger(n) ? String(n) : String(Number(n.toFixed(10)));
}
function evaluate(expr) {
  if (!expr.trim()) return 0;
  let s = expr.replace(/×/g,"*").replace(/÷/g,"/");
  if (!/^[0-9.+\-*/%()\s]+$/.test(s)) throw Error();
  // Simple recursive-descent parser; no eval().
  let i=0;
  const skip=()=>{while(/\s/.test(s[i]||""))i++;};
  const number=()=>{skip(); const start=i; while(/[0-9.]/.test(s[i]||""))i++; if(start===i)throw Error(); return Number(s.slice(start,i));};
  const factor=()=>{skip(); let sign=1; if(s[i]==="+"){i++;}else if(s[i]==="-"){sign=-1;i++;} return sign*number();};
  const term=()=>{let v=factor(); for(;;){skip(); const op=s[i]; if(!["*","/","%"].includes(op))return v; i++; const d=factor(); if((op==="/"||op==="%")&&d===0)throw Error(); v=op==="*" ? v*d : op==="/" ? v/d : v%d;}};
  const exprp=()=>{let v=term(); for(;;){skip(); const op=s[i]; if(!["+","-"].includes(op))return v; i++; const d=term(); v=op==="+"?v+d:v-d;}};
  const value=exprp(); skip(); if(i!==s.length || !Number.isFinite(value))throw Error(); return value;
}
function refreshResult() {
  try { state.result = formatNumber(evaluate(state.expression)); }
  catch { if (state.expression) state.result = "…"; }
}
function press(k) {
  if(k==="C"){state.expression="";state.result="0";}
  else if(k==="⌫"){state.expression=state.expression.slice(0,-1);refreshResult(); if(!state.expression)state.result="0";}
  else if(k==="="){try{state.result=formatNumber(evaluate(state.expression));}catch{state.result="Error";}}
  else {
    state.expression += k==="÷"?"/":k==="×"?"*":k==="−"?"-":k;
    refreshResult();
  }
  render(); updateKeyText();
}
$("settingsBtn").onclick=()=>{$("settings").classList.remove("hidden");apply();};
$("closeSettings").onclick=$("done").onclick=()=>{$("settings").classList.add("hidden");};
document.querySelectorAll("[data-theme]").forEach(b=>b.onclick=()=>{state.theme=b.dataset.theme;save();apply();});
document.querySelectorAll("[data-font]").forEach(b=>b.onclick=()=>{state.font=b.dataset.font;save();apply();});
$("opacity").oninput=e=>{state.opacity=Number(e.target.value);save();apply();};
$("borders").onchange=e=>{state.borders=e.target.checked;save();render();};
$("wallpaperBtn").onclick=()=>$("wallpaperInput").click();
$("wallpaperInput").onchange=e=>{
  const file=e.target.files[0]; if(!file)return;
  const reader=new FileReader();
  reader.onload=()=>{state.wallpaper=reader.result;state.theme="image";save();apply();};
  reader.readAsDataURL(file);
};
$("colors").innerHTML=COLORS.map(c=>`<button class="color" style="background:${c}" data-color="${c}" aria-label="${c}"></button>`).join("");
document.querySelectorAll(".color").forEach(b=>b.onclick=()=>{state.color=b.dataset.color;save();apply();render();updateKeyText();});
document.addEventListener("keydown",e=>{
  const map={"Enter":"=","Backspace":"⌫","Escape":"C","/":"÷","*":"×","-":"−"};
  const k=map[e.key] || e.key;
  if(KEY_LABELS.includes(k)){e.preventDefault();press(k);}
});
apply(); render(); updateKeyText();
''',

"README.md": r'''
# Custom Calculator - Mobile Web Version

## Run on phone
1. Extract this ZIP.
2. Open `index.html` in a browser, or open the folder in Acode.
3. The app works without a server for normal use.

## Features
- Basic calculator operations
- Light / Dark / Image wallpaper modes
- File picker for images; Android Files can expose Google Drive
- Key opacity and color
- Borders
- Font choices
- LocalStorage persistence
- Mobile responsive UI

## Note about Google Drive
The file picker uses the browser/Android file-selection interface. On Android, Google Drive may appear as a provider if installed and enabled. No private Google Drive API credentials are required.
'''
}

for rel, content in files.items():
    p=root/rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(textwrap.dedent(content).strip()+"\n", encoding="utf-8")

zip_path=Path("/mnt/data/CustomCalculatorWeb.zip")
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file(): z.write(p,p.relative_to(root.parent))

print(zip_path)
