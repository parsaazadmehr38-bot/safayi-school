# safayi-school
SAFAYI SCHOOL - Virtual School Management System

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SAFAYI SCHOOL</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Tahoma, sans-serif;
}

body {
  background: #eef7fb;
  color: #18364a;
}

header {
  background: linear-gradient(120deg,#087eaa,#16b8c5);
  color: white;
  padding: 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo {
  font-size: 24px;
  font-weight: bold;
}

header p {
  margin-top: 8px;
  font-size: 13px;
}

.layout {
  display: flex;
  min-height: calc(100vh - 90px);
}

aside {
  width: 230px;
  background: white;
  padding: 20px 12px;
  border-left: 1px solid #dceaf0;
}

aside button {
  width: 100%;
  border: none;
  background: transparent;
  padding: 13px;
  text-align: right;
  border-radius: 10px;
  cursor: pointer;
  color: #31566b;
  margin-bottom: 5px;
  font-size: 14px;
}

aside button:hover,
aside button.active {
  background: #dff5f8;
  color: #0785a7;
}

main {
  flex: 1;
  padding: 25px;
  min-width: 0;
}

.welcome {
  background: white;
  border-radius: 18px;
  padding: 25px;
  margin-bottom: 22px;
  box-shadow: 0 4px 18px #16445b0d;
}

.welcome h2 {
  margin-bottom: 10px;
}

.welcome p {
  color: #668091;
  line-height: 1.9;
  font-size: 14px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 15px;
  margin-bottom: 25px;
}

.stat {
  background: white;
  border-radius: 15px;
  padding: 20px;
}

.stat strong {
  display: block;
  font-size: 25px;
  color: #078eaa;
  margin-bottom: 8px;
}

.stat span {
  color: #6b8492;
  font-size: 13px;
}

.tools {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

input {
  flex: 1;
  min-width: 180px;
  padding: 14px;
  border: 1px solid #d5e6ed;
  border-radius: 12px;
  outline: none;
  font-size: 14px;
}

input:focus {
  border-color: #08a9bd;
}

.section-title {
  margin: 25px 0 15px;
  font-size: 19px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill,minmax(190px,1fr));
  gap: 14px;
}

.card {
  background: white;
  border: 1px solid #e1edf1;
  border-radius: 15px;
  padding: 18px;
  cursor: pointer;
  transition: .2s;
}

.card:hover {
  transform: translateY(-4px);
  border-color: #20b5c5;
  box-shadow: 0 8px 20px #16445b12;
}

.card .emoji {
  font-size: 27px;
  margin-bottom: 13px;
}

.card h3 {
  font-size: 15px;
  margin-bottom: 9px;
}

.card p {
  color: #718996;
  font-size: 12px;
  line-height: 1.8;
}

.card small {
  display: inline-block;
  margin-top: 12px;
  color: #078eaa;
}

footer {
  text-align: center;
  color: #8097a3;
  font-size: 12px;
  padding: 25px;
}

@media(max-width:700px) {
  .layout {
    display: block;
  }

  aside {
    width: 100%;
    display: flex;
    overflow-x: auto;
    border-left: none;
    border-bottom: 1px solid #dceaf0;
    padding: 10px;
  }

  aside button {
    white-space: nowrap;
    width: auto;
    margin: 0 3px;
  }

  main {
    padding: 15px;
  }

  .stats {
    grid-template-columns: 1fr;
  }

  header {
    padding: 20px;
  }
}
</style>
</head>

<body>

<header>
  <div>
    <div class="logo">🏫 SAFAYI SCHOOL</div>
    <p>سامانه هوشمند و مجازی دبستان صفایی</p>
  </div>
  <div>نسخه آزمایشی 1.0</div>
</header>

<div class="layout">

<aside>
  <button class="active" onclick="showAll()">🏠 داشبورد</button>
  <button onclick="filterCategory('آموزش')">📚 آموزش</button>
  <button onclick="filterCategory('مدیریت')">🏫 مدیریت</button>
  <button onclick="filterCategory('سرگرمی')">🎮 سرگرمی</button>
  <button onclick="filterCategory('ارتباطات')">💬 ارتباطات</button>
  <button onclick="filterCategory('ویژه')">🌟 امکانات ویژه</button>
</aside>

<main>

<section class="welcome">
  <h2>به SAFAYI SCHOOL خوش آمدید 👋</h2>
  <p>
    اینجا مرکز آموزش، ارتباطات، فعالیت‌ها و خدمات مدرسه صفایی است.
    از بخش‌های مختلف سامانه دیدن کنید.
  </p>
</section>

<div class="stats">
  <div class="stat">
    <strong>۴۸+</strong>
    <span>امکانات پیشنهادی جدید</span>
  </div>
  <div class="stat">
    <strong>۶</strong>
    <span>پایه تحصیلی</span>
  </div>
  <div class="stat">
    <strong>۲۴/۷</strong>
    <span>دسترسی به بخش‌های سامانه</span>
  </div>
</div>

<div class="tools">
  <input id="search" placeholder="🔍 جست‌وجوی امکانات..." oninput="searchTools()">
</div>

<h2 class="section-title" id="heading">امکانات سامانه</h2>

<div class="cards" id="cards"></div>

</main>
</div>

<footer>
  SAFAYI SCHOOL | سامانه اختصاصی مدرسه صفایی
</footer>

<script>
const features = [
["📝","ثبت‌نام دانش‌آموزان جدید","مدیریت","ثبت درخواست ثبت‌نام"],
["🪪","کارت دانش‌آموزی دیجیتال","مدیریت","کارت شناسایی الکترونیکی"],
["📁","پرونده الکترونیکی دانش‌آموز","مدیریت","اطلاعات آموزشی دانش‌آموز"],
["📨","درخواست‌های اداری","مدیریت","ثبت و پیگیری درخواست‌ها"],
["📊","نظرسنجی دانش‌آموزان","مدیریت","نظرسنجی درباره مدرسه"],
["🏆","معلم برتر","مدیریت","انتخاب معلم برتر"],
["📜","بخش‌نامه‌ها و قوانین","مدیریت","آرشیو قوانین مدرسه"],
["🚌","سرویس مدرسه","مدیریت","اطلاعات سرویس‌ها"],
["⏰","ثبت تأخیر و غیبت","مدیریت","گزارش حضور و غیاب"],
["📈","عملکرد کلی مدرسه","مدیریت","گزارش‌های مدیریتی"],

["⚽","مسابقات بین کلاس‌ها","سرگرمی","رقابت دوستانه کلاس‌ها"],
["➗","لیگ ریاضی و علوم","سرگرمی","مسابقات علمی"],
["🚪","اتاق فرار آموزشی","سرگرمی","حل معماهای درسی"],
["🧩","بازی‌های معمایی گروهی","سرگرمی","بازی‌های فکری"],
["🌍","اطلاعات عمومی","سرگرمی","مسابقه دانستنی‌ها"],
["🥇","قهرمانان ماه","سرگرمی","جدول برترین‌ها"],
["🎯","مأموریت‌های هفتگی","سرگرمی","چالش‌های هفتگی"],
["🛍️","فروشگاه امتیازها","سرگرمی","جایزه‌های مجازی"],
["🎖️","نشان‌های افتخار","سرگرمی","مدال‌های دانش‌آموزی"],
["🏆","جام کلاس‌ها","سرگرمی","رقابت بین کلاس‌ها"],

["🎥","کلاس‌های ضبط‌شده","آموزش","مشاهده درس‌ها"],
["📋","آزمون تعیین سطح","آموزش","بررسی سطح درسی"],
["📅","برنامه‌ریز مطالعه","آموزش","تنظیم برنامه شخصی"],
["📒","دفترچه یادداشت آنلاین","آموزش","یادداشت‌های درسی"],
["🧮","ماشین‌حساب علمی","آموزش","ابزار محاسباتی"],
["✏️","حل تمرین","آموزش","راهنمای تمرین‌ها"],
["🔎","بانک سؤال","آموزش","جست‌وجوی سؤال‌ها"],
["📉","روند نتایج آزمون","آموزش","بررسی پیشرفت شخصی"],
["🧑‍🏫","آزمون‌ساز معلم","آموزش","ساخت آزمون توسط معلم"],
["🛤️","مسیر یادگیری پایه‌ها","آموزش","برنامه آموزشی هر پایه"],

["🏛️","سالن اجتماعات مجازی","ویژه","برگزاری مراسم آنلاین"],
["🖼️","نمایشگاه آثار دانش‌آموزان","ویژه","نمایش آثار"],
["🏫","تور سه‌بعدی مدرسه","ویژه","بازدید مجازی"],
["🗳️","رأی‌گیری شورای دانش‌آموزی","ویژه","انتخابات و نظرسنجی"],
["👨‍💼","صفحه مدیر مدرسه","ویژه","اطلاعیه‌های مدیریت"],
["📡","پخش زنده مراسم","ویژه","پخش برنامه‌های مدرسه"],
["🚌","ثبت‌نام اردوها","ویژه","درخواست شرکت در اردو"],
["📸","آلبوم خاطرات سال تحصیلی","ویژه","خاطرات مدرسه"],
["🗺️","نقشه فوق‌برنامه‌ها","ویژه","نمایش فعالیت‌ها"],
["🤝","انجمن‌های دانش‌آموزی","ویژه","معرفی انجمن‌ها"],

["👨‍👩‍👦","ارتباط والدین و معلم","ارتباطات","گفت‌وگوی خصوصی"],
["📞","درخواست تماس","ارتباطات","درخواست تماس مدرسه"],
["📬","صندوق پیام مدیر","ارتباطات","ارسال پیام به مدیر"],
["🗣️","نظرسنجی مدرسه","ارتباطات","بیان نظر دانش‌آموزان"],
["📢","اطلاعیه‌های کلاسی","ارتباطات","خبرهای مخصوص هر کلاس"],
["👥","پیام گروهی معلمان","ارتباطات","ارتباط معلمان"],
["🔔","پیگیری پیام‌ها","ارتباطات","وضعیت پاسخ پیام"],
["❔","پرسش‌های پرتکرار","ارتباطات","راهنمای استفاده"]
];

const cards = document.getElementById("cards");
const search = document.getElementById("search");
let currentCategory = "همه";

function render(list) {
  cards.innerHTML = "";

  if (!list.length) {
    cards.innerHTML = "<p>موردی پیدا نشد.</p>";
    return;
  }

  list.forEach(item => {
    const
 card = document.createElement("div");
    card.className = "card";

    const emoji = document.createElement("div");
    emoji.className = "emoji";
    emoji.textContent = item[0];

    const title = document.createElement("h3");
    title.textContent = item[1];

    const desc = document.createElement("p");
    desc.textContent = item[3];

    const category = document.createElement("small");
    category.textContent = item[2];

    card.append(emoji, title, desc, category);

    card.onclick = () => {
      alert("بخش «" + item[1] + "» هنوز در نسخه آزمایشی فعال نشده است.");
    };

    cards.appendChild(card);
  });
}

function showAll() {
  currentCategory = "همه";
  search.value = "";
  document.getElementById("heading").textContent = "امکانات سامانه";
  render(features);
}

function filterCategory(category) {
  currentCategory = category;
  search.value = "";
  document.getElementById("heading").textContent = category;
  render(features.filter(item => item[2] === category));
}

function searchTools() {
  const value = search.value.trim();
  const result = features.filter(item => {
    const matchesText = item.join(" ").includes(value);
    const matchesCategory =
      currentCategory === "همه" || item[2] === currentCategory;
    return matchesText && matchesCategory;
  });

  render(result);
}

render(features);
</script>

</body>
</html>
