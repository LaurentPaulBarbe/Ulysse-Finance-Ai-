<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no,viewport-fit=cover"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<meta name="apple-mobile-web-app-title" content="LP Intuitive Investors"/>
<meta name="theme-color" content="#07050f"/>
<link rel="manifest" href="manifest.json"/>
<title>Laurent Paul Intuitive Investors AI Agent</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body,#root{height:100%;width:100%;overflow:hidden;background:#07050f;}
.sc{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;}
.sc::-webkit-scrollbar{display:none;}
.ph{padding:10px 14px;border-bottom:1px solid #1e1b42;background:#07050f;position:sticky;top:0;z-index:10;backdrop-filter:blur(10px);}
.pill{border:none;border-radius:20px;padding:4px 12px;cursor:pointer;font-size:10px;font-weight:800;transition:all .2s;}
.spill{border:none;border-radius:6px;padding:3px 9px;cursor:pointer;font-size:9px;font-weight:800;}
input{outline:none;color:#e2e8f0;background:transparent;border:none;}
input::placeholder{color:#4a4570;}
</style>
<script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const {useState,useMemo}=React;

// ── ICONS ──
function ISearch({color,size=16}){return(<svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>);}
function IHome({color,size=20}){return(<svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>);}
function IBar({color,size=20}){return(<svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>);}
function IZap({color,size=20}){return(<svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>);}
function IList({color,size=20}){return(<svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>);}
function ICR({color,size=12}){return(<svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round"><polyline points="9 18 15 12 9 6"/></svg>);}

// ── COULEURS ──
function vCol(v){return v==="GO"?"#00c8ff":v==="WAIT"?"#ff9f0a":"#ff2d55";}
function rsCol(r){return r==="ACHAT"?"#00c8ff":r==="SURVENTE"||r==="SURACHAT"?"#ff2d55":r==="VENTE"?"#ff6b00":"#7c7a99";}
function rsEm(r){return r==="SURVENTE"?"🔥🔥":r==="ACHAT"?"🔥":r==="SURACHAT"?"❄️❄️":r==="VENTE"?"❄️":"—";}
function fP(v,ref){return ref>=100?v.toFixed(0)+"€":ref>=10?v.toFixed(2)+"€":v.toFixed(3)+"€";}
function getRSI(rsi){return rsi<25?"SURVENTE":rsi<35?"ACHAT":rsi>75?"SURACHAT":rsi>65?"VENTE":"NEUTRE";}
function getV(s){return s>=64?"GO":s>=37?"WAIT":"NO GO";}

// ── STOCKS (CAC40 + SBF120) ──
const STOCKS=[
  {t:"TTE",n:"TotalEnergies",s:"Energie",p:60.2,v:1.8,seed:1,idx:"CAC40"},{t:"MC",n:"LVMH",s:"Luxe",p:645,v:1.5,seed:2,idx:"CAC40"},
  {t:"RMS",n:"Hermes",s:"Luxe",p:1980,v:1.3,seed:3,idx:"CAC40"},{t:"OR",n:"L'Oreal",s:"Beaute",p:375,v:1.2,seed:4,idx:"CAC40"},
  {t:"SAN",n:"Sanofi",s:"Pharma",p:92,v:1.4,seed:5,idx:"CAC40"},{t:"BNP",n:"BNP Paribas",s:"Banque",p:70,v:2.1,seed:6,idx:"CAC40"},
  {t:"AIR",n:"Airbus",s:"Aero",p:158,v:1.9,seed:7,idx:"CAC40"},{t:"SU",n:"Schneider",s:"Industrie",p:205,v:1.6,seed:8,idx:"CAC40"},
  {t:"CS",n:"AXA",s:"Assurance",p:30,v:1.5,seed:9,idx:"CAC40"},{t:"GLE",n:"Soc. Generale",s:"Banque",p:28,v:2.4,seed:10,idx:"CAC40"},
  {t:"KER",n:"Kering",s:"Luxe",p:285,v:2.2,seed:11,idx:"CAC40"},{t:"SAF",n:"Safran",s:"Aero",p:215,v:1.5,seed:12,idx:"CAC40"},
  {t:"BN",n:"Danone",s:"Alim.",p:58,v:1.2,seed:13,idx:"CAC40"},{t:"RI",n:"Pernod Ricard",s:"Alcool",p:94,v:1.4,seed:14,idx:"CAC40"},
  {t:"ORA",n:"Orange",s:"Telecom",p:11.5,v:1.3,seed:15,idx:"CAC40"},{t:"LR",n:"Legrand",s:"Industrie",p:88,v:1.4,seed:16,idx:"CAC40"},
  {t:"ML",n:"Michelin",s:"Auto",p:30,v:1.6,seed:17,idx:"CAC40"},{t:"SGO",n:"Saint-Gobain",s:"Materiaux",p:72,v:1.8,seed:18,idx:"CAC40"},
  {t:"DG",n:"Vinci",s:"BTP",p:115,v:1.3,seed:19,idx:"CAC40"},{t:"CAP",n:"Capgemini",s:"Tech",p:178,v:2.0,seed:20,idx:"CAC40"},
  {t:"RNO",n:"Renault",s:"Auto",p:42,v:2.8,seed:21,idx:"CAC40"},{t:"HO",n:"Thales",s:"Defense",p:172,v:1.5,seed:22,idx:"CAC40"},
  {t:"MT",n:"ArcelorMittal",s:"Acier",p:22,v:3.0,seed:23,idx:"CAC40"},{t:"ACA",n:"Credit Agricole",s:"Banque",p:14.5,v:2.0,seed:24,idx:"CAC40"},
  {t:"EN",n:"Bouygues",s:"BTP",p:32,v:1.6,seed:25,idx:"CAC40"},{t:"ENGI",n:"Engie",s:"Energie",p:15,v:1.7,seed:26,idx:"CAC40"},
  {t:"PUB",n:"Publicis",s:"Media",p:100,v:1.5,seed:27,idx:"CAC40"},{t:"DSY",n:"Dassault Syst.",s:"Tech",p:31,v:1.8,seed:28,idx:"CAC40"},
  {t:"VIE",n:"Veolia",s:"Environ.",p:27,v:1.6,seed:29,idx:"CAC40"},{t:"CA",n:"Carrefour",s:"Distribution",p:16.5,v:1.4,seed:30,idx:"CAC40"},
  {t:"ALO",n:"Alstom",s:"Transport",p:12,v:3.2,seed:31,idx:"CAC40"},{t:"EL",n:"EssilorLuxottica",s:"Optique",p:178,v:1.3,seed:32,idx:"CAC40"},
  {t:"WLN",n:"Worldline",s:"Fintech",p:6.5,v:4.0,seed:33,idx:"CAC40"},{t:"AC",n:"Accor",s:"Hotellerie",p:18,v:2.0,seed:34,idx:"CAC40"},
  {t:"ERF",n:"Eurofins",s:"Sante",p:52,v:2.5,seed:35,idx:"CAC40"},{t:"VIV",n:"Vivendi",s:"Medias",p:10,v:1.8,seed:36,idx:"CAC40"},
  {t:"STLA",n:"Stellantis",s:"Auto",p:13.5,v:2.5,seed:37,idx:"CAC40"},{t:"STM",n:"STMicro",s:"Semi-cond.",p:22,v:3.5,seed:38,idx:"CAC40"},
  {t:"AI",n:"Air Liquide",s:"Chimie",p:162,v:1.2,seed:39,idx:"CAC40"},{t:"URW",n:"Unibail-Rodamco",s:"Immo.",p:62,v:2.8,seed:40,idx:"CAC40"},
  {t:"ADP",n:"Groupe ADP",s:"Transport",p:165,v:1.4,seed:41,idx:"SBF120"},{t:"ALT",n:"Alten",s:"Tech",p:155,v:2.0,seed:42,idx:"SBF120"},
  {t:"AMUN",n:"Amundi",s:"Finance",p:62,v:1.5,seed:43,idx:"SBF120"},{t:"AKE",n:"Arkema",s:"Chimie",p:88,v:1.8,seed:44,idx:"SBF120"},
  {t:"BB",n:"BIC",s:"Consomm.",p:62,v:1.5,seed:47,idx:"SBF120"},{t:"BMX",n:"bioMerieux",s:"Medical",p:90,v:2.0,seed:48,idx:"SBF120"},
  {t:"BVI",n:"Bureau Veritas",s:"Services",p:28,v:1.5,seed:49,idx:"SBF120"},{t:"COF",n:"Coface",s:"Assurance",p:13,v:2.2,seed:50,idx:"SBF120"},
  {t:"CNP",n:"CNP Assurances",s:"Assurance",p:22,v:1.6,seed:51,idx:"SBF120"},{t:"DAV",n:"Dassault Aviation",s:"Aero",p:210,v:1.5,seed:53,idx:"SBF120"},
  {t:"EDEN",n:"Edenred",s:"Services RH",p:34,v:2.0,seed:56,idx:"SBF120"},{t:"EIFF",n:"Eiffage",s:"BTP",p:92,v:1.6,seed:57,idx:"SBF120"},
  {t:"ELS",n:"Elis",s:"Services",p:20,v:1.8,seed:59,idx:"SBF120"},{t:"ENX",n:"Euronext",s:"Finance",p:88,v:1.5,seed:60,idx:"SBF120"},
  {t:"FDJ",n:"Franc. des Jeux",s:"Loisirs",p:22,v:1.5,seed:63,idx:"SBF120"},{t:"FNAC",n:"Fnac Darty",s:"Distribution",p:20,v:2.5,seed:64,idx:"SBF120"},
  {t:"GEC",n:"Gecina",s:"Immo.",p:90,v:1.8,seed:67,idx:"SBF120"},{t:"GET",n:"Getlink",s:"Transport",p:17,v:1.8,seed:68,idx:"SBF120"},
  {t:"GTT",n:"GTT",s:"Energie GNL",p:130,v:2.2,seed:70,idx:"SBF120"},{t:"IMR",n:"Imerys",s:"Mineraux",p:32,v:2.0,seed:71,idx:"SBF120"},
  {t:"IPS",n:"Ipsen",s:"Pharma",p:110,v:2.0,seed:72,idx:"SBF120"},{t:"KLI",n:"Klepierre",s:"Immo.",p:26,v:2.2,seed:75,idx:"SBF120"},
  {t:"KOF",n:"Kaufman & Broad",s:"Immo.",p:28,v:2.8,seed:76,idx:"SBF120"},{t:"LAG",n:"Lagardere",s:"Medias",p:22,v:2.0,seed:77,idx:"SBF120"},
  {t:"LEC",n:"Lectra",s:"Tech",p:20,v:2.5,seed:78,idx:"SBF120"},{t:"LNA",n:"LNA Sante",s:"Sante",p:30,v:2.0,seed:79,idx:"SBF120"},
  {t:"M6",n:"Metropole TV",s:"Medias",p:13,v:2.0,seed:81,idx:"SBF120"},{t:"MFT",n:"Mercialys",s:"Immo.",p:8.5,v:2.5,seed:83,idx:"SBF120"},
  {t:"MRN",n:"Mersen",s:"Industrie",p:32,v:2.0,seed:84,idx:"SBF120"},{t:"NIX",n:"Nexity",s:"Immo.",p:12,v:3.5,seed:86,idx:"SBF120"},
  {t:"NRG",n:"Neoen",s:"Energie Verte",p:30,v:3.5,seed:87,idx:"SBF120"},{t:"NXI",n:"Nexans",s:"Cables",p:82,v:2.2,seed:88,idx:"SBF120"},
  {t:"OPM",n:"OPmobility",s:"Auto",p:10,v:3.0,seed:89,idx:"SBF120"},{t:"RCO",n:"Remy Cointreau",s:"Alcool",p:75,v:2.2,seed:92,idx:"SBF120"},
  {t:"ROT",n:"Rothschild",s:"Finance",p:48,v:1.8,seed:93,idx:"SBF120"},{t:"RXL",n:"Rexel",s:"Electricite",p:22,v:2.2,seed:95,idx:"SBF120"},
  {t:"SDT",n:"Sartorius Stedim",s:"Biotech",p:130,v:2.5,seed:96,idx:"SBF120"},{t:"SK",n:"SEB",s:"Electromenager",p:90,v:1.8,seed:98,idx:"SBF120"},
  {t:"SOI",n:"Soitec",s:"Semi-cond.",p:95,v:3.0,seed:100,idx:"SBF120"},{t:"SOP",n:"Sopra Steria",s:"Tech",p:180,v:2.0,seed:101,idx:"SBF120"},
  {t:"SPIE",n:"SPIE",s:"Services",p:28,v:1.8,seed:102,idx:"SBF120"},{t:"TFI",n:"TF1",s:"Medias",p:8.5,v:2.5,seed:103,idx:"SBF120"},
  {t:"TIK",n:"Tikehau",s:"Finance",p:22,v:2.0,seed:104,idx:"SBF120"},{t:"TRI",n:"Trigano",s:"Loisirs",p:145,v:2.2,seed:105,idx:"SBF120"},
  {t:"VIC",n:"Vicat",s:"Materiaux",p:38,v:2.0,seed:106,idx:"SBF120"},{t:"VLL",n:"Vallourec",s:"Acier",p:14,v:3.5,seed:107,idx:"SBF120"},
  {t:"VOLT",n:"Voltalia",s:"Energie Verte",p:11,v:3.8,seed:108,idx:"SBF120"},{t:"VRB",n:"Virbac",s:"Sante Animale",p:290,v:2.0,seed:109,idx:"SBF120"},
  {t:"WAV",n:"Wavestone",s:"Conseil",p:34,v:2.5,seed:110,idx:"SBF120"},{t:"WEN",n:"Wendel",s:"Invest.",p:120,v:1.5,seed:111,idx:"SBF120"},
];

const TU=[{k:"1H",c:100,vm:0.14},{k:"1J",c:90,vm:1.0},{k:"1S",c:52,vm:2.2},{k:"1M",c:24,vm:4.5}];
const NAVS=[{id:"home",label:"Detail"},{id:"screener",label:"Liste"},{id:"piclist",label:"LP·IAI"},{id:"signals",label:"Signaux"}];

// ── DATA ──
function mkR(s){var x=s;return function(){x=(x*9301+49297)%233280;return x/233280;};}
function genP(seed,start,vol,n,vm){var r=mkR(seed),p=[],c=start;for(var i=0;i<n+60;i++){var b=Math.sin(i/22)*0.4+Math.cos(i/55)*0.15;c=Math.max(c*(1+(r()-0.485+b*0.006)*vol*vm/100),c*0.85);p.push(parseFloat(c.toFixed(4)));}return p;}
function genBars(seed,start,vol,n,vm){var r=mkR(seed+999),prices=genP(seed,start,vol,n,vm);return prices.map(function(c,i){var d=new Date(2024,0,2);d.setDate(d.getDate()+i);var sp=Math.abs(c-(i>0?prices[i-1]:c))+r()*c*vol*vm*0.0003;return{close:c,high:c+sp,low:c-sp,open:i>0?prices[i-1]:c,date:d.getDate().toString().padStart(2,"0")+"/"+(d.getMonth()+1).toString().padStart(2,"0")};});}
function hiN(a,n,i){return Math.max.apply(null,a.slice(Math.max(0,i-n+1),i+1));}
function loN(a,n,i){return Math.min.apply(null,a.slice(Math.max(0,i-n+1),i+1));}
function addInd(bars){var c=bars.map(function(b){return b.close;}),h=bars.map(function(b){return b.high;}),l=bars.map(function(b){return b.low;}),ra=Array(c.length).fill(null),aG=0,aL=0;for(var i=1;i<=14&&i<c.length;i++){var d=c[i]-c[i-1];if(d>0)aG+=d;else aL-=d;}aG/=14;aL/=14;for(var i=14;i<c.length;i++){if(i>14){var d=c[i]-c[i-1];aG=(aG*13+Math.max(0,d))/14;aL=(aL*13+Math.max(0,-d))/14;}ra[i]=aL===0?100:parseFloat((100-100/(1+aG/aL)).toFixed(1));}var bb=c.map(function(_,i){if(i<19)return{bbUp:null,bbLo:null};var sl=c.slice(i-19,i+1),mid=sl.reduce(function(a,b){return a+b;})/20,std=Math.sqrt(sl.reduce(function(s,v){return s+(v-mid)*(v-mid);},0)/20);return{bbUp:parseFloat((mid+2*std).toFixed(3)),bbLo:parseFloat((mid-2*std).toFixed(3))};});return bars.map(function(b,i){var tk=i>=8?parseFloat(((hiN(h,9,i)+loN(l,9,i))/2).toFixed(3)):null,kj=i>=25?parseFloat(((hiN(h,26,i)+loN(l,26,i))/2).toFixed(3)):null;return Object.assign({},b,{rsi:ra[i],bbUp:bb[i].bbUp,bbLo:bb[i].bbLo,tk:tk,kj:kj,sA:(tk!==null&&kj!==null)?parseFloat(((tk+kj)/2).toFixed(3)):null,sB:i>=51?parseFloat(((hiN(h,52,i)+loN(l,52,i))/2).toFixed(3)):null});});}

function cScore(disp){var d=disp[disp.length-1];if(!d||d.rsi===null||d.tk===null||d.kj===null||d.sA===null||d.sB===null||d.bbUp===null||d.bbLo===null)return{score:50,verdict:"WAIT",meters:[]};var raw=0,m=[],rs=0,rd="Neutre";if(d.rsi<28){rs=25;rd="SURVENTE";}else if(d.rsi<38){rs=14;rd="Zone Achat";}else if(d.rsi>72){rs=-25;rd="SURACHAT";}else if(d.rsi>62){rs=-14;rd="Zone Vente";}raw+=rs;m.push({label:"RSI (14)",pct:(rs+25)/50*100,ok:rs>0?"g":rs<0?"r":"y",detail:d.rsi.toFixed(1)+" — "+rd});var cU=d.sA>d.sB,tkU=d.tk>d.kj,ic=(cU?18:0)+(tkU?12:0)-(!cU?18:0)-(!tkU?12:0);raw+=ic;m.push({label:"Ichimoku",pct:(ic+30)/60*100,ok:ic>0?"g":ic<0?"r":"y",detail:cU?"Cloud haussier":"Cloud baissier"});var bw=d.bbUp-d.bbLo,pos=bw>0?(d.close-d.bbLo)/bw:0.5,bb=0,bd="Zone centrale";if(pos<0.18){bb=15;bd="Support BB";}else if(pos>0.82){bb=-15;bd="Resistance BB";}raw+=bb;m.push({label:"Bollinger BB",pct:(bb+15)/30*100,ok:bb>0?"g":bb<0?"r":"y",detail:bd});var sl=disp.slice(-Math.min(20,disp.length)),p20=sl.length>=2?(sl[sl.length-1].close-sl[0].close)/sl[0].close*100:0,tr=Math.max(-15,Math.min(15,p20*1.4));raw+=tr;m.push({label:"Tendance 20j",pct:(tr+15)/30*100,ok:tr>1?"g":tr<-1?"r":"y",detail:(p20>=0?"+":"")+p20.toFixed(1)+"%"});var score=Math.round((Math.max(-85,Math.min(85,raw))+85)/170*100);return{score:score,verdict:getV(score),meters:m};}

function buildAll(){return STOCKS.map(function(st){var bars=genBars(st.seed,st.p,st.v,90,1.0),data=addInd(bars),disp=data.slice(54),sc=cScore(disp),last=disp[disp.length-1],prev=disp[disp.length-2],chg=(last&&prev)?(last.close-prev.close)/prev.close*100:0,rsi=(last&&last.rsi!==null)?last.rsi:50;return{t:st.t,n:st.n,s:st.s,p:st.p,idx:st.idx,score:sc.score,verdict:sc.verdict,close:last?last.close:st.p,chg:chg,rsi:rsi,rsiSt:getRSI(rsi),spark:disp.slice(-15).map(function(d){return d.close;})};});}

// ── COMPOSANTS ──
function Spark({prices,up}){if(!prices||prices.length<2)return null;var mn=Math.min.apply(null,prices),mx=Math.max.apply(null,prices),rg=mx-mn||1,W=52,H=20,pts=prices.map(function(p,i){return(i/(prices.length-1)*W)+","+(H-(p-mn)/rg*H);}).join(" ");return(<svg width={W} height={H} viewBox={"0 0 "+W+" "+H} style={{display:"block"}}><polyline points={pts} fill="none" stroke={up?"#00c8ff":"#ff2d55"} strokeWidth={1.5}/></svg>);}

function Ring({score,verdict}){var r=54,ci=2*Math.PI*r,C=vCol(verdict),em=verdict==="GO"?"🚀":verdict==="WAIT"?"⏳":"🚫";return(
<div style={{display:"flex",flexDirection:"column",alignItems:"center",gap:12}}>
  <div style={{position:"relative",width:148,height:148,filter:"drop-shadow(0 0 22px "+C+"88)"}}>
    <svg width={148} height={148} viewBox="0 0 148 148">
      <circle cx={74} cy={74} r={r} fill={C+"0e"} stroke="#1e1840" strokeWidth={10}/>
      <circle cx={74} cy={74} r={r} fill="none" stroke={C} strokeWidth={10} strokeDasharray={(score/100*ci)+" "+ci} strokeLinecap="round" transform="rotate(-90 74 74)"/>
    </svg>
    <div style={{position:"absolute",top:"50%",left:"50%",transform:"translate(-50%,-50%)",textAlign:"center"}}>
      <div style={{fontSize:34,fontWeight:900,color:C,fontFamily:"monospace",lineHeight:1,textShadow:"0 0 28px "+C}}>{score}</div>
      <div style={{fontSize:8,color:"#6b6890",marginTop:2,letterSpacing:".12em"}}>SCORE</div>
    </div>
  </div>
  <div style={{padding:"10px 28px",borderRadius:12,border:"2px solid "+C,background:C+"12",boxShadow:"0 0 24px "+C+"55"}}>
    <span style={{fontSize:22,fontWeight:900,color:C,letterSpacing:".1em",textShadow:"0 0 14px "+C}}>{em} {verdict}</span>
  </div>
</div>);}

function MBar({label,pct,ok,detail}){var C=ok==="g"?"#00c8ff":ok==="y"?"#ff9f0a":"#ff2d55",p=Math.max(0,Math.min(100,pct));return(<div style={{display:"flex",flexDirection:"column",gap:4}}><div style={{display:"flex",justifyContent:"space-between"}}><span style={{fontSize:10,fontWeight:700,color:"#94a3b8",textTransform:"uppercase"}}>{label}</span><span style={{fontSize:9,color:"#6b6890",maxWidth:"55%",textAlign:"right"}}>{detail}</span></div><div style={{background:"#1a1840",borderRadius:5,height:9,overflow:"hidden"}}><div style={{width:p+"%",height:"100%",borderRadius:5,background:"linear-gradient(90deg,"+C+"55,"+C+")",boxShadow:"0 0 8px "+C+"66"}}/></div></div>);}

function PicCard({d,onTap}){var C=vCol(d.verdict),rc=rsCol(d.rsiSt),re=rsEm(d.rsiSt),up=d.chg>=0;return(
<div onClick={onTap} style={{background:"linear-gradient(135deg,#0e0b22,#160e2a)",borderRadius:14,padding:"11px 11px 9px",borderLeft:"3px solid "+C,cursor:"pointer",display:"flex",flexDirection:"column",gap:6,boxShadow:"0 4px 20px rgba(0,0,0,.4)"}}>
  <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start"}}>
    <div><div style={{fontSize:14,fontWeight:900,color:"#f0eeff",fontFamily:"monospace",letterSpacing:".04em"}}>{d.t}</div><div style={{fontSize:8,color:"#4a4570",overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap",maxWidth:72}}>{d.n}</div></div>
    <div style={{textAlign:"right"}}><div style={{fontSize:18,fontWeight:900,color:C,lineHeight:1,textShadow:"0 0 12px "+C+"88"}}>{d.score}</div><div style={{fontSize:8,fontWeight:900,color:"#000",background:C,padding:"2px 6px",borderRadius:4,marginTop:2,display:"inline-block"}}>{d.verdict}</div></div>
  </div>
  <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
    <div><div style={{fontSize:11,fontWeight:700,fontFamily:"monospace",color:"#e2e8f0"}}>{fP(d.close,d.p)}</div><div style={{fontSize:9,fontWeight:700,color:up?"#00c8ff":"#ff2d55"}}>{up?"▲":"▼"}{Math.abs(d.chg).toFixed(1)}%</div></div>
    <Spark prices={d.spark} up={up}/>
  </div>
  <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
    <span style={{fontSize:8,fontWeight:800,color:rc,background:rc+"22",padding:"2px 6px",borderRadius:4}}>{re} {d.rsiSt}</span>
    <span style={{fontSize:8,color:d.idx==="CAC40"?"#38bdf8":"#a78bfa",fontWeight:700}}>{d.idx}</span>
  </div>
</div>);}

function SRow({d,onTap}){var C=vCol(d.verdict),rc=rsCol(d.rsiSt),re=rsEm(d.rsiSt),up=d.chg>=0;return(
<div onClick={onTap} style={{display:"flex",alignItems:"center",gap:8,padding:"11px 14px",borderBottom:"1px solid #1a1840",cursor:"pointer"}}>
  <div style={{width:38,height:38,borderRadius:10,background:"linear-gradient(135deg,#0e0b22,#160e2a)",border:"1px solid "+C+"44",display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>
    <span style={{fontSize:9,fontWeight:900,color:C}}>{d.t.slice(0,4)}</span>
  </div>
  <div style={{flex:1,minWidth:0}}>
    <div style={{fontSize:12,fontWeight:700,color:"#e2e8f0",overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{d.n}</div>
    <div style={{fontSize:9,color:"#4a4570",marginTop:1}}>{d.s} · <span style={{color:rc,fontWeight:700}}>{re} {d.rsiSt}</span></div>
  </div>
  <div style={{textAlign:"right",flexShrink:0}}>
    <div style={{fontSize:11,fontWeight:700,fontFamily:"monospace",color:"#e2e8f0"}}>{fP(d.close,d.p)}</div>
    <div style={{fontSize:9,fontWeight:700,color:up?"#00c8ff":"#ff2d55"}}>{up?"▲":"▼"}{Math.abs(d.chg).toFixed(1)}%</div>
  </div>
  <div style={{width:38,textAlign:"center",flexShrink:0}}>
    <div style={{fontSize:14,fontWeight:900,color:C,textShadow:"0 0 8px "+C+"66"}}>{d.score}</div>
    <div style={{fontSize:7,color:C,fontWeight:800}}>{d.verdict}</div>
  </div>
  <ICR color="#2a2060" size={11}/>
</div>);}

function NavIcon({id,color}){if(id==="home")return <IHome color={color} size={22}/>;if(id==="screener")return <IBar color={color} size={22}/>;if(id==="piclist")return <IList color={color} size={22}/>;return <IZap color={color} size={22}/>;}

function App(){
  var tS=useState("piclist"),tab=tS[0],setTab=tS[1];
  var tkS=useState("MC"),ticker=tkS[0],setTicker=tkS[1];
  var tuS=useState("1J"),tuKey=tuS[0],setTuKey=tuS[1];
  var qS=useState(""),q=qS[0],setQ=qS[1];
  var ifS=useState("ALL"),idxF=ifS[0],setIdxF=ifS[1];
  var pfS=useState("ALL"),picF=pfS[0],setPicF=pfS[1];
  var psS=useState("score"),picSort=psS[0],setPicSort=psS[1];
  var ptS=useState("piclist"),prevTab=ptS[0],setPrevTab=ptS[1];

  var allData=useMemo(function(){return buildAll();},[]);
  var tuCfg=useMemo(function(){for(var i=0;i<TU.length;i++){if(TU[i].k===tuKey)return TU[i];}return TU[1];},[tuKey]);

  var detail=useMemo(function(){
    var st=null;for(var i=0;i<STOCKS.length;i++){if(STOCKS[i].t===ticker){st=STOCKS[i];break;}}
    if(!st)return null;
    var bars=genBars(st.seed,st.p,st.v,tuCfg.c,tuCfg.vm),data=addInd(bars),disp=data.slice(54),sc=cScore(disp);
    var last=disp[disp.length-1],prev=disp[disp.length-2],chg=(last&&prev)?(last.close-prev.close)/prev.close*100:0;
    var rsi=(last&&last.rsi!==null)?last.rsi:50,rsiSt=getRSI(rsi);
    var trends=[{l:"Court",d:15},{l:"Moyen",d:45},{l:"Long",d:Math.min(100,disp.length-1)}].map(function(item){var sl=disp.slice(-Math.min(item.d,disp.length)),p=sl.length>=2?(sl[sl.length-1].close-sl[0].close)/sl[0].close*100:0;return{l:item.l,p:p};});
    return{st:st,score:sc.score,verdict:sc.verdict,meters:sc.meters,close:last?last.close:st.p,chg:chg,rsi:rsi,rsiSt:rsiSt,trends:trends};
  },[ticker,tuCfg]);

  var filtered=useMemo(function(){var qq=q.toLowerCase();return allData.filter(function(s){return(idxF==="ALL"||s.idx===idxF)&&(s.n.toLowerCase().indexOf(qq)>=0||s.t.toLowerCase().indexOf(qq)>=0);}).sort(function(a,b){return b.score-a.score;});},[allData,q,idxF]);
  var picList=useMemo(function(){var d=allData;if(picF==="CAC40")d=d.filter(function(s){return s.idx==="CAC40";});else if(picF==="SBF120")d=d.filter(function(s){return s.idx==="SBF120";});else if(picF==="GO")d=d.filter(function(s){return s.verdict==="GO";});else if(picF==="SURVENTE")d=d.filter(function(s){return s.rsiSt==="SURVENTE"||s.rsiSt==="ACHAT";});if(picSort==="rsi")return d.slice().sort(function(a,b){return a.rsi-b.rsi;});if(picSort==="az")return d.slice().sort(function(a,b){return a.t.localeCompare(b.t);});return d.slice().sort(function(a,b){return b.score-a.score;});},[allData,picF,picSort]);
  var sigs=useMemo(function(){return{top:allData.filter(function(s){return s.verdict==="GO"||s.rsiSt==="SURVENTE"||s.rsiSt==="ACHAT";}).sort(function(a,b){return b.score-a.score;}).slice(0,12),bot:allData.filter(function(s){return s.verdict==="NO GO"||s.rsiSt==="SURACHAT"||s.rsiSt==="VENTE";}).sort(function(a,b){return a.score-b.score;}).slice(0,8)};},[allData]);
  var topGO=allData.filter(function(s){return s.verdict==="GO";}).sort(function(a,b){return b.score-a.score;}).slice(0,3);
  function goTo(t){setPrevTab(tab);setTicker(t);setTab("home");}

  return(
<div style={{display:"flex",flexDirection:"column",height:"100%",background:"linear-gradient(160deg,#07050f 0%,#0c0820 100%)",color:"#e2e8f0",fontFamily:"-apple-system,BlinkMacSystemFont,sans-serif",overflow:"hidden"}}>
  <style>{".sc{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;}.sc::-webkit-scrollbar{display:none;}.ph{padding:10px 14px;border-bottom:1px solid #1e1b42;background:rgba(7,5,15,0.95);position:sticky;top:0;z-index:10;backdrop-filter:blur(12px);}.pill{border:none;border-radius:20px;padding:4px 12px;cursor:pointer;font-size:10px;font-weight:800;transition:all .2s;}.spill{border:none;border-radius:6px;padding:3px 9px;cursor:pointer;font-size:9px;font-weight:800;}input{outline:none;color:#e2e8f0;background:transparent;border:none;}input::placeholder{color:#4a4570;}"}</style>
  <div className="sc">

    {tab==="home"&&detail&&(<div style={{paddingBottom:16}}>
      <div className="ph">
        <div style={{marginBottom:10}}><button onClick={function(){setTab(prevTab);}} style={{display:"flex",alignItems:"center",gap:4,background:"#1a0800",border:"1px solid #ff8c0055",borderRadius:8,padding:"5px 11px",cursor:"pointer",color:"#ff8c00",fontSize:11,fontWeight:700}}>← Retour</button></div>
        <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
          <div>
            <div style={{fontSize:10,color:"#6b6890"}}>{detail.st.s} · <span style={{color:detail.st.idx==="CAC40"?"#38bdf8":"#a78bfa",fontWeight:700}}>{detail.st.idx}</span></div>
            <div style={{display:"flex",alignItems:"baseline",gap:7,marginTop:1}}><span style={{fontSize:16,fontWeight:900}}>{detail.st.t}</span><span style={{fontSize:11,color:"#6b6890"}}>{detail.st.n}</span></div>
          </div>
          <div style={{textAlign:"right"}}>
            <div style={{fontSize:17,fontWeight:700,fontFamily:"monospace"}}>{fP(detail.close,detail.st.p)}</div>
            <div style={{fontSize:11,fontWeight:700,color:detail.chg>=0?"#00c8ff":"#ff2d55"}}>{detail.chg>=0?"▲":"▼"}{Math.abs(detail.chg).toFixed(2)}%</div>
          </div>
        </div>
        <div style={{display:"flex",gap:5,marginTop:8,alignItems:"center"}}><span style={{fontSize:9,color:"#4a4570"}}>PERIODE:</span>
          {TU.map(function(tu){return(<button key={tu.k} className="pill" onClick={function(){setTuKey(tu.k);}} style={{background:tuKey===tu.k?"#ff8c00":"#1a1008",color:tuKey===tu.k?"#000":"#7a6040",boxShadow:tuKey===tu.k?"0 0 12px #ff8c0066":""}}>{tu.k}</button>);})}
        </div>
      </div>
      <div style={{padding:"20px 14px 12px",display:"flex",flexDirection:"column",alignItems:"center"}}>
        <Ring score={detail.score} verdict={detail.verdict}/>
        <div style={{marginTop:12,padding:"6px 16px",borderRadius:20,border:"1px solid "+rsCol(detail.rsiSt)+"55",background:rsCol(detail.rsiSt)+"10"}}>
          <span style={{fontSize:12,fontWeight:800,color:rsCol(detail.rsiSt)}}>{rsEm(detail.rsiSt)} {detail.rsiSt} — RSI {detail.rsi.toFixed(1)}</span>
        </div>
      </div>
      <div style={{margin:"0 14px",background:"linear-gradient(135deg,#0e0b22,#160e2a)",borderRadius:14,padding:"13px 14px",border:"1px solid #1e1840"}}>
        <div style={{fontSize:9,color:"#4a4570",letterSpacing:".1em",textTransform:"uppercase",marginBottom:12}}>Indicateurs Techniques</div>
        <div style={{display:"flex",flexDirection:"column",gap:12}}>{detail.meters.map(function(m,i){return <MBar key={i} label={m.label} pct={m.pct} ok={m.ok} detail={m.detail}/>;})}</div>
      </div>
      <div style={{display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:8,margin:"10px 14px 0"}}>
        {detail.trends.map(function(item){var up=item.p>=0,C=up?"#00c8ff":"#ff2d55";return(
          <div key={item.l} style={{background:"linear-gradient(135deg,#0e0b22,#160e2a)",borderRadius:12,padding:"10px 8px",textAlign:"center",border:"1px solid #1e1840"}}>
            <div style={{fontSize:9,color:"#4a4570",textTransform:"uppercase"}}>{item.l}</div>
            <div style={{fontSize:17,fontWeight:900,color:C,fontFamily:"monospace",marginTop:3,textShadow:"0 0 10px "+C+"66"}}>{up?"+":""}{item.p.toFixed(1)}%</div>
            <div style={{fontSize:13,color:C}}>{up?"↑":"↓"}</div>
          </div>);})}
      </div>
      {topGO.length>0&&(<div style={{margin:"10px 14px 0",background:"linear-gradient(135deg,#0a1a0a,#0e2010)",borderRadius:14,padding:"12px 13px",border:"1px solid #00c8ff22"}}>
        <div style={{fontSize:9,color:"#00c8ff",letterSpacing:".1em",textTransform:"uppercase",marginBottom:9}}>Top GO</div>
        {topGO.map(function(s,i){return(<div key={i} onClick={function(){goTo(s.t);}} style={{display:"flex",justifyContent:"space-between",alignItems:"center",padding:"6px 0",borderBottom:i<topGO.length-1?"1px solid #1a1840":"none",cursor:"pointer"}}><div><span style={{fontSize:12,fontWeight:700}}>{s.t}</span><span style={{fontSize:9,color:"#4a4570",marginLeft:6}}>{s.n}</span></div><div style={{display:"flex",alignItems:"center",gap:5}}><span style={{fontSize:13,fontWeight:900,color:"#00c8ff",textShadow:"0 0 8px #00c8ff66"}}>{s.score}</span><span style={{fontSize:8,fontWeight:900,color:"#000",background:"#00c8ff",padding:"2px 6px",borderRadius:4}}>GO</span></div></div>);})}
      </div>)}
    </div>)}

    {tab==="screener"&&(<div>
      <div className="ph">
        <div style={{display:"flex",alignItems:"center",gap:8,background:"#14103a",borderRadius:11,padding:"8px 12px",border:"1px solid #2d2460"}}>
          <ISearch color="#4a4570" size={13}/><input value={q} onChange={function(e){setQ(e.target.value);}} placeholder="Nom, ticker..." style={{fontSize:12,flex:1}}/>{q&&<span onClick={function(){setQ("");}} style={{color:"#4a4570",cursor:"pointer"}}>✕</span>}
        </div>
        <div style={{display:"flex",gap:5,marginTop:8,alignItems:"center"}}>
          {["ALL","CAC40","SBF120"].map(function(f){return(<button key={f} className="pill" onClick={function(){setIdxF(f);}} style={{background:idxF===f?(f==="CAC40"?"#f97316":f==="SBF120"?"#ea580c":"#ff8c00"):"#1a1008",color:idxF===f?"#000":"#7a6040",boxShadow:idxF===f?"0 0 12px #ff8c0055":""}}>{f}</button>);})}
          <span style={{marginLeft:"auto",fontSize:9,color:"#4a4570"}}>{filtered.length} val.</span>
        </div>
      </div>
      {filtered.map(function(s){return <SRow key={s.t} d={s} onTap={function(){goTo(s.t);}}/>;} )}
    </div>)}

    {tab==="piclist"&&(<div>
      <div className="ph">
        <div style={{display:"flex",flexDirection:"column",gap:2,marginBottom:10}}>
          <div style={{fontSize:13,fontWeight:900,letterSpacing:".04em",background:"linear-gradient(90deg,#ffe000,#fff176,#ffd600)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>✦ Laurent Paul Intuitive Investors AI Agent</div>
          <div style={{fontSize:9,letterSpacing:".1em",textTransform:"uppercase",color:"#ffd600"}}>Aide a la Decision d'Investissement</div>
        </div>
        <div style={{display:"flex",gap:4,overflowX:"auto",paddingBottom:3}}>
          {["ALL","CAC40","SBF120","GO","SURVENTE"].map(function(f){return(<button key={f} className="pill" onClick={function(){setPicF(f);}} style={{background:picF===f?(f==="GO"?"#00c8ff":f==="SURVENTE"?"#ff2d55":f==="CAC40"?"#f97316":f==="SBF120"?"#ea580c":"#ff8c00"):"#1a1008",color:picF===f?"#000":"#7a6040",whiteSpace:"nowrap",boxShadow:picF===f?"0 0 12px "+(f==="GO"?"#00c8ff":f==="SURVENTE"?"#ff2d55":"#ff8c00")+"66":""}}>{f}</button>);})}
        </div>
        <div style={{display:"flex",gap:4,marginTop:6,alignItems:"center"}}>
          <span style={{fontSize:9,color:"#4a4570"}}>TRI:</span>
          {[{v:"score",l:"Score"},{v:"rsi",l:"RSI"},{v:"az",l:"A-Z"}].map(function(o){return(<button key={o.v} className="spill" onClick={function(){setPicSort(o.v);}} style={{background:picSort===o.v?"#2a1000":"#1a1008",color:picSort===o.v?"#ff8c00":"#7a6040",boxShadow:picSort===o.v?"0 0 8px #ff8c0055":""}}>{o.l}</button>);})}
          <span style={{marginLeft:"auto",fontSize:9,color:"#4a4570"}}>{picList.length} val.</span>
        </div>
      </div>
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:8,padding:"8px 10px 16px"}}>{picList.map(function(s){return <PicCard key={s.t} d={s} onTap={function(){goTo(s.t);}}/>;})}</div>
    </div>)}

    {tab==="signals"&&(<div style={{paddingBottom:16}}>
      <div className="ph"><div style={{fontSize:14,fontWeight:800}}>Signaux Actifs</div><div style={{fontSize:10,color:"#6b6890",marginTop:2}}>RSI + Ichimoku + Bollinger</div></div>
      <div style={{padding:"8px 12px 4px"}}><div style={{fontSize:9,color:"#00c8ff",letterSpacing:".1em",textTransform:"uppercase",marginBottom:6}}>ACHAT / SURVENTE</div>
        <div style={{display:"flex",flexDirection:"column",gap:6}}>{sigs.top.map(function(s,i){return(<div key={i} onClick={function(){goTo(s.t);}} style={{background:"linear-gradient(135deg,#0a1a0a,#0e2010)",borderRadius:10,padding:"10px 13px",display:"flex",alignItems:"center",gap:10,borderLeft:"3px solid #00c8ff",cursor:"pointer"}}><div style={{fontSize:16}}>🚀</div><div style={{flex:1}}><div style={{display:"flex",justifyContent:"space-between"}}><span style={{fontSize:12,fontWeight:800}}>{s.t} <span style={{fontSize:9,color:"#4a4570",fontWeight:400}}>{s.n}</span></span><span style={{fontSize:13,fontWeight:900,color:"#00c8ff",textShadow:"0 0 8px #00c8ff66"}}>{s.score}</span></div><div style={{display:"flex",gap:5,alignItems:"center",marginTop:3}}><span style={{fontSize:8,fontWeight:900,color:"#000",background:"#00c8ff",padding:"1px 6px",borderRadius:4}}>GO</span><span style={{fontSize:8,fontWeight:700,color:rsCol(s.rsiSt)}}>{rsEm(s.rsiSt)} {s.rsiSt}</span><span style={{fontSize:8,color:"#4a4570",marginLeft:"auto"}}>{fP(s.close,s.p)}</span></div></div></div>);})}</div>
      </div>
      <div style={{padding:"8px 12px 4px",marginTop:4}}><div style={{fontSize:9,color:"#ff2d55",letterSpacing:".1em",textTransform:"uppercase",marginBottom:6}}>VENTE / SURACHAT</div>
        <div style={{display:"flex",flexDirection:"column",gap:6}}>{sigs.bot.map(function(s,i){return(<div key={i} onClick={function(){goTo(s.t);}} style={{background:"linear-gradient(135deg,#1a0a0a,#200e0e)",borderRadius:10,padding:"10px 13px",display:"flex",alignItems:"center",gap:10,borderLeft:"3px solid #ff2d55",cursor:"pointer"}}><div style={{fontSize:16}}>🚫</div><div style={{flex:1}}><div style={{display:"flex",justifyContent:"space-between"}}><span style={{fontSize:12,fontWeight:800}}>{s.t}</span><span style={{fontSize:13,fontWeight:900,color:"#ff2d55",textShadow:"0 0 8px #ff2d5566"}}>{s.score}</span></div><div style={{display:"flex",gap:5,alignItems:"center",marginTop:3}}><span style={{fontSize:8,fontWeight:900,color:"#fff",background:"#ff2d55",padding:"1px 6px",borderRadius:4}}>NO GO</span><span style={{fontSize:8,fontWeight:700,color:rsCol(s.rsiSt)}}>{rsEm(s.rsiSt)} {s.rsiSt}</span></div></div></div>);})}</div>
      </div>
    </div>)}
  </div>

  <div style={{flexShrink:0,height:76,background:"rgba(8,5,18,0.98)",borderTop:"1px solid #2a2050",display:"flex",alignItems:"flex-start",paddingTop:6,zIndex:20}}>
    {NAVS.map(function(item){var active=tab===item.id,C=active?"#ff8c00":"#4a4570";return(
      <button key={item.id} onClick={function(){setTab(item.id);}} style={{flex:1,display:"flex",flexDirection:"column",alignItems:"center",gap:2,background:"none",border:"none",cursor:"pointer",padding:"3px 0"}}>
        <NavIcon id={item.id} color={C}/>
        <span style={{fontSize:8,fontWeight:active?900:600,color:C,letterSpacing:".04em"}}>{item.label}</span>
        {active&&<div style={{width:20,height:2.5,background:C,borderRadius:2,boxShadow:"0 0 8px "+C+"88"}}/>}
      </button>);})}
  </div>
</div>);}

ReactDOM.createRoot(document.getElementById('root')).render(<App/>);
</script>
</body>
</html>
