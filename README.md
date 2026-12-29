# Hi there, I'm [BEN ALI DZ] 👋 
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>تحميل البرامج</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef2f1;--card:#fff;--ink:#14302b;--muted:#566b66;--line:#cfdbd8;--a:#0f6b57;--b:#8a5a00;color-scheme:light}
@media (prefers-color-scheme:dark){:root{--bg:#0f1c19;--card:#172824;--ink:#e6f0ed;--muted:#9fb5af;--line:#2b423c;--a:#4cc3a5;--b:#e0ac4a;color-scheme:dark}}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.7 Tajawal,Tahoma,sans-serif}
main{max-width:760px;margin:auto;padding:32px 18px}
h1{font-size:2rem;margin:0}
p{color:var(--muted)}
section{background:var(--card);border:1px solid var(--line);border-top:6px solid var(--c);border-radius:8px;padding:20px;margin:22px 0}
#budget{--c:var(--a)} #stock{--c:var(--b)}
h2{margin:0}
ul{list-style:none;padding:0;margin:0}
li{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;padding:12px 0;border-top:1px solid var(--line)}
small{display:block;color:var(--muted)}
a.btn{background:var(--c);color:var(--card);text-decoration:none;font-weight:800;padding:8px 20px;border-radius:6px}
a:focus-visible{outline:3px solid var(--ink);outline-offset:2px}
footer a{color:var(--a)}
</style>
</head>
<body>
<main>
<h1>تحميل البرامج</h1>
<p>حمّل النسخة التجريبية لمدة 14 يوماً، ثم راسلنا للحصول على مفتاح التفعيل.</p>
<div id="apps"></div>
<footer><p>لطلب مفتاح التفعيل أو المساعدة في التثبيت: <a href="https://wa.me/213000000000">راسلنا على واتساب</a></p></footer>
</main>
<script>
// عدّل هنا فقط: الأسماء والأحجام والروابط
const BASE = "https://github.com/USERNAME/downloads/releases/latest/download/";
const apps = [
  {id:"budget", name:"برنامج تسيير الميزانية", desc:"للمؤسسات العمومية والبلديات", files:[
    ["مثبّت البرنامج","Windows، ملف exe","BudgetSetup.exe"],
    ["دليل المستخدم","ملف PDF","BudgetGuide.pdf"]]},
  {id:"stock", name:"برنامج تسيير المخزون", desc:"للتجار والمحلات", files:[
    ["مثبّت البرنامج","Windows، ملف exe","StockSetup.exe"],
    ["دليل المستخدم","ملف PDF","StockGuide.pdf"]]}
];
document.getElementById("apps").innerHTML = apps.map(a => `
<section id="${a.id}"><h2>${a.name}</h2><p>${a.desc}</p><ul>${a.files.map(([t,info,f]) => `
<li><div>${t}<small>${info}</small></div><a class="btn" href="${BASE+f}" aria-label="تحميل ${t}، ${a.name}">تحميل</a></li>`).join("")}
</ul></section>`).join("");
</script>
</body>
</html>
