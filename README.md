<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>GTVZ HUB – Pegar chave</title>
<style>
:root{--bg:#0f0f13;--card:#181820;--line:#2c2c38;--txt:#ececf1;--mut:#9a9aa8;--g:#00e676;--r:#ff5252}
*{box-sizing:border-box}
body{margin:0;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);min-height:100vh;display:flex;align-items:center;justify-content:center;padding:16px;background:var(--bg);color:var(--txt);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{width:100%;max-width:460px;background:var(--card);border:1px solid var(--line);border-radius:16px;padding:22px}
h1{margin:0 0 4px;font-size:20px}h1 b{color:var(--g)}
p{margin:6px 0;color:var(--mut)}
.tabs{display:flex;gap:8px;margin:16px 0;flex-wrap:wrap}
.tab,.btn{border:2px solid #000;border-radius:10px;padding:11px 14px;font:700 13px system-ui,sans-serif;cursor:pointer;background:var(--g);color:#fff;text-shadow:0 0 2px #000}
.tab{flex:1;min-width:110px;background:#242430;color:var(--txt);border:1px solid var(--line);text-shadow:none}
.tab.on{background:var(--g);color:#fff;border:2px solid #000;text-shadow:0 0 2px #000}
.btn{width:100%;margin-top:8px}.btn:disabled{opacity:.45;cursor:not-allowed}
.step{border:1px solid var(--line);border-radius:12px;padding:12px;margin-top:10px}
.step.done{border-color:var(--g)}.step h2{margin:0;font-size:14px}
.msg{margin-top:10px;font-size:13px;color:var(--r);min-height:18px}
.key{margin-top:12px;padding:14px;border-radius:12px;background:#0b0b0f;border:1px dashed var(--g);text-align:center;font:700 17px ui-monospace,Menlo,Consolas,monospace;letter-spacing:.5px;word-break:break-all;user-select:all}
.bar{height:6px;border-radius:3px;background:var(--line);margin-top:12px;overflow:hidden}.bar i{display:block;height:100%;width:100%;background:var(--g);transition:width 1s linear}
.hide{display:none}
</style>
</head>
<body>
<main>
  <h1><b>GTVZ HUB</b> · Pegar chave</h1>
  <p>Escolha o script, se inscreva nos 2 canais e a chave é liberada.</p>

  <div class="tabs" id="tabs"></div>

  <div id="flow">
    <div class="step" id="s1"><h2>Passo 1 · Inscreva-se no canal 1</h2>
      <button class="btn" id="o1">ABRIR CANAL 1</button>
      <button class="btn hide" id="k1" disabled>JÁ ME INSCREVI</button></div>
    <div class="step" id="s2"><h2>Passo 2 · Inscreva-se no canal 2</h2>
      <button class="btn" id="o2">ABRIR CANAL 2</button>
      <button class="btn hide" id="k2" disabled>JÁ ME INSCREVI</button></div>
    <button class="btn" id="bk" disabled>LIBERAR CHAVE</button>
    <div class="msg" id="msg"></div>
  </div>

  <div id="reveal" class="hide">
    <p>Sua chave (<span id="rn"></span>):</p>
    <div class="key" id="key"></div>
    <button class="btn" id="copy">COPIAR CHAVE</button>
    <div class="bar"><i id="bar"></i></div>
    <p>A chave some em <b id="left">50</b>s. Cole no script agora.</p>
  </div>
</main>

<script>
/* ===== CONFIGURAÇÃO (edite aqui) ===== */
const CONFIG = {
  channels: [
    "https://www.youtube.com/@gt_psicopata?sub_confirmation=1",   // canal 1
    "https://www.youtube.com/@leproso-7?sub_confirmation=1"       // canal 2
  ],
  minSubSeconds: 10,         // tempo mínimo antes de poder confirmar cada inscrição
  keySeconds: 50,            // quanto tempo a chave fica na tela
  progressTTLMinutes: 15,    // progresso expira sozinho
  scripts: {
    lite:   { name: "MM2 LITE",   k: "R1RWWl9LU0I4MjZCRU4wMjczNg==" },
    banana: { name: "MM2 BANANA", k: "R1RWWl9YV05SSThQVk8zNg==" },
    mobile: { name: "MOBILE",     k: "R1RWWl85UThSVkZIUDU4Mg==" }
  }
};

const $ = id => document.getElementById(id);
const LS = "gtvz_progress";
let timer = null;

function load(){ let p = null; try{ p = JSON.parse(localStorage.getItem(LS)||"null"); }catch(e){} p = p || mem;
  return (p && Date.now() < p.exp) ? p : null; }
let mem = null; // reserva em memória caso o armazenamento do navegador esteja bloqueado
function save(p){ p.exp = Date.now() + CONFIG.progressTTLMinutes*60000; mem = p; try{ localStorage.setItem(LS, JSON.stringify(p)); }catch(e){} }
function clearAll(){ mem = null; try{ localStorage.removeItem(LS); }catch(e){} }
function say(t){ $("msg").textContent = t || ""; }

function render(){
  const p = load() || { script: "lite" };
  $("tabs").innerHTML = "";
  Object.entries(CONFIG.scripts).forEach(([id, s]) => {
    const b = document.createElement("button");
    b.className = "tab" + (p.script === id ? " on" : "");
    b.textContent = s.name;
    b.onclick = () => { clearAll(); save({ script: id }); say(""); render(); };
    $("tabs").appendChild(b);
  });
  [1, 2].forEach(n => {
    const done = !!p["d" + n], at = p["t" + n];
    $("s" + n).classList.toggle("done", done);
    $("o" + n).classList.toggle("hide", done || !!at);
    $("k" + n).classList.toggle("hide", done || !at);
    $("k" + n).disabled = !at || (Date.now() - at) < CONFIG.minSubSeconds*1000;
  });
  $("bk").disabled = !(p.d1 && p.d2);
  return p;
}

[1, 2].forEach(n => {
  $("o" + n).onclick = () => {
    const url = CONFIG.channels[n - 1];
    if(!/^https?:\/\//.test(url)){ say("Canal " + n + " ainda não configurado no CONFIG."); return; }
    const p = load() || { script: "lite" };
    window.open(url, "_blank", "noopener");
    p["t" + n] = Date.now(); save(p); render();
    const t = setInterval(() => { render(); const q = load(); if(!q || q["d" + n] || !$("k" + n).disabled) clearInterval(t); }, 1000);
  };
  $("k" + n).onclick = () => {
    const p = load(); if(!p) return;
    p["d" + n] = true; save(p); say(""); render();
  };
});

$("bk").onclick = () => {
  const p = load();
  if(!p || !p.d1 || !p.d2) return;
  clearAll();                      // consome o progresso: recarregar a página reinicia tudo
  showKey(p.script);
};

function showKey(id){
  const s = CONFIG.scripts[id];
  $("flow").classList.add("hide"); $("tabs").classList.add("hide");
  $("reveal").classList.remove("hide");
  $("rn").textContent = s.name;
  $("key").textContent = atob(s.k);
  let left = CONFIG.keySeconds, copied = false;
  $("left").textContent = left; $("bar").style.width = "100%";
  $("copy").onclick = () => { navigator.clipboard.writeText(atob(s.k)).then(()=>{ copied = true; $("copy").textContent = "COPIADO ✔"; }).catch(()=>{}); };
  clearInterval(timer);
  timer = setInterval(() => {
    left--; $("left").textContent = left; $("bar").style.width = (left/CONFIG.keySeconds*100) + "%";
    if(left <= 0){
      clearInterval(timer);
      $("key").textContent = "";                                   // some da tela
      if(copied) navigator.clipboard.writeText("").catch(()=>{});  // limpa a área de transferência
      clearAll();
      location.replace(location.pathname);                          // reinicia o site
    }
  }, 1000);
}

render();
</script>
</body>
</html>
