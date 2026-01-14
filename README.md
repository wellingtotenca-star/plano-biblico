<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Financeiro | Gestão Semanal</title>

  <!-- Firebase -->
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>

  <style>
    body{margin:0;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Arial;background:#f2f2f7;color:#1c1c1e}
    h1{text-align:center}
    .container{padding:16px;display:none}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px}
    .card{background:#fff;border-radius:18px;padding:16px;box-shadow:0 4px 12px rgba(0,0,0,.08)}
    input,button{width:100%;padding:12px;border-radius:12px;border:1px solid #d1d1d6;margin-bottom:10px;font-size:15px}
    button{background:#007aff;color:#fff;border:none;font-weight:600;cursor:pointer}
    .list .item{display:flex;justify-content:space-between;border-bottom:1px solid #eee;padding:6px 0}
    .ok{color:#34c759}.out{color:#ff3b30}.warn{color:#ff9500}
  </style>
</head>
<body>

<div id="login" class="container" style="display:block;max-width:360px;margin:100px auto">
  <div class="card">
    <h1>🔐 Acesso Seguro</h1>
    <button id="googleLogin">Entrar com Google</button>
  </div>
</div>

<div class="container" id="app">
  <h1>📊 Gestão Financeira Semanal</h1>

  <div class="grid">
    <div class="card">
      <h3>➕ Entrada</h3>
      <input id="entrada" type="number" placeholder="Valor recebido" />
      <button onclick="addEntrada()">Registrar</button>
    </div>

    <div class="card">
      <h3>🧾 Gasto Diário</h3>
      <input id="descGasto" placeholder="Descrição" />
      <input id="valorGasto" type="number" placeholder="Valor" />
      <button onclick="addGasto()">Adicionar</button>
    </div>

    <div class="card">
      <h3>💳 Conta a Pagar</h3>
      <input id="descConta" placeholder="Descrição" />
      <input id="valorConta" type="number" placeholder="Valor" />
      <button onclick="addConta()">Adicionar</button>
    </div>

    <div class="card">
      <h3>📌 Resumo da Semana</h3>
      <div id="resumo"></div>
    </div>
  </div>

  <div class="grid" style="margin-top:16px">
    <div class="card"><h3>Contas Pendentes</h3><div id="listaContas" class="list"></div></div>
    <div class="card"><h3>Gastos</h3><div id="listaGastos" class="list"></div></div>
  </div>
</div>

<script>
// 🔥 Firebase config (SUBSTITUA pelos seus dados)
const firebaseConfig = {
  apiKey: "AIzaSyCJLNDyHFAz-N_frHSL0OPjoETxGy2NnTY",
  authDomain: "financeiro-pessoal-8d3f2.firebaseapp.com",
  projectId: "financeiro-pessoal-8d3f2",
  storageBucket: "financeiro-pessoal-8d3f2.firebasestorage.app",
  messagingSenderId: "774317424484",
  appId: "1:774317424484:web:eba84b4f0a13e0f5224471"
};};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();

let userId = null;
let data = { entradas:[], gastos:[], contas:[] };

function getSemana(){
  const d=new Date();const onejan=new Date(d.getFullYear(),0,1);
  return Math.ceil((((d-onejan)/86400000)+onejan.getDay()+1)/7);
}

function salvar(){ db.collection('financeiro').doc(userId).set({ ...data, semana:getSemana() }); }

function carregar(){
  db.collection('financeiro').doc(userId).get().then(doc=>{
    if(doc.exists){ data=doc.data(); }
    data.entradas=data.entradas||[]; data.gastos=data.gastos||[]; data.contas=data.contas||[];
    render();
  });
}

// 🔐 Login Google
document.getElementById('googleLogin').onclick=()=>{
  const provider=new firebase.auth.GoogleAuthProvider();
  auth.signInWithPopup(provider);
}

auth.onAuthStateChanged(user=>{
  if(user){
    userId=user.uid;
    document.getElementById('login').style.display='none';
    document.getElementById('app').style.display='block';
    carregar();
  }
});

function addEntrada(){
  const v=+entrada.value;if(!v)return;
  data.entradas.push(v);entrada.value='';processar();
}

function addGasto(){
  if(!descGasto.value||!valorGasto.value)return;
  data.gastos.push({d:descGasto.value,v:+valorGasto.value});descGasto.value='';valorGasto.value='';processar();
}

function addConta(){
  if(!descConta.value||!valorConta.value)return;
  data.contas.push({d:descConta.value,v:+valorConta.value,p:false});descConta.value='';valorConta.value='';processar();
}

function processar(){
  let saldo = data.entradas.reduce((a,b)=>a+b,0) - data.gastos.reduce((a,b)=>a+b.v,0);
  data.contas.forEach(c=>{ if(!c.p && saldo>=c.v){ saldo-=c.v; c.p=true; }});
  salvar(); render();
}

function render(){
  const totalEntradas=data.entradas.reduce((a,b)=>a+b,0);
  const totalGastos=data.gastos.reduce((a,b)=>a+b.v,0);
  const totalPagas=data.contas.filter(c=>c.p).reduce((a,b)=>a+b.v,0);
  const saldo=totalEntradas-totalGastos-totalPagas;

  resumo.innerHTML=`
    <p>Entradas: <b class='ok'>R$ ${totalEntradas}</b></p>
    <p>Gastos: <b class='warn'>R$ ${totalGastos}</b></p>
    <p>Contas pagas: <b class='out'>R$ ${totalPagas}</b></p>
    <hr>
    <p><b>Saldo final: R$ ${saldo}</b></p>`;

  listaGastos.innerHTML='';data.gastos.forEach(g=>listaGastos.innerHTML+=`<div class='item'><span>${g.d}</span><span class='warn'>R$ ${g.v}</span></div>`);
  listaContas.innerHTML='';data.contas.filter(c=>!c.p).forEach(c=>listaContas.innerHTML+=`<div class='item'><span>${c.d}</span><span class='out'>R$ ${c.v}</span></div>`);
}
</script>
</body>
</html>
