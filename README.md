<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>UK Weather Wardrobe & Wheel Check</title>
<style>
:root{--bg:#0f172a;--card:#1e293b;--card2:#273449;--accent:#38bdf8;--accent2:#f59e0b;--good:#22c55e;--warn:#f59e0b;--bad:#ef4444;--text:#e5e7eb;--muted:#94a3b8}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,sans-serif;background:linear-gradient(180deg,#020617,#0f172a 40%,#111827);color:var(--text);min-height:100vh}
header{padding:28px 20px 12px;text-align:center}
h1{margin:0;font-size:clamp(1.6rem,4vw,2.4rem)}
.subtitle{color:var(--muted);margin:8px auto 0;max-width:760px}
main{max-width:1100px;margin:0 auto;padding:16px}
.location-bar{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-bottom:18px}
.loc-btn{border:1px solid #334155;background:#111827;color:var(--text);padding:10px 16px;border-radius:999px;cursor:pointer;font-weight:600}
.loc-btn.active{background:var(--accent);color:#001018;border-color:var(--accent)}
.card{background:rgba(30,41,59,.88);border:1px solid #334155;border-radius:18px;padding:18px}
.current-main{display:flex;align-items:center;gap:18px;flex-wrap:wrap}
.big-icon{font-size:4rem;line-height:1}
.temp{font-size:2.2rem;font-weight:800;margin:4px 0}
.temp span{font-size:1rem;color:var(--muted);font-weight:500}
.metrics{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin-top:14px}
.metric{background:var(--card2);border-radius:12px;padding:10px}
.metric .label{color:var(--muted);font-size:.8rem}
.metric .value{font-size:1.05rem;font-weight:700;margin-top:2px}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0 10px}
.tab-btn{background:#111827;border:1px solid #334155;color:var(--text);padding:8px 14px;border-radius:10px;cursor:pointer}
.tab-btn.active{background:var(--accent2);color:#1f1300;border-color:var(--accent2)}
.panel{display:none}.panel.active{display:block}
.forecast-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:10px}
.day-card{background:var(--card2);border-radius:14px;padding:12px;text-align:center}
.day-card .date{font-weight:700;font-size:.9rem}
.day-card .icon{font-size:2rem;margin:6px 0}
.day-card .range{font-weight:700}
.day-card .sub{color:var(--muted);font-size:.8rem;margin-top:4px}
.advice-list{display:grid;gap:8px;margin-top:10px}
.advice-item{background:var(--card2);border-left:4px solid var(--accent);padding:10px 12px;border-radius:10px}
.score-ring{width:120px;height:120px;border-radius:50%;display:grid;place-items:center;font-size:2rem;font-weight:900;margin:10px auto;border:8px solid #334155}
.score-good{border-color:var(--good);color:var(--good)}
.score-warn{border-color:var(--warn);color:var(--warn)}
.score-bad{border-color:var(--bad);color:var(--bad)}
.factor{padding:8px 0;border-bottom:1px solid #334155}
.factor:last-child{border-bottom:none}
.extras-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.toast{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);background:#111827;border:1px solid #334155;padding:10px 14px;border-radius:10px;display:none;z-index:10}
.loading{text-align:center;color:var(--muted);padding:24px}
a{color:var(--accent)}
footer{text-align:center;color:var(--muted);padding:24px;font-size:.85rem}
</style>
</head>
<body>
<header>
<h1>UK Weather Wardrobe & Wheel Check</h1>
<p class="subtitle">Three hand-picked UK spots: Didsbury, Leith and Clifton. Practical 7-day forecasts, “what to wear” advice, driving-condition scoring, and fun extras.</p>
</header>
<main>
<div class="location-bar" id="locationBar"></div>
<section class="card" id="currentCard"><div class="loading">Loading weather…</div></section>
<div class="tabs">
<button class="tab-btn active" data-tab="forecast">7-Day Forecast</button>
<button class="tab-btn" data-tab="wear">What to Wear</button>
<button class="tab-btn" data-tab="drive">Driving Conditions</button>
<button class="tab-btn" data-tab="extras">Extras</button>
</div>
<section id="forecast" class="panel active card"><div class="loading">Loading forecast…</div></section>
<section id="wear" class="panel card"><div class="loading">Loading clothing advice…</div></section>
<section id="drive" class="panel card"><div class="loading">Loading driving advice…</div></section>
<section id="extras" class="panel card"><div class="loading">Loading extras…</div></section>
</main>
<div class="toast" id="toast"></div>
<footer>Data: Open-Meteo. Guidance only — check official Met Office warnings and local road reports before travel.</footer>
<script>
const LOCATIONS=[
{name:"Didsbury, Manchester",lat:53.4167,lon:-2.2333,vibe:"Leafy suburb, changeable"},
{name:"Leith, Edinburgh",lat:55.9810,lon:-3.1690,vibe:"Coastal capital breeze"},
{name:"Clifton, Bristol",lat:51.4550,lon:-2.6240,vibe:"Hilly, mild, occasionally soggy"}
];
let selected=0,weatherData=null;
const els={locationBar:document.getElementById("locationBar"),currentCard:document.getElementById("currentCard"),forecast:document.getElementById("forecast"),wear:document.getElementById("wear"),drive:document.getElementById("drive"),extras:document.getElementById("extras"),toast:document.getElementById("toast")};

function showToast(msg){els.toast.textContent=msg;els.toast.style.display="block";setTimeout(()=>els.toast.style.display="none",3200)}
function clamp(v,min,max){return Math.max(min,Math.min(max,v))}
function fmtDate(iso){const d=new Date(iso+"T12:00:00");return d.toLocaleDateString("en-GB",{weekday:"short",day:"numeric",month:"short"})}
function fmtTime(iso){const d=new Date(iso);return d.toLocaleTimeString("en-GB",{hour:"2-digit",minute:"2-digit"})}
function weatherText(code){const m={0:"Clear sky",1:"Mainly clear",2:"Partly cloudy",3:"Overcast",45:"Fog",48:"Rime fog",51:"Light drizzle",53:"Moderate drizzle",55:"Dense drizzle",56:"Light freezing drizzle",57:"Dense freezing drizzle",61:"Slight rain",63:"Moderate rain",65:"Heavy rain",66:"Light freezing rain",67:"Heavy freezing rain",71:"Slight snow",73:"Moderate snow",75:"Heavy snow",77:"Snow grains",80:"Slight showers",81:"Moderate showers",82:"Violent showers",85:"Slight snow showers",86:"Heavy snow showers",95:"Thunderstorm",96:"Thunderstorm with hail",99:"Thunderstorm with heavy hail"};return m[code]||"Mixed conditions"}
function iconFor(code,isDay=1){if(code===0)return isDay?"☀️":"🌙";if(code===1)return isDay?"🌤️":"🌙";if(code===2)return"⛅";if(code===3)return"☁️";if(code===45||code===48)return"🌫️";if([51,53,55,56,57].includes(code))return"🌦️";if([61,63,65,66,67,80,81,82].includes(code))return"🌧️";if([71,73,75,77,85,86].includes(code))return"🌨️";if([95,96,99].includes(code))return"⛈️";return"🌡️"}
function isSnow(code){return[71,73,75,77,85,86].includes(code)}
function rainCodes(code){return[51,53,55,56,57,61,63,65,66,67,80,81,82].includes(code)}

async function fetchWeather(loc){
const url=`https://api.open-meteo.com/v1/forecast?latitude=${loc.lat}&longitude=${loc.lon}&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,pressure_msl,wind_speed_10m,wind_direction_10m,wind_gusts_10m&daily=weather_code,temperature_2m_max,temperature_2m_min,apparent_temperature_max,apparent_temperature_min,sunrise,sunset,uv_index_max,precipitation_sum,precipitation_hours,precipitation_probability_max,wind_speed_10m_max,wind_gusts_10m_max,wind_direction_10m_dominant&timezone=Europe%2FLondon&forecast_days=7`;
const r=await fetch(url);if(!r.ok)throw new Error("Weather request failed");return r.json();
}
function mockData(loc){
const times=[];const d=new Date();for(let i=0;i<7;i++){const x=new Date(d);x.setDate(d.getDate()+i);times.push(x.toISOString().slice(0,10))}
return {current:{temperature_2m:11,apparent_temperature:9,relative_humidity_2m:78,is_day:1,precipitation:0.2,weather_code:3,cloud_cover:65,pressure_msl:1012,wind_speed_10m:18,wind_direction_10m:230,wind_gusts_10m:32},daily:{time:times,weather_code:[3,61,2,0,80,45,1],temperature_2m_max:[12,10,13,15,11,9,14],temperature_2m_min:[6,5,7,8,4,3,7],apparent_temperature_max:[10,8,11,13,9,7,12],apparent_temperature_min:[4,3,5,6,2,1,5],sunrise:times.map(t=>t+"T07:10"),sunset:times.map(t=>t+"T16:45"),uv_index_max:[2,1,3,4,2,1,3],precipitation_sum:[0.5,4.2,0,0,2.1,0.1,0.8],precipitation_hours:[2,6,0,0,3,1,2],precipitation_probability_max:[35,80,10,5,70,25,45],wind_speed_10m_max:[20,28,15,12,24,30,18],wind_gusts_10m_max:[35,48,24,20,42,55,30],wind_direction_10m_dominant:[230,250,210,180,260,280,220]},mock:true};
}

function renderLocationBar(){
els.locationBar.innerHTML=LOCATIONS.map((loc,i)=>`<button class="loc-btn ${i===selected?"active":""}" data-i="${i}">${loc.name}</button>`).join("");
els.locationBar.querySelectorAll("button").forEach(b=>b.addEventListener("click",()=>loadLocation(Number(b.dataset.i))));
}

async function loadLocation(i){
selected=i;renderLocationBar();
els.currentCard.innerHTML='<div class="loading">Loading weather…</div>';
els.forecast.innerHTML='<div class="loading">Loading forecast…</div>';
els.wear.innerHTML='<div class="loading">Loading clothing advice…</div>';
els.drive.innerHTML='<div class="loading">Loading driving advice…</div>';
els.extras.innerHTML='<div class="loading">Loading extras…</div>';
try{weatherData=await fetchWeather(LOCATIONS[i])}catch(e){weatherData=mockData(LOCATIONS[i]);showToast("Live weather unavailable — showing demo data.")}
renderAll();
}

function renderAll(){renderCurrent();renderForecast();renderWear();renderDrive();renderExtras()}

function renderCurrent(){
const loc=LOCATIONS[selected],c=weatherData.current,d=weatherData.daily;
els.currentCard.innerHTML=`
<div class="current-main">
<div class="big-icon">${iconFor(c.weather_code,c.is_day)}</div>
<div>
<h2>${loc.name}</h2>
<p style="color:var(--muted);margin:2px 0 8px">${loc.vibe}</p>
<p class="temp">${Math.round(c.temperature_2m)}°C <span>feels ${Math.round(c.apparent_temperature)}°C</span></p>
<p>${weatherText(c.weather_code)} · wind ${Math.round(c.wind_speed_10m)} km/h · gusts ${Math.round(c.wind_gusts_10m)} km/h</p>
</div></div>
<div class="metrics">
<div class="metric"><div class="label">Humidity</div><div class="value">${c.relative_humidity_2m}%</div></div>
<div class="metric"><div class="label">Pressure</div><div class="value">${Math.round(c.pressure_msl)} hPa</div></div>
<div class="metric"><div class="label">Cloud</div><div class="value">${c.cloud_cover}%</div></div>
<div class="metric"><div class="label">Today max/min</div><div class="value">${Math.round(d.temperature_2m_max[0])}° / ${Math.round(d.temperature_2m_min[0])}°</div></div>
<div class="metric"><div class="label">Rain chance</div><div class="value">${d.precipitation_probability_max[0]}%</div></div>
<div class="metric"><div class="label">UV index</div><div class="value">${d.uv_index_max[0]}</div></div>
</div>`;
}

function renderForecast(){
const d=weatherData.daily;
els.forecast.innerHTML=`<h2>7-Day Forecast</h2><div class="forecast-grid">${d.time.map((t,i)=>`
<div class="day-card">
<div class="date">${fmtDate(t)}</div>
<div class="icon">${iconFor(d.weather_code[i],1)}</div>
<div class="range">${Math.round(d.temperature_2m_max[i])}° / ${Math.round(d.temperature_2m_min[i])}°</div>
<div class="sub">${weatherText(d.weather_code[i])}</div>
<div class="sub">Rain ${d.precipitation_probability_max[i]}% · ${d.precipitation_sum[i].toFixed(1)} mm</div>
<div class="sub">Wind ${Math.round(d.wind_gusts_10m_max[i])} km/h gusts</div>
</div>`).join("")}</div>`;
}

function wearAdvice(day){
const tMax=day.temperature_2m_max,tMin=day.temperature_2m_min,rainProb=day.precipitation_probability_max,rain=day.precipitation_sum,gust=day.wind_gusts_10m_max,uv=day.uv_index_max,code=day.weather_code;
const items=[];
if(tMax<5)items.push("Insulated coat or puffer, plus warm base layer");
else if(tMax<10)items.push("Warm coat + knitwear");
else if(tMax<16)items.push("Jacket or cardigan");
else if(tMax<22)items.push("Light layers");
else items.push("T-shirt/shorts weather — rare UK flex");
if(isSnow(code)||rainProb>=70||rain>=3)items.push(isSnow(code)?"Waterproof boots with grip":"Waterproof jacket + umbrella");
else if(rainProb>=40)items.push("Packable rain layer");
if(gust>=60)items.push("Windproof outer + secure hat");
else if(gust>=40)items.push("Wind-resistant layer");
if(uv>=6)items.push("SPF 30+ and sunglasses");
else if(uv>=4)items.push("Sunglasses if bright");
if(isSnow(code)||tMin<=2)items.push("Grippy footwear");
else if(rainProb>=60)items.push("Waterproof shoes");
else items.push("Comfortable trainers");
let note="Balanced UK day.";
if(rainProb>=70)note="Brolly is not optional.";
else if(tMax<8)note="Dress warmer than you think.";
else if(tMax>=20&&rainProb<30)note="Beer-garden potential.";
else if(gust>=50)note="Hold onto your hat.";
return{items,note};
}

function renderWear(){
const d=weatherData.daily;
const todayAdvice=wearAdvice({temperature_2m_max:d.temperature_2m_max[0],temperature_2m_min:d.temperature_2m_min[0],precipitation_probability_max:d.precipitation_probability_max[0],precipitation_sum:d.precipitation_sum[0],wind_gusts_10m_max:d.wind_gusts_10m_max[0],uv_index_max:d.uv_index_max[0],weather_code:d.weather_code[0]});
els.wear.innerHTML=`<h2>What to Wear</h2><p style="color:var(--muted)">${todayAdvice.note}</p><div class="advice-list">${todayAdvice.items.map(x=>`<div class="advice-item">${x}</div>`).join("")}</div><h3 style="margin-top:18px">Week at a glance</h3><div class="forecast-grid">${d.time.map((t,i)=>{const a=wearAdvice({temperature_2m_max:d.temperature_2m_max[i],temperature_2m_min:d.temperature_2m_min[i],precipitation_probability_max:d.precipitation_probability_max[i],precipitation_sum:d.precipitation_sum[i],wind_gusts_10m_max:d.wind_gusts_10m_max[i],uv_index_max:d.uv_index_max[i],weather_code:d.weather_code[i]});return`<div class="day-card"><div class="date">${fmtDate(t)}</div><div class="icon">${iconFor(d.weather_code[i],1)}</div><div class="range">${Math.round(d.temperature_2m_max[i])}° / ${Math.round(d.temperature_2m_min[i])}°</div><div class="sub">${a.items[0]}</div><div class="sub">${a.note}</div></div>`}).join("")}</div>`;
}

function driveAdvice(day){
let score=100;const factors=[];
const code=day.weather_code,rain=day.precipitation_sum,prob=day.precipitation_probability_max,gust=day.wind_gusts_10m_max,tMin=day.temperature_2m_min;
if(rainCodes(code)){if(rain>=10){score-=30;factors.push("Heavy rain: aquaplaning risk")}else if(rain>=4){score-=20;factors.push("Moderate rain: reduce speed")}else{score-=10;factors.push("Light rain: roads may be greasy")}}
if(isSnow(code)){score-=40;factors.push("Snow/ice: high slip risk")}
if(code===45||code===48){score-=35;factors.push("Fog: visibility reduced")}
if([95,96,99].includes(code)){score-=45;factors.push("Thunderstorm: avoid unnecessary travel")}
if(gust>=70){score-=30;factors.push("Strong gusts: high-sided vehicles at risk")}
else if(gust>=50){score-=18;factors.push("Gusty wind: keep both hands on wheel")}
else if(gust>=40){score-=8;factors.push("Breezy: allow extra space")}
if(tMin<=0){score-=30;factors.push("Freezing overnight: black ice possible")}
else if(tMin<=2&&prob>30){score-=18;factors.push("Near freezing with moisture: frost risk")}
score=clamp(score,0,100);
const level=score>=75?"Good":score>=45?"Caution":"Poor";
const cls=score>=75?"score-good":score>=45?"score-warn":"score-bad";
const advice=level==="Good"?["Normal driving, still keep distance","Use headlights in low light"]:level==="Caution"?["Slow down and increase following distance","Check tyres and wipers","Allow extra journey time"]:["Avoid non-essential travel","Expect delays and poor visibility","Consider public transport"];
if(!factors.length)factors.push("No major weather hazards flagged");
return{score,level,cls,factors,advice};
}

function renderDrive(){
const d=weatherData.daily;
const today=driveAdvice({weather_code:d.weather_code[0],precipitation_sum:d.precipitation_sum[0],precipitation_probability_max:d.precipitation_probability_max[0],wind_gusts_10m_max:d.wind_gusts_10m_max[0],temperature_2m_min:d.temperature_2m_min[0]});
els.drive.innerHTML=`<h2>Driving Conditions</h2><div class="score-ring ${today.cls}">${today.score}</div><p style="text-align:center;font-weight:700">${today.level}</p><div class="advice-list">${today.advice.map(x=>`<div class="advice-item">${x}</div>`).join("")}</div><h3 style="margin-top:18px">Factors today</h3>${today.factors.map(f=>`<div class="factor">${f}</div>`).join("")}<h3 style="margin-top:18px">7-day driving outlook</h3><div class="forecast-grid">${d.time.map((t,i)=>{const x=driveAdvice({weather_code:d.weather_code[i],precipitation_sum:d.precipitation_sum[i],precipitation_probability_max:d.precipitation_probability_max[i],wind_gusts_10m_max:d.wind_gusts_10m_max[i],temperature_2m_min:d.temperature_2m_min[i]});return`<div class="day-card"><div class="date">${fmtDate(t)}</div><div class="icon">${iconFor(d.weather_code[i],1)}</div><div class="range">${x.score}/100</div><div class="sub">${x.level}</div><div class="sub">${x.factors[0]}</div></div>`}).join("")}</div>`;
}

function renderExtras(){
const d=weatherData.daily,c=weatherData.current,loc=LOCATIONS[selected];
const sunrise=fmtTime(d.sunrise[0]),sunset=fmtTime(d.sunset[0]);
const daylight=((new Date(d.sunset[0])-new Date(d.sunrise[0]))/3600000).toFixed(1);
const laundry=clamp(100-(d.precipitation_probability_max[0]>40?40:0)-(d.precipitation_sum[0]>1?30:0)-(d.wind_gusts_10m_max[0]<8?10:0)-(d.temperature_2m_max[0]<12?10:0),0,100);
const pub=clamp((d.temperature_2m_max[0]>=18?40:10)+(d.precipitation_probability_max[0]<30?35:5)+(d.wind_gusts_10m_max[0]<25?25:5),0,100);
els.extras.innerHTML=`<h2>Extras</h2><div class="extras-grid">
<div class="metric"><div class="label">Sunrise</div><div class="value">${sunrise}</div></div>
<div class="metric"><div class="label">Sunset</div><div class="value">${sunset}</div></div>
<div class="metric"><div class="label">Daylight</div><div class="value">${daylight} hrs</div></div>
<div class="metric"><div class="label">UV index</div><div class="value">${d.uv_index_max[0]}</div></div>
<div class="metric"><div class="label">Humidity</div><div class="value">${c.relative_humidity_2m}%</div></div>
<div class="metric"><div class="label">Pressure</div><div class="value">${Math.round(c.pressure_msl)} hPa</div></div>
<div class="metric"><div class="label">Laundry score</div><div class="value">${laundry}/100</div></div>
<div class="metric"><div class="label">Pub garden score</div><div class="value">${pub}/100</div></div>
</div>
<h3 style="margin-top:18px">Important notes</h3>
<div class="advice-list">
<div class="advice-item">UK weather can change quickly; re-check before leaving.</div>
<div class="advice-item">This app gives guidance, not official warnings. Check <a href="https://www.metoffice.gov.uk/weather/warnings-and-advice/uk-warnings" target="_blank" rel="noopener">Met Office warnings</a>.</div>
<div class="advice-item">For road conditions, check local council gritting and traffic reports before long journeys.</div>
<div class="advice-item">Selected location: ${loc.name} (${loc.vibe}).</div>
</div>`;
}

document.querySelectorAll(".tab-btn").forEach(btn=>btn.addEventListener("click",()=>{
document.querySelectorAll(".tab-btn").forEach(b=>b.classList.remove("active"));
document.querySelectorAll(".panel").forEach(p=>p.classList.remove("active"));
btn.classList.add("active");
document.getElementById(btn.dataset.tab).classList.add("active");
}));

renderLocationBar();
loadLocation(0);
</script>
</body>
</html>
