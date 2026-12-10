Теперь понял. У тебя код не отображается в приложении. Отправлю его тремя частями, чтобы ты мог скопировать.

Часть 1 из 3. Скопируй этот код:

<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#07152f">
<meta name="description" content="BARÇA NEWS — новости FC Barcelona">
<title>BARÇA NEWS — Всё о Barça</title>
<style>
:root{--bg:#061126;--red:#a7193f;--blue:#174b91;--gold:#e8c46b;--text:#f7f8fc;--muted:#aab8cf;--line:#ffffff16}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:radial-gradient(ellipse at 80% -10%,#1c3970 0,transparent 36%),var(--bg);color:var(--text);font-family:Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
a{color:inherit}
button,select{font:inherit}
.wrap{width:min(1120px,100% - 32px);margin:auto}
header{position:relative;overflow:hidden;background:linear-gradient(112deg,#061126 5%,#123b78 58%,#781b3a);border-bottom:1px solid var(--line)}
header:after{content:"FCB";position:absolute;right:-20px;bottom:-75px;font-weight:1000;font-size:clamp(150px,30vw,340px);letter-spacing:-.1em;color:#ffffff0b;pointer-events:none}
.topbar{position:relative;z-index:1;display:flex;align-items:center;justify-content:space-between;gap:12px;padding:20px 0}
.brand{display:flex;align-items:center;gap:11px;text-decoration:none}
.crest{width:45px;height:45px;display:grid;place-items:center;border:1px solid #e8c46b99;border-radius:14px;background:#061126aa;font-size:23px}
.brandname{font-weight:950;letter-spacing:1.5px;font-size:21px}
.brandname b{color:var(--gold)}
.tagline{font-size:9px;letter-spacing:2.4px;color:#e8c46b;margin-top:3px}
select{max-width:145px;background:#07152fe8;color:white;border:1px solid #ffffff45;border-radius:12px;padding:10px 12px}
.hero{position:relative;z-index:1;padding:32px 0 42px;max-width:760px}
.kicker{display:inline-flex;align-items:center;gap:8px;color:var(--gold);font-size:11px;font-weight:850;letter-spacing:2px}
.dot{width:7px;height:7px;border-radius:50%;background:#79e0a2}
.hero h1{font-size:clamp(34px,7vw,64px);line-height:.98;letter-spacing:-2px;margin:16px 0}
.hero h1 span{color:var(--gold)}
.hero p{max-width:550px;color:#d4deef;line-height:1.65;margin:0;font-size:15px}
.hero-actions{display:flex;flex-wrap:wrap;gap:10px;margin-top:22px}
.pill{display:inline-flex;align-items:center;justify-content:center;text-decoration:none;border-radius:12px;padding:12px 17px;font-size:13px;font-weight:800}
.primary{background:var(--gold);color:#15213a}
.secondary{border:1px solid #ffffff55;background:#07152f55}
nav{position:sticky;top:0;z-index:5;background:#07152fee;backdrop-filter:blur(16px);border-bottom:1px solid var(--line)}
.navinner{display:flex;gap:8px;overflow:auto;padding:11px 0;scrollbar-width:none}
.navinner button{white-space:nowrap;border:1px solid transparent;background:transparent;color:var(--muted);padding:10px 15px;border-radius:999px;font-weight:750;font-size:13px;cursor:pointer}
.navinner button.active{background:linear-gradient(110deg,var(--red),#742342);color:white}
main{padding:27px 0 50px}
.section-head{display:flex;align-items:end;justify-content:space-between;gap:12px;margin:0 0 16px}
.section-head h2{font-size:22px;margin:0}
.feature{display:grid;grid-template-columns:1.2fr .8fr;gap:16px;margin-bottom:30px}
.feature-main{min-height:210px;border-radius:22px;padding:23px;background:linear-gradient(135deg,#143f7b,#791d3c);display:flex;flex-direction:column;justify-content:end;position:relative;overflow:hidden;border:1px solid #ffffff20}
.feature-main:after{content:"🔵🔴";position:absolute;right:15px;top:14px;font-size:38px;opacity:.5}
.feature-main small{color:var(--gold);font-weight:850;letter-spacing:2px;font-size:10px}
.feature-main h2{font-size:clamp(25px,4vw,36px);margin:10px 0}
.feature-main p{color:#dce5f3;font-size:13px;line-height:1.5;margin:0}
.feature-side{display:grid;gap:12px}
.mini{border:1px solid var(--line);border-radius:18px;padding:18px;background:linear-gradient(140deg,#12284b,#0b1932)}
.mini span{font-size:10px;color:var(--gold);font-weight:850}
.mini h3{margin:8px 0 4px;font-size:17px}
.mini p{margin:0;color:var(--muted);font-size:12px;line-height:1.45}
.toolbar{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:14px}
.status{font-size:11px;color:var(--muted)}
.refresh{border:1px solid var(--line);background:#102344;color:#e8c46b;border-radius:10px;padding:9px 12px;font-size:12px;font-weight:750;cursor:pointer}
.cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:15px}
.card{min-width:0;background:linear-gradient(180deg,#112544,#0b1a33);border:1px solid var(--line);border-radius:17px;overflow:hidden}
.thumb{height:170px;background:linear-gradient(135deg,#143f7b,#791d3c);position:relative;overflow:hidden}
.thumb img{width:100%;height:100%;object-fit:cover;display:block}
.thumb .fallback{height:100%;display:grid;place-items:center;font-size:35px;color:var(--gold)}
.cardbody{padding:14px}
.source{font-size:10px;color:var(--gold);font-weight:850;letter-spacing:1px;text-transform:uppercase}
.card h3{font-size:15px;line-height:1.4;margin:8px 0 10px}
.card h3 a{text-decoration:none}
.date{font-size:11px;color:var(--muted)}
.empty{grid-column:1/-1;padding:25px;border:1px dashed #ffffff30;border-radius:16px;color:var(--muted);text-align:center;line-height:1.6}
.about{margin-top:42px;padding:25px;border:1px solid var(--line);border-radius:20px;background:linear-gradient(120deg,#10264a,#0b1932);display:flex;align-items:center;justify-content:space-between;gap:18px}
.about h2{margin:0 0 7px;font-size:20px}
.about p{margin:0;color:var(--muted);font-size:13px;line-height:1.6}
.insta{text-decoration:none;color:#07152f;background:var(--gold);padding:12px 15px;border-radius:12px;font-size:12px;font-weight:900}
footer{border-top:1px solid var(--line);padding:23px 0 35px;color:#8798b4;font-size:11px;line-height:1.7;text-align:center}
@media(max-width:760px){.feature{grid-template-columns:1fr}.feature-side{grid-template-columns:1fr 1fr}.cards{grid-template-columns:repeat(2,minmax(0,1fr))}.thumb{height:145px}}
@media(max-width:480px){.wrap{width:min(100% - 24px,1120px)}.topbar{padding:15px 0}.brandname{font-size:18px}.crest{width:40px;height:40px}.hero{padding:24px 0 32px}.hero h1{letter-spacing:-1.3px}.feature-side{grid-template-columns:1fr 1fr}.mini{padding:13px}.mini h3{font-size:14px}.cards{gap:10px}.thumb{height:118px}.cardbody{padding:11px}.card h3{font-size:13px}.about{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>

Часть 2 и 3 отправлю следующим сообщением.
