<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Trading Signals Web</title>
<script src="https://unpkg.com/lightweight-charts@4.1.3/dist/lightweight-charts.standalone.production.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b0e14;color:#e6edf3;font-family:Arial,sans-serif}
header{height:60px;background:#111722;border-bottom:1px solid #252e3d;display:flex;align-items:center;justify-content:space-between;padding:0 18px}
.logo{font-size:20px;font-weight:bold;color:#fff}
.logo span{color:#00d68f}
.status{color:#00d68f;font-size:12px}
main{padding:14px;max-width:1600px;margin:auto}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:12px}
.card{background:#121925;border:1px solid #253043;border-radius:9px;padding:14px}
.card small{color:#8794a8}
.card strong{display:block;font-size:22px;margin-top:8px}
.green{color:#00d68f!important}
.red{color:#ff5263!important}
.yellow{color:#e9bd57!important}
.layout{display:grid;grid-template-columns:minmax(0,2fr) minmax(290px,1fr);gap:12px}
.panel{background:#121925;border:1px solid #253043;border-radius:9px;overflow:hidden}
.panel-head{padding:13px;border-bottom:1px solid #253043;display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap}
.panel-head h3{margin:0;font-size:15px}
select,input,button{background:#192333;color:#e6edf3;border:1px solid #344158;border-radius:6px;padding:8px}
button{cursor:pointer}
button:hover{background:#26364b}
.tf button{padding:6px 9px}
.tf button.active{background:#1677d2;border-color:#1677d2}
#chart{height:420px;width:100%}
.chart-footer{padding:10px 14px;color:#8d9bb0;font-size:12px}
.signal-box{padding:16px}
.signal-title{display:flex;align-items:center;justify-content:space-between}
.signal{font-size:24px;font-weight:bold}
.signal-details{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:15px}
.level{background:#192333;padding:10px;border-radius:6px}
.level small{color:#8898ad;display:block;margin-bottom:6px}
.level strong{font-size:14px}
table{width:100%;border-collapse:collapse;font-size:12px}
th{color:#8794a8;text-align:left;padding:10px 7px;position:sticky;top:0;background:#121925}
td{padding:10px 7px;border-top:1px solid #202a39}
tr:hover{background:#1b2635;cursor:pointer}
.coin{font-weight:bold}
.symbol{color:#8794a8;font-size:10px}
.table-scroll{max-height:520px;overflow:auto}
.badge{padding:4px 7px;border-radius:5px;font-weight:bold;font-size:10px}
.badge.long{background:#073d30;color:#00d68f}
.badge.short{background:#481d29;color:#ff5263}
.badge.wait{background:#293343;color:#aab6c6}
#search{width:100%;margin:10px 0}
.footer{padding:18px;text-align:center;color:#6d7b90;font-size:12px}
@media(max-width:850px){.layout{grid-template-columns:1fr}.stats{grid-template-columns:repeat(2,1fr)}#chart{height:340px}.table-scroll{max-height:400px}}
</style>
</head>
<body>
<header>
<div class="logo">TRADING <span>SIGNALS</span></div>
<div class="status" id="status">● Подключение Binance</div>
</header>
<main>
<div class="stats">
<div class="card"><small>BTC / USDT</small><strong id="btc">$---</strong></div>
<div class="card"><small>Рынок 24ч</small><strong id="market">---</strong></div>
<div class="card"><small>Монет сканера</small><strong id="count">40+</strong></div>
<div class="card"><small>Сильные сигналы</small><strong id="strong">---</strong></div>
</div>

<div class="layout">
<div>
<div class="panel">
<div class="panel-head">
<h3 id="chart-title">BTC/USDT</h3>
<div class="tf">
<button onclick="setTF('15m',this)">15m</button>
<button class="active" onclick="setTF('1h',this)">1H</button>
<button onclick="setTF('4h',this)">4H</button>
<button onclick="setTF('1d',this)">1D</button>
</div>
</div>
<div id="chart"></div>
<div class="chart-footer">Свечной график • EMA20 • EMA50 • Данные Binance</div>
</div>

<div class="panel" style="margin-top:12px">
<div class="panel-head"><h3>Сигнал выбранной монеты</h3><span id="signal-badge" class="badge wait">WAIT</span></div>
<div class="signal-box">
<div class="signal-title">
<div class="signal" id="signal-text">ОЖИДАНИЕ</div>
<div id="confidence">--%</div>
</div>
<div class="signal-details">
<div class="level"><small>Вход (Entry)</small><strong id="entry">---</strong></div>
<div class="level"><small>Stop Loss</small><strong id="sl" class="red">---</strong></div>
<div class="level"><small>Take Profit 1</small><strong id="tp1" class="green">---</strong></div>
<div class="level"><small>Take Profit 2</small><strong id="tp2" class="green">---</strong></div>
<div class="level"><small>Take Profit 3</small><strong id="tp3" class="green">---</strong></div>
<div class="level"><small>RSI (14)</small><strong id="rsi">---</strong></div>
<div class="level"><small>EMA 20</small><strong id="ema20">---</strong></div>
<div class="level"><small>EMA 50</small><strong id="ema50">---</strong></div>
</div>
</div>
</div>

<div class="panel">
<div class="panel-head">
<h3>Сканер рынка</h3>
<button onclick="refreshAll()">↻</button>
</div>
<div style="padding:0 10px">
<input id="search" placeholder="Поиск монеты..." oninput="filterTable()">
</div>
<div class="table-scroll">
<table>
<thead><tr><th>Монета</th><th>Цена</th><th>24ч</th><th>RSI</th><th>Сигнал</th></tr></thead>
<tbody id="tbody"></tbody>
</table>
</div>
</div>
</div>
<div class="footer">Trading Signals Web • Аналитический инструмент. Сигналы не гарантируют прибыль.</div>
</main>

<script>
const symbols=[
"BTCUSDT","ETHUSDT","BNBUSDT","SOLUSDT","XRPUSDT","ADAUSDT","DOGEUSDT","AVAXUSDT",
"LINKUSDT","DOTUSDT","TRXUSDT","LTCUSDT","BCHUSDT","ETCUSDT","ATOMUSDT","NEARUSDT",
"APTUSDT","ARBUSDT","OPUSDT","SUIUSDT","TONUSDT","FILUSDT","ICPUSDT","INJUSDT",
"SEIUSDT","TIAUSDT","RUNEUSDT","AAVEUSDT","UNIUSDT","PEPEUSDT","SHIBUSDT","WIFUSDT",
"FETUSDT","RENDERUSDT","GALAUSDT","MANAUSDT","SANDUSDT","MKRUSDT","EGLDUSDT","XLMUSDT",
"HBARUSDT","VETUSDT","ALGOUSDT","ZECUSDT","JUPUSDT","ONDOUSDT","ENAUSDT","PENDLEUSDT",
"TAOUSDT","KASUSDT"
];
let selected="BTCUSDT", timeframe="1h", allData=[], candles=[], chart, candleSeries, ema20Series, ema50Series;
const fmt=(n)=>Number(n).toLocaleString("en-US",{maximumFractionDigits:n<1?8:2});
const api="https://api.binance.com";

async function getJSON(url){
 const r=await fetch(url);
 if(!r.ok)throw Error("HTTP "+r.status);
 return r.json();
}
function ema(arr,period){
 let out=[],k=2/(period+1),prev=arr[0];
 for(let i=0;i<arr.length;i++){prev=i===0?arr[i]:arr[i]*k+prev*(1-k);out.push(prev)}
 return out;
}
function calcRSI(arr,period=14){
 if(arr.length<period+1)return 50;
 let gains=0,losses=0;
 for(let i=arr.length-period;i<arr.length;i++){
  let d=arr[i]-arr[i-1];if(d>0)gains+=d;else losses-=d;
 }
 if(losses===0)return 100;
 let rs=(gains/period)/(losses/period);
 return 100-100/(1+rs);
}
function getSignal(data,closes){
 const e20=ema(closes,20),e50=ema(closes,50),rsi=calcRSI(closes);
 const bullish=e20.at(-1)>e50.at(-1);
 const change=Number(data.priceChangePercent);
 let score=0;
 if(bullish)score+=25;else score-=25;
 if(rsi>50&&rsi<70)score+=20;
 else if(rsi<50&&rsi>30)score-=20;
 if(change>0)score+=15;else score-=15;
 if(closes.at(-1)>e20.at(-1))score+=15;else score-=15;
 if(rsi>=70||rsi<=30)score=score*0.65;
 if(score>=40)return {type:"LONG",confidence:Math.min(95,65+Math.abs(score)/2),rsi,e20:e20.at(-1),e50:e50.at(-1)};
 if(score<=-40)return {type:"SHORT",confidence:Math.min(95,65+Math.abs(score)/2),rsi,e20:e20.at(-1),e50:e50.at(-1)};
 return {type:"WAIT",confidence:Math.max(40,55+Math.abs(score)/2),rsi,e20:e20.at(-1),e50:e50.at(-1)};
}
async function loadScanner(){
 try{
  const tickers=await getJSON(api+"/api/v3/ticker/24hr");
  const map=new Map(tickers.map(x=>[x.symbol,x]));
  allData=symbols.filter(s=>map.has(s)).map(s=>map.get(s));
  document.getElementById("btc").textContent="$"+fmt(Number(map.get("BTCUSDT").lastPrice));
  const avg=allData.reduce((a,x)=>a+Number(x.priceChangePercent),0)/allData.length;
  document.getElementById("market").textContent=(avg>=0?"+":"")+avg.toFixed(2)+"%";
  document.getElementById("market").className=avg>=0?"green":"red";
  document.getElementById("count").textContent=allData.length;
  renderTable();
  document.getElementById("status").textContent="● Binance подключен";
 }catch(e){document.getElementById("status").textContent="● Ошибка загрузки API"}
}
function renderTable(){
 let tbody=document.getElementById("tbody");
 tbody.innerHTML="";
 allData.sort((a,b)=>Math.abs(Number(b.priceChangePercent))-Math.abs(Number(a.priceChangePercent)));
 let strong=0;
 allData.forEach(x=>{
  let p=Number(x.priceChangePercent);
  let sig=p>1.8?"LONG":p<-1.8?"SHORT":"WAIT";
  if(Math.abs(p)>3)strong++;
  let tr=document.createElement("tr");
  tr.dataset.symbol=x.symbol;
  tr.innerHTML=`<td><span class="coin">${x.symbol.replace("USDT","")}</span><br><span class="symbol">USDT</span></td>
  <td>${fmt(Number(x.lastPrice))}</td>
  <td class="${p>=0?'green':'red'}">${p>=0?'+':''}${p.toFixed(2)}%</td>
  <td>—</td>
  <td><span class="badge ${sig.toLowerCase()}">${sig}</span></td>`;
  tr.onclick=()=>selectCoin(x.symbol);
  tbody.appendChild(tr);
 });
 document.getElementById("strong").textContent=strong;
 filterTable();
}
function filterTable(){
 const q=document.getElementById("search").value.toUpperCase();
 document.querySelectorAll("#tbody tr").forEach(tr=>tr.style.display=tr.dataset.symbol.includes(q)?"":"none");
}
function initChart(){
 chart=LightweightCharts.createChart(document.getElementById("chart"),{
  layout:{background:{color:"#121925"},textColor:"#e1e7ef"},
  grid:{vertLines:{color:"#1e2938"},horzLines:{color:"#1e2938"}},
  rightPriceScale:{borderColor:"#344158"},
  timeScale:{borderColor:"#344158",timeVisible:true,secondsVisible:false},
  crosshair:{mode:1},
  width:document.getElementById("chart").clientWidth,
  height:420
 });
 candleSeries=chart.addCandlestickSeries({upColor:"#00d68f",downColor:"#ff5263",borderUpColor:"#00d68f",borderDownColor:"#ff5263",wickUpColor:"#00d68f",wickDownColor:"#ff5263"});
 ema20Series=chart.addLineSeries({color:"#f5c542",lineWidth:1});
 ema50Series=chart.addLineSeries({color:"#52a8ff",lineWidth:1});
 window.addEventListener("resize",()=>chart.applyOptions({width:document.getElementById("chart").clientWidth}));
}
async function selectCoin(s){
 selected=s;
 document.getElementById("chart-title").textContent=s.replace("USDT","/USDT");
 await loadChart();
}
async function loadChart(){
 try{
  const raw=await getJSON(api+`/api/v3/klines?symbol=${selected}&interval=${timeframe}&limit=200`);
  candles=raw.map(x=>({time:x[0]/1000,open:+x[1],high:+x[2],low:+x[3],close:+x[4]}));
  candleSeries.setData(candles);
  const closes=candles.map(x=>x.close);
  ema20Series.setData(candles.map((c,i)=>({time:c.time,value:ema(closes,20)[i]})));
  ema50Series.setData(candles.map((c,i)=>({time:c.time,value:ema(closes,50)[i]})));
  chart.timeScale().fitContent();
  updateSignal();
 }catch(e){document.getElementById("status").textContent="● Ошибка графика"}
}
function setTF(tf,btn){
 timeframe=tf;
 document.querySelectorAll(".tf button").forEach(x=>x.classList.remove("active"));
 btn.classList.add("active");
 loadChart();
}
function updateSignal(){
 if(!candles.length)return;
 let closes=candles.map(c=>c.close);
 let price=closes.at(-1),sig=getSignal({priceChangePercent:0},closes);
 let type=sig.type;
 document.getElementById("signal-badge").className="badge "+type.toLowerCase();
 document.getElementById("signal-badge").textContent=type;
 document.getElementById("signal-text").textContent=type==="LONG"?"ПОКУПКА":type==="SHORT"?"ПРОДАЖА":"ОЖИДАНИЕ";
 document.getElementById("signal-text").className="signal "+(type==="LONG"?"green":type==="SHORT"?"red":"yellow");
 document.getElementById("confidence").textContent=Math.round(sig.confidence)+"%";
 document.getElementById("entry").textContent=fmt(price);
 let risk=price*0.012, direction=type==="SHORT"?-1:1;
 document.getElementById("sl").textContent=fmt(price-direction*risk);
 document.getElementById("tp1").textContent=fmt(price+direction*risk);
 document.getElementById("tp2").textContent=fmt(price+direction*risk*2);
 document.getElementById("tp3").textContent=fmt(price+direction*risk*3);
 document.getElementById("rsi").textContent=sig.rsi.toFixed(1);
 document.getElementById("ema20").textContent=fmt(sig.e20);
 document.getElementById("ema50").textContent=fmt(sig.e50);
}
async function refreshAll(){await loadScanner();await loadChart()}
initChart();
refreshAll();
setInterval(loadScanner,15000);
setInterval(loadChart,60000);
</script>
</body>
</html>
