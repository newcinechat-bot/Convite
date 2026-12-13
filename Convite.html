<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Convite Real - App de Convites</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@700&family=Poppins:wght@400;700&display=swap" rel="stylesheet">
<style>
body{font-family:Poppins,Arial;margin:0;background:#fdf2f8;color:#1f2937}
header{background:linear-gradient(90deg,#db2777,#7c3aed);color:#fff;padding:14px;text-align:center;position:sticky;top:0;z-index:99}
.card{background:#fff;margin:12px;padding:16px;border-radius:18px;box-shadow:0 4px 16px rgba(0,0,0,.08)}
input,select,textarea{width:100%;padding:12px;margin:6px 0 10px;border:1px solid #e5e7eb;border-radius:12px;box-sizing:border-box;font-size:15px}
label{font-weight:700;font-size:13px}
button{width:100%;padding:13px;border:0;border-radius:12px;font-weight:800;font-size:16px;cursor:pointer;margin-top:6px}
.pink{background:#db2777;color:#fff}.purple{background:#7c3aed;color:#fff}.gold{background:#facc15}.gray{background:#e5e7eb}.green{background:#16a34a;color:#fff}
.nomeRubricado{font-family:'Great Vibes',cursive;font-size:64px;text-align:center;line-height:1.1;cursor:pointer;transition:transform .3s}
.nomeRubricado:active{transform:scale(1.1) rotate(-2deg)}
.fotoCapa{width:180px;height:180px;border-radius:50%;object-fit:cover;border:5px solid #facc15;box-shadow:0 10px 25px rgba(0,0,0,.3);display:block;margin:10px auto}
#mapa{height:280px;border-radius:14px;z-index:1}
.convidado{display:flex;gap:10px;align-items:center;border:1px solid #eee;padding:10px;border-radius:14px;margin-bottom:8px}
.convidado img{width:60px;height:60px;border-radius:50%;object-fit:cover}
.badge{padding:4px 10px;border-radius:99px;font-size:11px;font-weight:800}
.temas{display:flex;gap:8px;flex-wrap:wrap}
.temas button{width:auto;padding:10px 14px}
</style></head><body>
<header><h2 style="margin:0">💌 Convite Real</h2><p style="margin:2px;font-size:13px">Aniversário • Casamento • 15 Anos • Batizado • Chá • Formatura</p></header>

<div class="card"><h3>🎉 1 - Crie seu Convite</h3>
<label>Qual a modalidade?</label>
<div class="temas">
<button class="pink" onclick="setModalidade('Aniversário','🎂')">🎂 Aniversário</button>
<button class="purple" onclick="setModalidade('Casamento','💍')">💍 Casamento</button>
<button class="gold" onclick="setModalidade('15 Anos','👑')">👑 15 Anos</button>
<button class="green" onclick="setModalidade('Batizado','👶')">👶 Batizado</button>
<button class="gray" onclick="setModalidade('Chá de Bebê','🍼')">🍼 Chá</button>
<button class="gray" onclick="setModalidade('Formatura','🎓')">🎓 Formatura</button>
</div>
<p><b>Escolhido:</b> <span id="modalidadeTxt">Aniversário 🎂</span></p>
<label>Nome do Aniversariante / Noiva / Noivo *</label>
<input id="nomeHomenageado" placeholder="Ex: Maria Clara" maxlength="60" oninput="atualizarPrevia()">
<label>📸 Foto do Aniversariante / Noiva / Noivo - direto da galeria</label>
<input type="file" id="fotoHomenageado" accept="image/*">
<img id="previewHomenageado" class="fotoCapa" style="display:none">
<label>Data da Festa *</label><input id="dataFesta" type="datetime-local">
<label>Local da Festa *</label><input id="localFesta" placeholder="Ex: Salão Casa Blanca - Sobradinho DF" oninput="atualizarPrevia()">
<label>Mensagem do convite</label><textarea id="mensagem" placeholder="Ex: Venha celebrar comigo esse dia tão especial!">Venha celebrar comigo esse dia tão especial! Sua presença é o melhor presente!</textarea>
<label>Cor do convite</label><select id="corTema" onchange="atualizarPrevia()"><option value="#db2777">Rosa - Aniversário / 15 Anos</option><option value="#7c3aed">Roxo - Casamento</option><option value="#2563eb">Azul - Aniversário Menino</option><option value="#16a34a">Verde - Batizado</option><option value="#b45309">Dourado - Casamento / 15 Anos</option></select>
<button class="pink" onclick="salvarConvite()">💾 SALVAR CONVITE</button>
</div>

<div class="card" id="previaConvite" style="display:none">
<h3 style="text-align:center">✨ Prévia do Convite - Toque no nome!</h3>
<div id="conviteVisual" style="border-radius:18px;padding:20px;text-align:center;color:#fff">
<div id="emojiModalidade" style="font-size:40px">🎂</div>
<div id="nomePrevia" class="nomeRubricado" onclick="animarNome()">Maria Clara</div>
<div id="tipoPrevia" style="font-weight:800;letter-spacing:2px">ANIVERSÁRIO</div>
<img id="fotoPrevia" class="fotoCapa" style="display:none">
<p id="msgPrevia"></p>
<p><b>📅 <span id="dataPrevia"></span></b><br>📍 <span id="localPrevia"></span></p>
<p style="font-size:12px">Toque no nome para ver a mágica ✨</p>
</div>
<button class="green" onclick="compartilharConvite()">💬 MANDAR CONVITE NO WHATSAPP</button>
</div>
<div class="card"><h3>📍 2 - Local com Mapa Interativo</h3>
<p style="font-size:13px">Use sua localização atual ou digite o endereço. O mapa vai aparecer para seus convidados!</p>
<button class="purple" onclick="pegarLocalizacao()">📍 USAR MINHA LOCALIZAÇÃO ATUAL</button>
<div style="display:flex;gap:8px"><input id="enderecoBusca" placeholder="Digite endereço: Ex: Sobradinho DF"><button style="width:auto;padding:12px 18px" class="gold" onclick="buscarEndereco()">🔍</button></div>
<div id="mapa"></div>
<p style="font-size:12px">📍 Latitude: <span id="latTxt">-</span> | Longitude: <span id="lngTxt">-</span><br>Arraste o pino para ajustar o local exato!</p>
<button class="gray" onclick="abrirNoMaps()">🗺️ ABRIR NO GOOGLE MAPS</button>
</div>

<div class="card"><h3>👨‍👩‍👧 3 - Cadastrar Pessoas / Convidados</h3>
<label>📸 Foto da Pessoa</label><input type="file" id="fotoConvidado" accept="image/*">
<img id="previewConvidado" style="width:80px;height:80px;border-radius:50%;object-fit:cover;display:none">
<label>Nome Completo *</label><input id="nomeConvidado" placeholder="Nome do convidado" maxlength="80">
<label>Grau de Parentesco *</label><select id="parentesco"><option>Mãe</option><option>Pai</option><option>Filho(a)</option><option>Irmão(ã)</option><option>Avó / Avô</option><option>Tio(a)</option><option>Primo(a)</option><option>Sogro(a)</option><option>Cunhado(a)</option><option>Padrinho / Madrinha</option><option>Amigo(a)</option><option>Namorado(a)</option><option>Esposo(a)</option><option>Colega de Trabalho</option><option>Outro</option></select>
<label>Quantidade de Pessoas que virão com ele(a) *</label><input id="qtdPessoas" type="number" value="1" min="1" max="20">
<label>Telefone / WhatsApp</label><input id="zapConvidado" placeholder="Ex: 61995873892" maxlength="15">
<label>Vai comparecer?</label><select id="vaiComparecer"><option value="Sim">✅ Sim, vou!</option><option value="Talvez">🤔 Talvez</option><option value="Não">❌ Não vou</option></select>
<button class="pink" onclick="cadastrarConvidado()">+ CADASTRAR PESSOA</button>
<div style="margin-top:12px;background:#fdf2f8;padding:10px;border-radius:12px;text-align:center">
<b>👥 Total de Convidados: <span id="totalConvidados">0</span> pessoas</b><br>
<span style="font-size:12px">✅ Confirmados: <span id="totalSim">0</span> | 🤔 Talvez: <span id="totalTalvez">0</span> | ❌ Não vão: <span id="totalNao">0</span></span>
</div>
<div id="listaConvidados" style="margin-top:12px"></div>
<button class="green" onclick="mandarConviteTodos()">💬 MANDAR CONVITE PARA TODOS NO WHATSAPP</button>
</div>
<div class="card"><button class="gray" onclick="limparTudo()">🗑️ APAGAR TUDO</button></div>
<script>
var convite={modalidade:'Aniversário',emoji:'🎂',nome:'',data:'',local:'',cor:'#db2777'};
var convidados=[]; try{convidados=JSON.parse(localStorage.getItem('conviteConvidados')||'[]');}catch(e){convidados=[];}
var fotoHomenageadoBase64=localStorage.getItem('conviteFotoHomenageado')||'';
var fotoConvidadoBase64='';
var lat=-15.7801, lng=-47.9292; // Brasília padrão
var map=null, marker=null;

function setModalidade(nome,emoji){
  convite.modalidade=nome; convite.emoji=emoji;
  document.getElementById('modalidadeTxt').innerText=nome+' '+emoji;
  atualizarPrevia();
}
document.getElementById('fotoHomenageado').addEventListener('change',function(e){
  var f=e.target.files[0]; if(!f) return;
  if(f.size>3*1024*1024){alert('Foto muito grande! Máx 3MB'); return;}
  var l=new FileReader(); l.onload=function(ev){ fotoHomenageadoBase64=ev.target.result; var img=document.getElementById('previewHomenageado'); img.src=fotoHomenageadoBase64; img.style.display='block'; atualizarPrevia(); }; l.readAsDataURL(f);
});
document.getElementById('fotoConvidado').addEventListener('change',function(e){
  var f=e.target.files[0]; if(!f) return;
  var l=new FileReader(); l.onload=function(ev){ fotoConvidadoBase64=ev.target.result; var img=document.getElementById('previewConvidado'); img.src=fotoConvidadoBase64; img.style.display='block'; }; l.readAsDataURL(f);
});
function animarNome(){
  var el=document.getElementById('nomePrevia');
  el.style.transform='scale(1.15) rotate(-3deg)';
  el.style.textShadow='0 0 20px #facc15';
  setTimeout(function(){ el.style.transform='scale(1)'; el.style.textShadow='none'; },600);
  // Confete simples
  alert('✨ '+document.getElementById('nomeHomenageado').value+' ✨\nVocê é muito especial!');
}
function atualizarPrevia(){
  var nome=document.getElementById('nomeHomenageado').value||'Maria Clara';
  var local=document.getElementById('localFesta').value||'Local da festa';
  var data=document.getElementById('dataFesta').value;
  var cor=document.getElementById('corTema').value;
  var msg=document.getElementById('mensagem').value;
  document.getElementById('previaConvite').style.display='block';
  document.getElementById('conviteVisual').style.background='linear-gradient(135deg,'+cor+',#111827)';
  document.getElementById('nomePrevia').innerText=nome;
  document.getElementById('tipoPrevia').innerText=convite.modalidade.toUpperCase()+' '+convite.emoji;
  document.getElementById('emojiModalidade').innerText=convite.emoji;
  document.getElementById('msgPrevia').innerText=msg;
  document.getElementById('localPrevia').innerText=local;
  if(data){ var d=new Date(data); document.getElementById('dataPrevia').innerText=d.toLocaleString('pt-BR'); }
  var fp=document.getElementById('fotoPrevia');
  if(fotoHomenageadoBase64){ fp.src=fotoHomenageadoBase64; fp.style.display='block'; }
}
function salvarConvite(){
  var nome=document.getElementById('nomeHomenageado').value.trim();
  if(!nome){ alert('Coloque o nome do aniversariante / noiva / noivo!'); return; }
  convite.nome=nome; convite.data=document.getElementById('dataFesta').value; convite.local=document.getElementById('localFesta').value; convite.cor=document.getElementById('corTema').value;
  localStorage.setItem('conviteDados',JSON.stringify(convite));
  localStorage.setItem('conviteFotoHomenageado',fotoHomenageadoBase64);
  atualizarPrevia();
  alert('Convite salvo! 🎉 Agora cadastre seus convidados abaixo!');
  document.getElementById('previaConvite').scrollIntoView();
}
function compartilharConvite(){
  var nome=document.getElementById('nomeHomenageado').value||'Convidado Especial';
  var msg='💌 CONVITE: '+convite.modalidade+' de '+nome+' '+convite.emoji+'\n\n'+document.getElementById('mensagem').value+'\n\n📅 '+document.getElementById('dataPrevia').innerText+'\n📍 '+document.getElementById('localFesta').value+'\n🗺️ Mapa: https://www.google.com/maps?q='+lat+','+lng+'\n\nConfirme sua presença!';
  window.open('https://wa.me/?text='+encodeURIComponent(msg));
}
// ===== MAPA =====
function iniciarMapa(){
  if(map) return;
  map=L.map('mapa').setView([lat,lng],15);
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{attribution:'© OpenStreetMap'}).addTo(map);
  marker=L.marker([lat,lng],{draggable:true}).addTo(map);
  marker.bindPopup('📍 Local da festa!').openPopup();
  marker.on('dragend',function(){ var p=marker.getLatLng(); lat=p.lat; lng=p.lng; atualizarLatLng(); });
  atualizarLatLng();
}
function atualizarLatLng(){ document.getElementById('latTxt').innerText=lat.toFixed(6); document.getElementById('lngTxt').innerText=lng.toFixed(6); }
function pegarLocalizacao(){
  if(!navigator.geolocation){ alert('Seu celular não tem GPS!'); return; }
  alert('Pegando sua localização... permita o acesso!');
  navigator.geolocation.getCurrentPosition(function(pos){
    lat=pos.coords.latitude; lng=pos.coords.longitude;
    iniciarMapa(); map.setView([lat,lng],16); marker.setLatLng([lat,lng]); atualizarLatLng();
    alert('Localização encontrada! 📍 Arraste o pino se precisar ajustar!');
  },function(){ alert('Não consegui pegar. Digite o endereço abaixo!'); });
}
async function buscarEndereco(){
  var end=document.getElementById('enderecoBusca').value.trim();
  if(!end){ alert('Digite o endereço!'); return; }
  try{
    var r=await fetch('https://nominatim.openstreetmap.org/search?format=json&q='+encodeURIComponent(end));
    var dados=await r.json();
    if(dados.length>0){ lat=parseFloat(dados[0].lat); lng=parseFloat(dados[0].lon); iniciarMapa(); map.setView([lat,lng],16); marker.setLatLng([lat,lng]); document.getElementById('localFesta').value=end; atualizarPrevia(); alert('Endereço encontrado no mapa!'); } else { alert('Não achei. Tente: Sobradinho DF, Brasília'); }
  }catch(e){ alert('Erro ao buscar. Verifique sua internet!'); }
}
function abrirNoMaps(){ window.open('https://www.google.com/maps?q='+lat+','+lng); }
// ===== CONVIDADOS =====
function cadastrarConvidado(){
  var nome=document.getElementById('nomeConvidado').value.trim();
  var parentesco=document.getElementById('parentesco').value;
  var qtd=parseInt(document.getElementById('qtdPessoas').value)||1;
  var zap=document.getElementById('zapConvidado').value.trim();
  var vai=document.getElementById('vaiComparecer').value;
  if(!nome){ alert('Coloque o nome da pessoa!'); return; }
  var novo={nome:nome,parentesco:parentesco,qtd:qtd,zap:zap,vai:vai,foto:fotoConvidadoBase64};
  convidados.push(novo);
  localStorage.setItem('conviteConvidados',JSON.stringify(convidados));
  alert(nome+' cadastrado! 🎉');
  document.getElementById('nomeConvidado').value=''; document.getElementById('zapConvidado').value=''; document.getElementById('qtdPessoas').value=1; fotoConvidadoBase64=''; document.getElementById('previewConvidado').style.display='none'; document.getElementById('fotoConvidado').value='';
  renderConvidados();
}
function renderConvidados(){
  var el=document.getElementById('listaConvidados');
  var total=0, sim=0, talvez=0, nao=0;
  for(var i=0;i<convidados.length;i++){ total+=convidados[i].qtd; if(convidados[i].vai==='Sim') sim+=convidados[i].qtd; if(convidados[i].vai==='Talvez') talvez+=convidados[i].qtd; if(convidados[i].vai==='Não') nao+=convidados[i].qtd; }
  document.getElementById('totalConvidados').innerText=total;
  document.getElementById('totalSim').innerText=sim;
  document.getElementById('totalTalvez').innerText=talvez;
  document.getElementById('totalNao').innerText=nao;
  if(convidados.length===0){ el.innerHTML='Nenhuma pessoa cadastrada ainda.'; return; }
  var h='';
  for(var j=0;j<convidados.length;j++){
    var c=convidados[j];
    var corBadge=c.vai==='Sim'?'background:#dcfce7;color:#166534':c.vai==='Talvez'?'background:#fef9c3;color:#854d0e':'background:#fee2e2;color:#991b1b';
    h+='<div class="convidado">'+(c.foto?'<img src="'+c.foto+'">':'<div style="width:60px;height:60px;border-radius:50%;background:#f3f4f6;display:flex;align-items:center;justify-content:center;font-size:24px">👤</div>')+'<div style="flex:1"><b>'+c.nome+'</b><br><span style="font-size:12px">'+c.parentesco+' • '+c.qtd+' pessoa(s) • '+c.zap+'</span></div><span class="badge" style="'+corBadge+'">'+c.vai+'</span><button style="width:auto;padding:8px 12px;background:#ef4444;color:#fff" onclick="deletarConvidado('+j+')">🗑️</button></div>';
  }
  el.innerHTML=h;
}
function deletarConvidado(idx){ if(confirm('Deletar '+convidados[idx].nome+'?')){ convidados.splice(idx,1); localStorage.setItem('conviteConvidados',JSON.stringify(convidados)); renderConvidados(); } }
function mandarConviteTodos(){
  if(convidados.length===0){ alert('Cadastre pelo menos 1 pessoa!'); return; }
  var msg='💌 Você foi convidado para '+convite.modalidade+' de '+(document.getElementById('nomeHomenageado').value||'nosso aniversariante')+'!\n📅 '+document.getElementById('dataPrevia').innerText+'\n📍 '+document.getElementById('localFesta').value+'\n🗺️ Mapa: https://www.google.com/maps?q='+lat+','+lng+'\n\nConfirme sua presença!';
  window.open('https://wa.me/?text='+encodeURIComponent(msg));
}
function limparTudo(){ if(confirm('Apagar tudo?')){ localStorage.removeItem('conviteConvidados'); localStorage.removeItem('conviteDados'); location.reload(); } }
// Carrega ao abrir
window.addEventListener('load',function(){
  try{ var salvo=JSON.parse(localStorage.getItem('conviteDados')||'null'); if(salvo){ document.getElementById('nomeHomenageado').value=salvo.nome||''; document.getElementById('dataFesta').value=salvo.data||''; document.getElementById('localFesta').value=salvo.local||''; setModalidade(salvo.modalidade||'Aniversário',salvo.emoji||'🎂'); } }catch(e){}
  if(fotoHomenageadoBase64){ var img=document.getElementById('previewHomenageado'); img.src=fotoHomenageadoBase64; img.style.display='block'; }
  renderConvidados(); iniciarMapa(); atualizarPrevia();
});
</script></body></html>
