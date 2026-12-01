<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Démo A05 MiniBoutique</title>
<style>
:root{--bg:#eef2f6;--card:#fff;--fg:#142033;--muted:#526077;--line:#c9d2de;--accent:#2457d6;--on:#fff;--bad:#b3261e;--ok:#17703f}
@media (prefers-color-scheme:dark){:root{--bg:#0f1520;--card:#192232;--fg:#e8edf5;--muted:#a8b4c8;--line:#344158;--accent:#8aabff;--on:#0f1520;--bad:#ff9189;--ok:#6fd69a;color-scheme:dark}}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.5 system-ui,sans-serif}
main{max-width:34rem;margin:auto;padding:20px 16px;display:flex;flex-direction:column;gap:14px}
h1{font-size:1.4rem;margin:0}h2{font-size:1.15rem;margin:0}p{margin:0}
.warn{border:2px dashed var(--bad);padding:8px 12px;font-size:.9rem}
.step{font-weight:700;color:var(--accent)}
.site{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
.bar{border-bottom:1px solid var(--line);padding:8px 14px;font:13px monospace;color:var(--muted)}
.screen,form{display:flex;flex-direction:column;gap:12px}.screen{padding:18px}
label{display:flex;flex-direction:column;gap:4px;font-weight:600}
input{font:inherit;padding:10px;border:1px solid var(--line);border-radius:6px;background:var(--bg);color:var(--fg)}
button{font:inherit;font-weight:700;padding:11px;border-radius:6px;border:1px solid var(--accent);background:var(--accent);color:var(--on);cursor:pointer}
button.sec{background:transparent;color:var(--accent)}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.bad{color:var(--bad);font-weight:700}.ok{color:var(--ok);font-weight:700}
ul{margin:0;padding-left:20px}
.say{border:1px solid var(--line);border-radius:10px;padding:12px 14px}
.say b{display:block;color:var(--muted);font-size:.85rem}
[hidden]{display:none!important}
</style>
</head>
<body>
<main>
<h1>A05 : Mauvaise configuration de sécurité</h1>
<p class="warn">Simulation avec un site et des données inventés. Rien n'est envoyé. N'écris aucun vrai mot de passe.</p>
<p class="step" id="step" aria-live="polite"></p>
<section class="site"><div class="bar" id="url"></div><div class="screen" id="screen" aria-live="polite"></div></section>
<div class="say"><b>Phrase à dire</b><p id="say"></p></div>
<button class="sec" id="toggle" type="button">Masquer les phrases</button>
<button class="sec" id="reset" type="button">Recommencer</button>
</main>
<script>
const $=id=>document.getElementById(id);
let state, pass;
const login='<h2>MiniBoutique : connexion admin</h2><form id="f"><label>Identifiant<input id="u" autocomplete="off" autocapitalize="none"></label><label>Mot de passe (fictif)<input id="p" autocomplete="off" autocapitalize="none"></label><button>Se connecter</button><p id="msg" role="alert"></p></form>';
const views={
 attack:{step:"Étape 1 sur 4 : le problème",html:login,say:"Le site vient d'être installé. J'essaie l'identifiant admin et le mot de passe admin."},
 hacked:{step:"Étape 2 sur 4 : les conséquences",html:'<p class="bad">Connexion réussie avec le mot de passe par défaut</p><h2>Espace administrateur</h2><ul><li>Client fictif 1 : commande de 2 cahiers</li><li>Client fictif 2 : commande d\'un sac</li></ul><button id="next">Corriger le réglage</button>',say:"Ça marche. Une personne non autorisée pourrait voir les commandes des clients, car le mot de passe par défaut n'a pas été changé."},
 fix:{step:"Étape 3 sur 4 : la correction",html:'<h2>Changer le mot de passe</h2><form id="f"><label>Nouveau mot de passe inventé (12 caractères minimum)<input id="p" autocomplete="off" autocapitalize="none"></label><button>Enregistrer</button><p id="msg" role="alert"></p></form>',say:"Je suis maintenant le responsable du site. Je remplace le mot de passe par défaut par un mot de passe long et difficile à deviner."},
 retry:{step:"Étape 4 sur 4 : le test",html:login,say:"Je vérifie la correction en essayant encore admin et admin."},
 safe:{step:"Terminé",html:'<p class="ok">Accès refusé : admin / admin ne fonctionne plus</p><p>Le réglage dangereux est corrigé.</p>',say:"L'accès est refusé. Installer un site ne suffit pas, il faut aussi bien le configurer."}
};
function show(name){
 state=name;const v=views[name];
 $("step").textContent=v.step;$("screen").innerHTML=v.html;$("say").textContent=v.say;
 $("url").textContent="miniboutique.example/"+(name==="hacked"?"admin":name==="fix"?"reglages":"connexion");
 if($("next"))$("next").onclick=()=>show("fix");
 if($("f"))$("f").onsubmit=submit;
}
function submit(e){
 e.preventDefault();
 const p=$("p").value, m=$("msg");m.className="bad";
 if(state==="fix"){
  if(p.length<12||p.toLowerCase().includes("admin")){m.textContent="Choisis au moins 12 caractères, sans le mot admin.";return}
  pass=p;show("retry");return;
 }
 const u=$("u").value.trim();
 if(state==="attack"){
  if(u==="admin"&&p==="admin")show("hacked");else m.textContent="Pour la démo, écris admin dans les deux cases.";
 }else if(u==="admin"&&p==="admin")show("safe");
 else m.textContent=(u==="admin"&&p===pass)?"Ce nouveau mot de passe est correct. Pour le test, essaie admin / admin.":"Pour le test, écris admin dans les deux cases.";
}
$("reset").onclick=()=>{pass="";show("attack")};
$("toggle").onclick=()=>{const s=document.querySelector(".say");s.hidden=!s.hidden;$("toggle").textContent=s.hidden?"Afficher les phrases":"Masquer les phrases"};
show("attack");
</script>
</body>
</html># d-mon-A05
