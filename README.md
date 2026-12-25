<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Market Auto – Marketing Automation System</title>
<meta name="claude:search" content="A marketing automation CRM demo. Manage campaigns, email templates, subscribers, workflows and landing pages, and view analytics and reports. Red and white dashboard with sidebar and dark mode.">
<style>
/* Theme */
:root{--red:#DC2626;--bg:#FDF8F8;--card:#fff;--ink:#261a1a;--mute:#756363;--line:#eedede;color-scheme:light;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
:root[data-theme=dark]{--bg:#171213;--card:#221a1b;--ink:#f5eaea;--mute:#b7a3a3;--line:#3d2d2f;color-scheme:dark}
*{box-sizing:border-box;margin:0}
body{font:15px/1.5 "Segoe UI",system-ui,sans-serif;background:var(--bg);color:var(--ink)}
aside{position:fixed;top:0;bottom:0;left:0;width:210px;background:var(--red);padding:18px 10px;overflow:auto;z-index:3;transition:left .2s}
aside b{display:block;color:#fff;font-size:20px;padding:0 10px 14px}
aside button{display:block;width:100%;text-align:left;background:none;color:#fff;border:0;padding:9px 10px;border-radius:6px}
aside button.on{background:#fff;color:#b91c1c;font-weight:600}
main{margin-left:210px;padding:0 22px 40px}
header{display:flex;gap:10px;align-items:center;justify-content:space-between;padding:14px 0;border-bottom:1px solid var(--line);margin-bottom:18px}
h1{font-size:24px}h2{font-size:16px;margin:0 0 10px}
button,input,select,textarea{font:inherit;cursor:pointer}
input,select,textarea{background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:6px;padding:8px;cursor:auto;max-width:100%}
.btn{background:var(--red);color:#fff;border:1px solid var(--red);border-radius:6px;padding:7px 13px}
.alt{background:var(--card);color:var(--ink);border-color:var(--line)}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(280px,100%),1fr));gap:14px;margin-bottom:14px}
.box{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px;margin-bottom:14px;overflow-x:auto}
.grid .box{margin:0}
.stats{display:flex;flex-wrap:wrap;background:var(--card);border:1px solid var(--line);border-top:4px solid var(--red);margin-bottom:14px}
.stats div{flex:1;min-width:130px;padding:14px}.stats strong{display:block;font-size:28px}
table{width:100%;border-collapse:collapse;white-space:nowrap}
th,td{text-align:left;padding:8px;border-bottom:1px solid var(--line)}
td .btn{padding:3px 8px;font-size:13px;margin-right:4px}
.tag{border:1px solid var(--red);color:var(--red);border-radius:20px;padding:1px 8px;font-size:12px}
.col{display:flex;align-items:flex-end;gap:10px;height:170px}
.col div{flex:1;text-align:center;font-size:12px;display:flex;flex-direction:column;justify-content:flex-end;height:100%}
.col i{display:block;background:var(--red);border-radius:4px 4px 0 0}
.meter{height:10px;background:var(--line);margin:3px 0 10px}.meter i{display:block;height:100%;background:var(--red)}
dialog{margin:auto;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:10px;width:min(460px,94vw);padding:18px}
dialog label{display:block;margin-bottom:8px;font-size:13px}dialog label>*{display:block;width:100%}
iframe{width:100%;height:220px;border:1px solid var(--line);background:#fff}
#toast{position:fixed;right:14px;bottom:14px;background:#261a1a;color:#fff;padding:10px 14px;border-radius:6px;display:none;z-index:5}
#menu{display:none}
@media(max-width:760px){aside{left:-220px}aside.open{left:0}main{margin:0;padding:0 12px 40px}#menu{display:block}h1{font-size:19px}}
</style>
</head>
<body>
<aside id="side"><b>&#x1F4E2; Market Auto</b><nav id="nav"></nav></aside>
<main>
<header><button id="menu" class="btn alt" aria-label="Menu">☰</button><h1 id="title"></h1>
<span><button id="dark" class="btn alt">&#x1F313;</button> <button id="who" class="btn alt">Log in</button></span></header>
<div id="view"></div>
</main>
<dialog id="dlg"></dialog><div id="toast" role="status"></div>
<script>
// ---------- Data ----------
const seed={
campaigns:[
{id:1,name:"Summer Sale 2026",type:"Email Campaign",status:"In Progress",audience:"All",date:"2026-06-20",sent:1200,open:45.2,click:12.8,bounce:2.1,conv:3.4,cost:5000,revenue:18500},
{id:2,name:"New Collection Launch",type:"Email Campaign",status:"Scheduled",audience:"Engaged",date:"2026-12-28",sent:0,open:0,click:0,bounce:0,conv:0,cost:3000,revenue:0},
{id:3,name:"Diwali Offers",type:"Newsletter",status:"Completed",audience:"All",date:"2026-10-30",sent:2400,open:52.6,click:18.3,bounce:1.4,conv:5.9,cost:8000,revenue:41000}],
templates:[{id:1,name:"Welcome",subject:"Welcome, {{name}}!",content:"<h2>Hello {{name}}</h2><p>Thanks for joining us.</p>"},
{id:2,name:"Cart Reminder",subject:"You left something",content:"<h2>Still thinking, {{name}}?</h2><p>Your cart is waiting.</p>"}],
subscribers:[{id:1,name:"John Smith",email:"john@email.com",status:"active",segment:"Engaged",date:"2026-01-15"},
{id:2,name:"Sarah Johnson",email:"sarah@email.com",status:"active",segment:"New",date:"2026-02-20"},
{id:3,name:"Arun Kumar",email:"arun@email.com",status:"unsubscribed",segment:"Inactive",date:"2026-03-05"}],
workflows:[{id:1,name:"Welcome series",trigger:"New subscriber",actions:"Send Welcome, Wait 2 days, Send tips",status:"Active"},
{id:2,name:"Abandoned cart",trigger:"Cart abandoned",actions:"Wait 1 hour, Send Cart Reminder",status:"Paused"}],
pages:[{id:1,name:"Festive Offer",headline:"Flat 30% off this week",text:"Join our list to get your code.",button:"Get my code"}],
users:[],user:null};
let db=JSON.parse(JSON.stringify(seed));
try{db=JSON.parse(localStorage.getItem("marketauto"))||db}catch(e){}
const save=()=>{try{localStorage.setItem("marketauto",JSON.stringify(db))}catch(e){}};
// ---------- Helpers ----------
const $=id=>document.getElementById(id);
const esc=v=>String(v??"").replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const toast=m=>{const t=$("toast");t.textContent=m;t.style.display="block";clearTimeout(t.h);t.h=setTimeout(()=>t.style.display="none",2200)};
const next=a=>Math.max(0,...a.map(x=>x.id))+1;
const statuses=["Draft","Scheduled","In Progress","Completed","Cancelled"];
const fields={
campaigns:[["name"],["type",["Email Campaign","Newsletter","Promotion"]],["status",statuses],["audience",["All","New","Engaged","Inactive"]],["date","date"],["cost","number"],["revenue","number"]],
templates:[["name"],["subject"],["content","area"]],
subscribers:[["name"],["email","email"],["status",["active","unsubscribed"]],["segment",["New","Engaged","Inactive"]],["date","date"]],
workflows:[["name"],["trigger",["New subscriber","Cart abandoned","No opens in 30 days"]],["actions","area"],["status",["Active","Paused"]]],
pages:[["name"],["headline"],["text","area"],["button"]]};
// ---------- Create / edit / delete ----------
function dialog(html,onOk){const d=$("dlg");d.innerHTML=`<form method="dialog">${html}<div class="bar"><button class="btn" value="ok">${onOk?"Save":"Close"}</button>${onOk?'<button class="btn alt" value="no" formnovalidate>Cancel</button>':""}</div></form>`;
d.returnValue="";d.onclose=()=>d.returnValue==="ok"&&onOk&&onOk(new FormData(d.querySelector("form")));d.showModal()}
function edit(k,id){const old=db[k].find(x=>x.id===id)||{};
dialog(`<h2>${id?"Edit":"New"} ${k.slice(0,-1)}</h2>`+fields[k].map(([f,t])=>{const v=esc(old[f]);
const i=Array.isArray(t)?`<select name="${f}">${t.map(o=>`<option ${o===old[f]?"selected":""}>${o}</option>`).join("")}</select>`:t==="area"?`<textarea name="${f}" rows="4" required>${v}</textarea>`:`<input name="${f}" type="${t||"text"}" value="${v}" required>`;
return `<label>${f}${i}</label>`}).join(""),fd=>{const o=Object.fromEntries(fd);
if(k==="campaigns"){o.cost=+o.cost;o.revenue=+o.revenue}
if(id)Object.assign(old,o);else db[k].push({id:next(db[k]),sent:0,open:0,click:0,bounce:0,conv:0,...o});save();render();toast("Saved")})}
function del(k,id){dialog("<h2>Delete this item?</h2>",()=>{db[k]=db[k].filter(x=>x.id!==id);save();render();toast("Deleted")})}
// Simulated sending
function launch(id){const c=db.campaigns.find(x=>x.id===id),n=db.subscribers.filter(s=>s.status==="active"&&(c.audience==="All"||s.segment===c.audience)).length;
if(!n)return toast("No active subscribers in this audience");
Object.assign(c,{status:"Completed",sent:n,open:50,click:15,bounce:1,conv:4});save();render();toast(`Sent to ${n} (simulated)`)}
const preview=s=>`<iframe sandbox srcdoc="${esc(s.replace(/{{name}}/g,"John"))}"></iframe>`;
const show=id=>{const t=db.templates.find(x=>x.id===id);dialog(`<h2>${esc(t.subject.replace("{{name}}","John"))}</h2>${preview(t.content)}`)};
const testMail=id=>toast("Test email sent to "+(db.user||"demo@email.com")+" (simulated)");
function abTest(){const a=(20+Math.random()*30).toFixed(1),b=(20+Math.random()*30).toFixed(1);
dialog(`<h2>A/B subject test (simulated)</h2><p>Subject A open rate: ${a}%</p><p>Subject B open rate: ${b}%</p><p><b>Winner: ${+a>+b?"A":"B"}</b></p>`)}
// ---------- Import / export ----------
function exportCSV(k){const r=db[k],h=Object.keys(r[0]||{});if(!h.length)return toast("Nothing to export");
const csv=[h.join(),...r.map(o=>h.map(f=>`"${String(o[f]??"").replace(/"/g,'""')}"`).join())].join("\n");
const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv"}));a.download=k+".csv";a.click();
dialog(`<h2>${k}.csv</h2><textarea rows="8" style="width:100%" readonly>${esc(csv)}</textarea>`)}
function importCSV(){dialog('<h2>Import subscribers</h2><label>One per line: name,email<textarea name="t" rows="5" required></textarea></label>',fd=>{let n=0;
fd.get("t").split("\n").forEach(l=>{const[name,email]=l.split(",").map(s=>s&&s.trim());if(name&&/.+@.+\..+/.test(email)&&!db.subscribers.some(s=>s.email===email)){db.subscribers.push({id:next(db.subscribers),name,email,status:"active",segment:"New",date:new Date().toISOString().slice(0,10)});n++}});
save();render();toast(n+" imported")})}
// ---------- Simulated login ----------
const hash=s=>btoa(unescape(encodeURIComponent(s)));
function auth(){if(db.user)return dialog(`<h2>Profile</h2><p>${esc(db.user)}</p><button type="button" class="btn alt" onclick="db.user=null;save();$('dlg').close();render()">Log out</button>`);
dialog('<h2>Log in or register</h2><p>Demo only. Do not use a real password.</p><label>Email<input name="e" type="email" required></label><label>Password<input name="p" type="password" minlength="4" required></label>',fd=>{const e=fd.get("e"),p=hash(fd.get("p")),u=db.users.find(x=>x.e===e);
if(u&&u.p!==p)return toast("Wrong password");if(!u)db.users.push({e,p});db.user=e;save();render();toast(u?"Logged in":"Registered")})}
// ---------- Views ----------
const btn=(t,f,c="")=>`<button class="btn ${c}" onclick="${f}">${t}</button>`;
const acts=(k,id)=>btn("Edit",`edit('${k}',${id})`,"alt")+btn("Delete",`del('${k}',${id})`,"alt");
const table=(h,rows)=>`<div class="box"><table><tr>${h.map(x=>`<th>${x}</th>`).join("")}</tr>${rows.join("")||"<tr><td colspan=9>No matches. Change the filter or add one.</td></tr>"}</table></div>`;
const meter=(l,v)=>`${l}: ${v.toFixed(1)}%<div class="meter"><i style="width:${Math.min(v,100)}%"></i></div>`;
const chart=(title,data)=>{const m=Math.max(1,...data.map(d=>d[1]));return `<div class="box"><h2>${title}</h2><div class="col">${data.map(([l,v])=>`<div>${v}<i style="height:${v/m*75}%"></i>${esc(l)}</div>`).join("")}</div></div>`};
const sum=f=>db.campaigns.reduce((a,c)=>a+(+c[f]||0),0);
const avg=f=>{const s=db.campaigns.filter(c=>c.sent);return s.reduce((a,c)=>a+c[f],0)/(s.length||1)};
const stats=a=>`<div class="stats">${a.map(([l,v])=>`<div>${l}<strong>${v}</strong></div>`).join("")}</div>`;
let q="",flt="";
function listHtml(){const k=page.toLowerCase(),match=x=>JSON.stringify(x).toLowerCase().includes(q.toLowerCase())&&(!flt||x.status===flt||x.segment===flt);
const r=db[k].filter(match);
if(k==="campaigns")return table(["Name","Type","Audience","Date","Status","Actions"],r.map(c=>`<tr><td>${esc(c.name)}</td><td>${c.type}</td><td>${c.audience}</td><td>${c.date}</td><td><span class="tag">${c.status}</span></td><td>${["Draft","Scheduled","In Progress"].includes(c.status)?btn("Launch",`launch(${c.id})`):""}${acts(k,c.id)}</td></tr>`));
return table(["Name","Email","Segment","Status","Joined","Actions"],r.map(s=>`<tr><td>${esc(s.name)}</td><td>${esc(s.email)}</td><td>${s.segment}</td><td>${s.status}</td><td>${s.date}</td><td>${acts(k,s.id)}</td></tr>`))}
const tools=(k,opts,extra="")=>`<div class="bar"><input placeholder="Search" aria-label="Search" value="${esc(q)}" oninput="q=this.value;$('list').innerHTML=listHtml()"><select aria-label="Filter" onchange="flt=this.value;$('list').innerHTML=listHtml()"><option value="">All</option>${opts.map(o=>`<option ${o===flt?"selected":""}>${o}</option>`).join("")}</select>${btn("+ Add",`edit('${k}')`)}${btn("Export CSV",`exportCSV('${k}')`,"alt")}${extra}</div><div id="list">${listHtml()}</div>`;
const views={
Dashboard:()=>stats([["Campaigns",db.campaigns.length],["Subscribers",db.subscribers.length],["Avg open rate",avg("open").toFixed(1)+"%"],["Avg click rate",avg("click").toFixed(1)+"%"]])+`<div class="grid">${chart("Subscriber growth (sample)",[["Jul",320],["Aug",460],["Sep",610],["Oct",820],["Nov",980],["Dec",1150]])}${chart("Open rate by campaign",db.campaigns.map(c=>[c.name.split(" ")[0],c.open]))}</div>`,
Campaigns:()=>tools("campaigns",statuses,btn("A/B test","abTest()","alt")),
Templates:()=>`<div class="bar">${btn("+ Add","edit('templates')")}</div><div class="grid">${db.templates.map(t=>`<div class="box"><h2>${esc(t.name)}</h2><p>${esc(t.subject)}</p>${preview(t.content)}<div class="bar">${btn("Preview",`show(${t.id})`)}${btn("Send test",`testMail(${t.id})`,"alt")}${acts("templates",t.id)}</div></div>`).join("")}</div>`,
Subscribers:()=>tools("subscribers",["active","unsubscribed","New","Engaged","Inactive"],btn("Import CSV","importCSV()","alt")),
Analytics:()=>`<div class="grid">${db.campaigns.filter(c=>c.sent).map(c=>`<div class="box"><h2>${esc(c.name)}</h2>${meter("Open",c.open)}${meter("Click",c.click)}${meter("Bounce",c.bounce)}${meter("Conversion",c.conv)}</div>`).join("")}</div>`,
Workflows:()=>`<div class="bar">${btn("+ Add","edit('workflows')")}</div>`+db.workflows.map(w=>`<div class="box"><h2>${esc(w.name)} <span class="tag">${w.status}</span></h2><p>⚡ ${w.trigger} → ${w.actions.split(",").map(esc).join(" → ")}</p><div class="bar">${acts("workflows",w.id)}</div></div>`).join(""),
"Landing Pages":()=>`<div class="bar">${btn("+ Add","edit('pages')")}</div><div class="grid">${db.pages.map(p=>`<div class="box" style="text-align:center"><h1>${esc(p.headline)}</h1><p>${esc(p.text)}</p><p>${btn(esc(p.button),"toast('Lead captured (simulated)')")}</p><p>${acts("pages",p.id)}</p></div>`).join("")}</div>`,
Reports:()=>{const c=sum("cost"),r=sum("revenue");return stats([["Spend","₹"+c],["Revenue","₹"+r],["ROI",c?((r-c)/c*100).toFixed(0)+"%":"–"]])+table(["Campaign","Cost","Revenue","ROI"],db.campaigns.map(x=>`<tr><td>${esc(x.name)}</td><td>₹${x.cost}</td><td>₹${x.revenue}</td><td>${x.cost?((x.revenue-x.cost)/x.cost*100).toFixed(0)+"%":"–"}</td></tr>`))+btn("Export CSV","exportCSV('campaigns')")}};
let page="Dashboard";
function render(){$("title").textContent=page;$("who").textContent=db.user?"\u{1F464} Profile":"Log in";
$("nav").innerHTML=Object.keys(views).map((v,i)=>`<button class="${v===page?"on":""}" onclick="go('${v}')">${["\u{1F4CA}","\u{1F4E3}","✉️","\u{1F465}","\u{1F4C8}","⚙","\u{1F310}","\u{1F4C4}"][i]} ${v}</button>`).join("");$("view").innerHTML=views[page]()}
function go(v){page=v;q=flt="";$("side").classList.remove("open");render();scrollTo(0,0)}
$("menu").onclick=()=>$("side").classList.toggle("open");
$("who").onclick=auth;
$("dark").onclick=()=>{const r=document.documentElement;r.dataset.theme=r.dataset.theme==="dark"?"light":"dark"};
render();
</script>
</body>
</html>
