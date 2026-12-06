<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MathGenius AI - Correction & IA Scolaire</title>
<style>
*{box-sizing:border-box;font-family:Arial, sans-serif}
body{background:#0a0a12;color:#fff;margin:0;padding:0}
header{background:#111122;padding:15px 20px;display:flex;justify-content:space-between;align-items:center;border-bottom:2px solid #00ffcc;position:sticky;top:0;z-index:10}
.logo{font-size:22px;font-weight:900;color:#00ffcc}.logo span{color:#a855f7}
.btn{background:#00ffcc;color:#000;border:none;padding:10px 16px;border-radius:20px;font-weight:700;cursor:pointer}
.btn2{background:#a855f7;color:#fff;border:none;padding:10px 16px;border-radius:20px;font-weight:700;cursor:pointer}
.container{max-width:1200px;margin:auto;padding:20px;display:grid;grid-template-columns:1fr 1fr;gap:20px}
@media(max-width:850px){.container{grid-template-columns:1fr}}
.card{background:#151528;border:1px solid #2a2a4a;border-radius:16px;padding:20px}
h2{color:#00ffcc;margin-top:0} h3{color:#ffcc00}
input,select,textarea{width:100%;padding:12px;margin:8px 0;border-radius:10px;border:1px solid #333;background:#0f0f1e;color:#fff;outline:none}
button.calc{width:100%;padding:13px;background:linear-gradient(90deg,#00ffcc,#a855f7);border:none;border-radius:10px;font-weight:900;cursor:pointer;color:#000;font-size:16px}
.result{background:#0f0f1e;border-left:4px solid #00ffcc;padding:12px;border-radius:8px;white-space:pre-wrap;margin-top:12px;line-height:1.6}
.led-box{position:relative;padding:4px;border-radius:18px;background:linear-gradient(45deg,#00ffcc,#ff00ff,#00ccff,#ffff00,#00ffcc);background-size:400% 400%;animation:led 3s linear infinite}
@keyframes led{0%{background-position:0% 50%}50%{background-position:100% 50%}100%{background-position:0% 50%}}
.led-inner{background:#151528;border-radius:14px;padding:16px}
.chat{height:320px;overflow-y:auto;background:#0a0a12;border-radius:10px;padding:10px;margin-bottom:10px}
.msg{padding:10px;border-radius:10px;margin:8px 0;max-width:90%}
.user{background:#00ffcc;color:#000;margin-left:auto;text-align:right}
.ai{background:#2a2a4a}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.8);justify-content:center;align-items:center;z-index:99}
.modal-content{background:#151528;padding:25px;border-radius:16px;width:92%;max-width:450px;max-height:85vh;overflow:auto}
.social{width:100%;padding:11px;margin:5px 0;border-radius:10px;border:none;cursor:pointer;font-weight:700}
footer{text-align:center;padding:20px;color:#888;font-size:13px}
footer a{color:#00ffcc;cursor:pointer}
.badge{display:inline-block;background:#222244;padding:5px 10px;border-radius:20px;font-size:12px;margin:3px}
</style>
</head>
<body>

<header>
<div class="logo">MathGenius <span>AI</span> 🧠</div>
<div>
<button class="btn" onclick="openModal('loginModal')">Connexion</button>
<button class="btn2" onclick="openModal('registerModal')">S'inscrire</button>
</div>
</header>

<div style="text-align:center;padding:10px">
<span class="badge">✅ Maths</span><span class="badge">📐 Géométrie</span><span class="badge">📚 Français</span><span class="badge">🌍 Histoire-Géo</span><span class="badge">🔬 SVT / Physique</span><span class="badge">🇬🇧 Anglais</span>
</div>

<div class="container">
<!-- CORRECTION MATHS -->
<div class="card">
<h2>📐 Correcteur Maths & Géométrie</h2>
<p>Écris ton exercice, le site corrige et montre la démonstration.</p>
<label>Ton exercice / équation :</label>
<input id="exo" placeholder="Ex: 2x + 4 = 10  ou  aire rectangle 5 x 3  ou  pythagore 3 4">
<label>Type :</label>
<select id="type">
<option value="equation">Équation (ex: 2x+4=10)</option>
<option value="aire">Aire / Périmètre</option>
<option value="pythagore">Théorème de Pythagore</option>
<option value="thales">Théorème de Thalès</option>
</select>
<button class="calc" onclick="corriger()">CORRIGER + VOIR DÉMONSTRATION ✨</button>
<div id="resMath" class="result">Résultat ici...</div>

<h3 style="margin-top:20px">📏 Géométrie rapide</h3>
<input id="g1" type="number" placeholder="Longueur / 1er côté">
<input id="g2" type="number" placeholder="Largeur / 2ème côté">
<button class="calc" onclick="geo()">Calculer Aire, Périmètre, Diagonale</button>
<div id="resGeo" class="result">...</div>
</div>

<!-- IA AVEC LED -->
<div class="card">
<h2>🤖 IA Scolaire - Toutes matières</h2>
<p>Pose ta question, l'IA répond comme un prof.</p>
<div class="led-box">
<div class="led-inner">
<div id="chat" class="chat">
<div class="msg ai">👋 Salut ! Je suis ton IA. Demande-moi : "c'est quoi Pythagore ?", "conjugue être", "capitale du Congo ?", "photosynthèse ?", "2x+5=15"...</div>
</div>
<input id="qIA" placeholder="Écris ta question ici... Ex: Explique la photosynthèse" onkeypress="if(event.key==='Enter') poser()">
<button class="calc" onclick="poser()">Envoyer à l'IA 🚀</button>
<p style="font-size:12px;color:#aaa;text-align:center">💡 Lumières LED activées - Zone IA</p>
</div>
</div>
<div style="margin-top:15px">
<h3>Exercices populaires :</h3>
<button class="btn" onclick="exemple('Résous 3x + 6 = 18')">3x+6=18</button>
<button class="btn" onclick="exemple('Explique le théorème de Pythagore')">Pythagore</button>
<button class="btn" onclick="exemple('C’est quoi la photosynthèse ?')">Photosynthèse</button>
</div>
</div>
</div>

<footer>
<a onclick="openModal('privacyModal')">Politique de Confidentialité</a> • <a onclick="openModal('cguModal')">Conditions d'utilisation</a><br>
© 2026 MathGenius AI - Tous droits réservés - Fait pour les élèves du Congo et partout dans le monde
</footer>

<!-- MODAL CONNEXION -->
<div id="loginModal" class="modal"><div class="modal-content">
<h2>Connexion</h2>
<button class="social" style="background:#fff;color:#000" onclick="social('Google')">🔵 Continuer avec Google</button>
<button class="social" style="background:#1877F2;color:#fff" onclick="social('Facebook')">Continuer avec Facebook</button>
<button class="social" style="background:#000;color:#fff;border:1px solid #fff" onclick="social('Apple')">🍎 Continuer avec Apple</button>
<button class="social" style="background:#25D366;color:#fff" onclick="social('WhatsApp')">Continuer avec WhatsApp</button>
<hr>
<input id="loginEmail" placeholder="Email ou numéro">
<input id="loginPass" type="password" placeholder="Mot de passe">
<button class="calc" onclick="connexion()">Se connecter</button>
<p style="font-size:12px">Pas de compte ? <a onclick="closeAll();openModal('registerModal')" style="color:#00ffcc">S'inscrire</a></p>
<button onclick="closeAll()">Fermer</button>
</div></div>

<!-- MODAL INSCRIPTION -->
<div id="registerModal" class="modal"><div class="modal-content">
<h2>Créer un compte gratuit</h2>
<input id="regName" placeholder="Nom complet">
<input id="regEmail" placeholder="Email ou numéro de téléphone">
<input id="regPass" type="password" placeholder="Mot de passe">
<select><option>Classe : 6ème</option><option>5ème</option><option>4ème</option><option>3ème</option><option>Seconde</option><option>Première</option><option>Terminale</option><option>Université</option></select>
<label><input type="checkbox" checked> J'accepte la politique de confidentialité</label>
<button class="calc" onclick="inscription()">Créer mon compte 🎉</button>
<button onclick="closeAll()">Fermer</button>
</div></div>

<!-- CONFIDENTIALITÉ -->
<div id="privacyModal" class="modal"><div class="modal-content">
<h2>🔒 Politique de Confidentialité</h2>
<p><b>1. Données collectées :</b> Nom, email, classe, questions posées. Nous ne vendons jamais vos données.</p>
<p><b>2. Utilisation :</b> Pour améliorer vos corrections et personnaliser l'IA.</p>
<p><b>3. Sécurité :</b> Vos mots de passe sont cryptés. Vos données restent privées.</p>
<p><b>4. Cookies :</b> Uniquement pour garder votre session connectée.</p>
<p><b>5. Suppression :</b> Vous pouvez demander la suppression de votre compte à tout moment en nous contactant.</p>
<p><b>6. Mineurs :</b> Les élèves de moins de 18 ans doivent avoir l'accord d'un parent.</p>
<button onclick="closeAll()">J'ai compris</button>
</div></div>

<div id="cguModal" class="modal"><div class="modal-content">
<h2>📜 Conditions d'utilisation</h2>
<p>Ce site est un outil d'aide scolaire. Il ne remplace pas le professeur. L'élève doit comprendre la démonstration, pas juste copier. Toute triche en examen est interdite. L'IA peut faire des erreurs, vérifiez toujours avec votre prof.</p>
<button onclick="closeAll()">Fermer</button>
</div></div>

<script>
function openModal(id){document.getElementById(id).style.display='flex'}
function closeAll(){document.querySelectorAll('.modal').forEach(m=>m.style.display='none')}
function social(p){alert('Connexion avec '+p+' : En version réelle, connectez votre compte '+p+' via Firebase / Google Auth. Démo activée, vous êtes connecté !');closeAll()}
function connexion(){alert('Bienvenue ! Connexion réussie (démo). En version réelle, vos données sont vérifiées.');closeAll()}
function inscription(){let n=document.getElementById('regName').value;alert('Bienvenue '+n+' ! Compte créé avec succès. Vous pouvez maintenant utiliser l\'IA illimitée.');closeAll()}

function corriger(){
let exo=document.getElementById('exo').value.toLowerCase().trim();
let type=document.getElementById('type').value;
let out=document.getElementById('resMath');
if(!exo){out.innerText='Écris d\'abord ton exercice.';return}
// Équation simple ax+b=c
let m=exo.match(/(-?\d*\.?\d*)x\s*\+\s*(-?\d*\.?\d*)\s*=\s*(-?\d*\.?\d*)/);
if(m){
let a=parseFloat(m[1]||'1'),b=parseFloat(m[2]),c=parseFloat(m[3]);
let x=(c-b)/a;
out.innerText=`✅ CORRECTION : ${exo}\n\n📝 DÉMONSTRATION ÉTAPE PAR ÉTAPE :\n1) On a : ${a}x + ${b} = ${c}\n2) On enlève ${b} des deux côtés : ${a}x = ${c} - ${b} = ${c-b}\n3) On divise par ${a} : x = ${c-b} / ${a}\n\n🎯 RÉSULTAT : x = ${x}\n\n🔍 VÉRIFICATION : ${a}*${x} + ${b} = ${a*x+b} ✅ C'est bon !`;
return;
}
if(type==='pythagore'||exo.includes('pythagore')){
out.innerText=`📐 THÉORÈME DE PYTHAGORE\n\nDans un triangle rectangle, Hypoténuse² = Côté1² + Côté2²\n\nExemple : Si côtés = 3 et 4\nHyp² = 3² + 4² = 9 + 16 = 25\nHyp = √25 = 5\n\n✅ DÉMONSTRATION : On dessine un carré sur chaque côté, l'aire du grand carré = somme des deux petits.`;
return;
}
if(type==='thales'||exo.includes('thales')){
out.innerText=`📐 THÉORÈME DE THALÈS\n\nSi deux droites sont parallèles, alors les segments sont proportionnels :\nAB / AC = AD / AE\n\nDÉMONSTRATION :\n1) On repère les deux triangles emboîtés\n2) On écrit les rapports égaux\n3) Produit en croix pour trouver la longueur manquante.`;
return;
}
if(exo.includes('aire')||exo.includes('rectangle')){
out.innerText=`📐 AIRE RECTANGLE\nFormule : Aire = Longueur × Largeur\nPérimètre = 2 × (L + l)\n\nExemple : L=5, l=3\nAire = 5 × 3 = 15\nPérimètre = 2 × (5+3) = 16\n\nDémonstration : On compte les petits carrés de 1x1 dans le rectangle.`;
return;
}
out.innerText=`✅ Exercice reçu : ${exo}\n\n💡 Méthode générale :\n1) Recopie l'énoncé\n2) Identifie la formule (Pythagore, Thalès, Aire...)\n3) Remplace les nombres\n4) Calcule étape par étape\n5) Vérifie ton résultat\n\nPose la même question à l'IA à droite pour une démonstration détaillée !`;
}
function geo(){
let a=parseFloat(document.getElementById('g1').value),b=parseFloat(document.getElementById('g2').value);
if(!a||!b){document.getElementById('resGeo').innerText='Mets les 2 nombres.';return}
let aire=a*b, per=2*(a+b), diag=Math.sqrt(a*a+b*b).toFixed(2);
document.getElementById('resGeo').innerText=`📏 RÉSULTATS :\nAire = ${a} × ${b} = ${aire}\nPérimètre = 2×(${a}+${b}) = ${per}\nDiagonale (Pythagore) = √(${a}²+${b}²) = ${diag}\n\nDémonstration : Diagonale² = ${a}² + ${b}² = ${a*a+b*b}`;
}
function exemple(t){document.getElementById('qIA').value=t;poser()}
function poser(){
let q=document.getElementById('qIA').value.trim();if(!q) return;
let chat=document.getElementById('chat');
chat.innerHTML+=`<div class="msg user">${q}</div>`;
let rep=reponseIA(q.toLowerCase());
setTimeout(()=>{chat.innerHTML+=`<div class="msg ai">${rep}</div>`;chat.scrollTop=chat.scrollHeight},400);
document.getElementById('qIA').value='';chat.scrollTop=chat.scrollHeight;
}
function reponseIA(q){
if(q.includes('pythagore')) return '📐 <b>Pythagore :</b> Dans un triangle rectangle, le carré de l\'hypoténuse = somme des carrés des 2 autres côtés. Ex: 3-4-5 car 3²+4²=5². Il sert à calculer une longueur manquante.';
if(q.includes('photosynth')) return '🌱 <b>Photosynthèse :</b> La plante prend CO2 + eau + lumière du soleil → elle fabrique du sucre + oxygène. C\'est grâce à la chlorophylle dans les feuilles. C\'est pour ça que les plantes sont vertes.';
if(q.includes('congo')||q.includes('capitale')) return '🇨🇬 <b>Congo-Brazzaville :</b> Capitale = Brazzaville. Fleuve Congo, langue officielle français, monnaie FCFA. Capitale de la RDC voisine = Kinshasa.';
if(q.includes('francais')||q.includes('conjug')||q.includes('être')) return '📚 <b>Verbe ÊTRE au présent :</b> je suis, tu es, il est, nous sommes, vous êtes, ils sont. Ex: Je suis élève à Brazzaville.';
if(q.includes('anglais')||q.includes('hello')) return '🇬🇧 <b>Anglais :</b> Hello = Bonjour, Thank you = Merci, I am a student = Je suis élève. Veux-tu que je te traduise une phrase ?';
if(q.includes('histoire')||q.includes('guerre')) return '🌍 <b>Histoire :</b> Dis-moi quel chapitre : 1ère Guerre Mondiale (1914-1918), 2ème (1939-1945), Indépendance du Congo (15 août 1960)...';
if(q.includes('math')||q.includes('équation')||q.includes('2x')||q.includes('3x')) return '🧮 Pour résoudre une équation : 1) Mets les x d\'un côté, les nombres de l\'autre. 2) Divise. Ex: 2x+4=10 → 2x=6 → x=3. Écris ton équation exacte dans le correcteur à gauche pour la démonstration complète.';
if(q.includes('sciences')||q.includes('eau')||q.includes('corps')) return '🔬 <b>Sciences :</b> Le corps humain a 206 os, le cœur bat ~100 000 fois par jour. L\'eau c\'est H2O. Pose-moi une question précise sur le chapitre.';
if(q.includes('bonjour')||q.includes('salut')) return 'Salut ! 👋 Je suis là pour t\'aider. Tu veux réviser quelle matière ? Maths, Français, Histoire, SVT, Anglais, Physique ?';
return '✅ Bonne question ! <b>Réponse générale :</b> Pour bien réussir, 1) Relis ton cours, 2) Fais un exemple simple, 3) Vérifie avec la démonstration. Reformule ta question avec plus de détails : ex "Explique Pythagore avec un exemple" ou "Conjugue le verbe avoir". Je peux t\'aider en Maths, Français, Anglais, Histoire-Géo, SVT, Physique, Chimie.';
}
</script>
</body>
</html>