<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>smughere</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0;font-family:Arial,Helvetica,sans-serif}
  body{background:#eaf1fb;color:#0f172a}
  .app{max-width:430px;margin:auto;min-height:100vh;background:#f5f8ff;padding:16px}
  .top{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
  .icon-btn{width:44px;height:44px;border-radius:50%;background:#fff;border:none;
    box-shadow:0 2px 8px rgba(0,0,0,.1);font-size:18px}
  .top h1{font-size:20px}
  .stories{display:flex;gap:14px;overflow-x:auto;padding-bottom:8px;margin-bottom:14px}
  .story{text-align:center;flex:0 0 auto;font-size:13px;cursor:pointer}
  .story .ring{width:68px;height:68px;border-radius:50%;border:3px solid #4aa3ff;
    background:#13306b;display:flex;align-items:center;justify-content:center;
    font-size:28px;margin:0 auto 6px}
  .card{background:#fff;border-radius:20px;overflow:hidden;margin-bottom:16px;
    box-shadow:0 4px 14px rgba(30,80,180,.1)}
  .banner{padding:16px;height:130px;color:#fff;position:relative;
    background:linear-gradient(135deg,#1d6ff2,#6ab4ff)}
  .banner.light{background:linear-gradient(135deg,#dbeafe,#eff6ff);color:#0f172a}
  .tag{display:inline-block;font-size:12px;background:rgba(255,255,255,.3);
    padding:4px 10px;border-radius:20px}
  .banner.light .tag{background:#fff;border:1px solid #cfe0ff}
  .price{position:absolute;bottom:12px;left:16px;font-size:38px;font-weight:bold}
  .price small{font-size:18px}
  .emoji{position:absolute;right:16px;top:20px;font-size:56px}
  .body{padding:16px}
  .body h2{font-size:20px;margin-bottom:6px}
  .body p{font-size:14px;color:#475569;line-height:1.5;margin-bottom:14px}
  .row{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .step{display:flex;align-items:center;gap:10px;font-weight:bold;font-size:14px}
  .step span{width:34px;height:34px;border:1px solid #cbd5e1;border-radius:50%;
    display:flex;align-items:center;justify-content:center}
  .btn{background:#1570ef;color:#fff;border:none;padding:10px 22px;
    border-radius:20px;font-size:15px;font-weight:bold;cursor:pointer;text-decoration:none}
  .contact{background:#25d366;display:block;text-align:center;padding:14px;
    border-radius:16px;color:#fff;font-weight:bold;text-decoration:none;margin-top:6px}
  footer{text-align:center;font-size:12px;color:#64748b;margin-top:16px}
</style>
</head>
<body>
<div class="app">

  <div class="top">
    <button class="icon-btn">☰</button>
    <h1>smughere</h1>
    <button class="icon-btn">👛</button>
  </div>

  <div class="stories">
    <div class="story"><div class="ring">🔔</div>What's New</div>
    <div class="story"><div class="ring">🏆</div>Top Earners</div>
    <div class="story"><div class="ring">🎁</div>Daily Bonus</div>
    <div class="story"><div class="ring">🔥</div>Hot Gigs</div>
  </div>

  <!-- Card 1 -->
  <div class="card">
    <div class="banner">
      <span class="tag">Featured</span>
      <div class="emoji">💰</div>
      <div class="price">Program 1</div>
    </div>
    <div class="body">
      <h2>Your Program Title</h2>
      <p>Write a short, honest description of this earning program and what people need to do.</p>
      <div class="row">
        <div class="step"><span>1</span>Quick start guide</div>
        <a class="btn" href="#">Start</a>
      </div>
    </div>
  </div>

  <!-- Card 2 -->
  <div class="card">
    <div class="banner light">
      <span class="tag">Beginner friendly</span>
      <div class="emoji">📝</div>
      <div class="price">Program 2</div>
    </div>
    <div class="body">
      <h2>Surveys &amp; Microtasks</h2>
      <p>Describe this program, how payouts work, and any requirements.</p>
      <div class="row">
        <div class="step"><span>1</span>Read the steps</div>
        <a class="btn" href="#">Start</a>
      </div>
    </div>
  </div>

  <!-- Contact -->
  <a class="contact" href="https://wa.me/91XXXXXXXXXX">💬 Need help? WhatsApp me</a>

  <footer>© smughere</footer>
</div>
</body>
</html>