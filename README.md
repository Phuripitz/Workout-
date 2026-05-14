# Workout-
cat > /mnt/user-data/outputs/weekly-plan.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Weekly Fitness & Nutrition Plan</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Sarabun:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --card: #111111;
    --card2: #181818;
    --accent: #e8ff47;
    --accent2: #ff6b35;
    --text: #f0f0f0;
    --muted: #888;
    --border: #2a2a2a;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { background: var(--bg); color: var(--text); font-family: 'Sarabun', sans-serif; min-height: 100vh; padding: 24px 16px 48px; }

  .header { text-align: center; margin-bottom: 32px; }
  .header-tag { display: inline-block; background: var(--accent); color: #000; font-size: 11px; font-weight: 700; letter-spacing: 3px; padding: 4px 14px; margin-bottom: 12px; text-transform: uppercase; }
  .header h1 { font-family: 'Bebas Neue', sans-serif; font-size: clamp(42px, 10vw, 80px); letter-spacing: 4px; line-height: 0.9; }
  .header h1 span { color: var(--accent); }
  .header-sub { margin-top: 12px; color: var(--muted); font-size: 13px; letter-spacing: 1px; }

  .stats-bar { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 28px; }
  .stat-box { background: var(--card); border: 1px solid var(--border); padding: 14px 10px; text-align: center; position: relative; overflow: hidden; }
  .stat-box::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px; background: var(--accent); }
  .stat-val { font-family: 'Bebas Neue', sans-serif; font-size: 28px; color: var(--accent); line-height: 1; }
  .stat-label { font-size: 10px; color: var(--muted); letter-spacing: 1px; margin-top: 4px; text-transform: uppercase; }

  /* DAILY NUTRITION SUMMARY */
  .daily-nutrition { background: var(--card); border: 1px solid var(--border); margin-bottom: 28px; overflow: hidden; }
  .daily-nutrition-header { background: var(--card2); padding: 12px 16px; border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 8px; }
  .daily-nutrition-header span { font-family: 'Bebas Neue', sans-serif; font-size: 18px; letter-spacing: 2px; color: var(--accent); }
  .daily-nutrition-header small { font-size: 11px; color: var(--muted); }
  .nutrition-total-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0; border-bottom: 1px solid var(--border); }
  .nutrition-total-item { padding: 14px 8px; text-align: center; border-right: 1px solid var(--border); }
  .nutrition-total-item:last-child { border-right: none; }
  .nt-val { font-family: 'Bebas Neue', sans-serif; font-size: 24px; line-height: 1; }
  .nt-val.kcal { color: var(--accent); }
  .nt-val.pro { color: #ff6b6b; }
  .nt-val.carb { color: #ffd93d; }
  .nt-val.fat { color: #6bcb77; }
  .nt-label { font-size: 9px; color: var(--muted); letter-spacing: 1px; text-transform: uppercase; margin-top: 3px; }
  .meal-nutrition-list { padding: 0; }
  .meal-nutrition-row { display: grid; grid-template-columns: 1fr auto; align-items: center; padding: 10px 16px; border-bottom: 1px solid var(--border); gap: 8px; }
  .meal-nutrition-row:last-child { border-bottom: none; }
  .mn-meal { font-size: 10px; color: var(--muted); text-transform: uppercase; letter-spacing: 1px; }
  .mn-name { font-size: 12px; margin-top: 2px; }
  .mn-macros { display: flex; gap: 8px; text-align: right; flex-shrink: 0; }
  .mn-macro { font-size: 10px; }
  .mn-macro span { display: block; font-family: 'Bebas Neue', sans-serif; font-size: 16px; line-height: 1; }
  .mn-macro.p span { color: #ff6b6b; }
  .mn-macro.c span { color: #ffd93d; }
  .mn-macro.f span { color: #6bcb77; }
  .mn-macro.k span { color: var(--muted); }

  .macro-row { background: var(--card); border: 1px solid var(--border); padding: 16px; margin-bottom: 28px; display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 12px; text-align: center; }
  .macro-item { position: relative; }
  .macro-num { font-family: 'Bebas Neue', sans-serif; font-size: 32px; line-height: 1; }
  .macro-num.protein { color: #ff6b6b; }
  .macro-num.carb { color: #ffd93d; }
  .macro-num.fat { color: #6bcb77; }
  .macro-label { font-size: 11px; color: var(--muted); letter-spacing: 2px; text-transform: uppercase; margin-top: 2px; }
  .macro-divider { position: absolute; right: 0; top: 10%; bottom: 10%; width: 1px; background: var(--border); }

  .section-title { font-family: 'Bebas Neue', sans-serif; font-size: 22px; letter-spacing: 3px; color: var(--muted); text-transform: uppercase; margin-bottom: 12px; display: flex; align-items: center; gap: 10px; }
  .section-title::after { content: ''; flex: 1; height: 1px; background: var(--border); }

  .day-card { background: var(--card); border: 1px solid var(--border); margin-bottom: 12px; overflow: hidden; animation: fadeUp 0.4s ease both; }
  @keyframes fadeUp { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: translateY(0); } }
  .day-card:nth-child(1) { animation-delay: 0.05s; }
  .day-card:nth-child(2) { animation-delay: 0.1s; }
  .day-card:nth-child(3) { animation-delay: 0.15s; }
  .day-card:nth-child(4) { animation-delay: 0.2s; }
  .day-card:nth-child(5) { animation-delay: 0.25s; }
  .day-card:nth-child(6) { animation-delay: 0.3s; }
  .day-card:nth-child(7) { animation-delay: 0.35s; }

  .day-header { display: flex; align-items: center; justify-content: space-between; padding: 12px 16px; background: var(--card2); border-bottom: 1px solid var(--border); cursor: pointer; user-select: none; }
  .day-header:hover { background: #1e1e1e; }
  .day-left { display: flex; align-items: center; gap: 12px; }
  .day-num { font-family: 'Bebas Neue', sans-serif; font-size: 36px; line-height: 1; color: var(--border); min-width: 32px; }
  .day-name { font-family: 'Bebas Neue', sans-serif; font-size: 20px; letter-spacing: 2px; line-height: 1; }
  .day-focus { font-size: 11px; color: var(--muted); letter-spacing: 1px; margin-top: 2px; }
  .day-badges { display: flex; gap: 6px; align-items: center; }
  .badge { font-size: 10px; font-weight: 700; letter-spacing: 1px; padding: 3px 8px; text-transform: uppercase; }
  .badge-green { background: rgba(107,203,119,0.15); color: #6bcb77; border: 1px solid #6bcb77; }
  .badge-orange { background: rgba(255,107,53,0.15); color: var(--accent2); border: 1px solid var(--accent2); }
  .badge-yellow { background: rgba(232,255,71,0.15); color: var(--accent); border: 1px solid var(--accent); }
  .badge-gray { background: rgba(136,136,136,0.1); color: var(--muted); border: 1px solid var(--border); }
  .chevron { color: var(--muted); font-size: 16px; transition: transform 0.2s; }
  .day-card.open .chevron { transform: rotate(180deg); }

  .day-body { display: none; padding: 16px; }
  .day-card.open .day-body { display: block; }

  .section-label { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: var(--accent); font-weight: 700; margin-bottom: 8px; margin-top: 14px; }
  .section-label:first-child { margin-top: 0; }

  .ex-table { width: 100%; border-collapse: collapse; }
  .ex-table tr { border-bottom: 1px solid var(--border); }
  .ex-table tr:last-child { border-bottom: none; }
  .ex-table td { padding: 7px 4px; font-size: 13px; vertical-align: middle; }
  .ex-table td:first-child { color: var(--text); padding-left: 0; }
  .ex-table td:last-child { text-align: right; color: var(--accent); font-weight: 700; font-size: 12px; white-space: nowrap; padding-right: 0; }

  .cardio-box { background: rgba(255,107,53,0.08); border: 1px solid rgba(255,107,53,0.3); padding: 10px 14px; display: flex; justify-content: space-between; align-items: center; }
  .cardio-name { font-size: 13px; font-weight: 600; }
  .cardio-detail { font-size: 11px; color: var(--muted); margin-top: 2px; }
  .cardio-time { font-family: 'Bebas Neue', sans-serif; font-size: 28px; color: var(--accent2); line-height: 1; }
  .cardio-unit { font-size: 10px; color: var(--muted); text-align: right; }

  /* FOOD ITEM WITH MACROS */
  .food-grid { display: flex; flex-direction: column; gap: 6px; }
  .food-item { padding: 8px 10px; background: rgba(255,255,255,0.03); border-left: 2px solid var(--border); }
  .food-item.meal-main { border-left-color: var(--accent); }
  .food-item.meal-snack { border-left-color: var(--accent2); }
  .food-top { display: flex; justify-content: space-between; align-items: flex-start; }
  .food-meal { font-size: 10px; color: var(--muted); letter-spacing: 1px; text-transform: uppercase; }
  .food-name { font-size: 13px; margin-top: 2px; }
  .food-kcal { font-family: 'Bebas Neue', sans-serif; font-size: 20px; color: var(--muted); white-space: nowrap; margin-left: 8px; }
  .food-macros { display: flex; gap: 10px; margin-top: 6px; }
  .food-macro { font-size: 10px; color: var(--muted); }
  .food-macro b { font-size: 12px; font-weight: 700; }
  .food-macro.p b { color: #ff6b6b; }
  .food-macro.c b { color: #ffd93d; }
  .food-macro.f b { color: #6bcb77; }

  /* DAY TOTAL BAR */
  .day-total { display: grid; grid-template-columns: repeat(4,1fr); background: rgba(232,255,71,0.05); border: 1px solid rgba(232,255,71,0.2); margin-top: 10px; }
  .day-total-item { padding: 8px 6px; text-align: center; border-right: 1px solid rgba(232,255,71,0.1); }
  .day-total-item:last-child { border-right: none; }
  .dt-val { font-family: 'Bebas Neue', sans-serif; font-size: 18px; line-height: 1; }
  .dt-val.kcal { color: var(--accent); }
  .dt-val.pro { color: #ff6b6b; }
  .dt-val.carb { color: #ffd93d; }
  .dt-val.fat { color: #6bcb77; }
  .dt-label { font-size: 9px; color: var(--muted); text-transform: uppercase; letter-spacing: 1px; margin-top: 2px; }

  .rest-box { text-align: center; padding: 24px; color: var(--muted); }
  .rest-icon { font-size: 32px; margin-bottom: 8px; }
  .rest-text { font-size: 13px; }

  .tips-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 28px; }
  .tip-box { background: var(--card); border: 1px solid var(--border); padding: 14px; }
  .tip-icon { font-size: 20px; margin-bottom: 6px; }
  .tip-title { font-size: 12px; font-weight: 700; color: var(--accent); letter-spacing: 1px; margin-bottom: 4px; }
  .tip-text { font-size: 12px; color: var(--muted); line-height: 1.6; }

  .football-card { background: linear-gradient(135deg, #0a2a0a, #0f1f0f); border: 1px solid #2a4a2a; padding: 16px; text-align: center; }
  .football-card .big { font-family: 'Bebas Neue', sans-serif; font-size: 36px; color: #6bcb77; letter-spacing: 2px; }
  .football-card .sub { font-size: 12px; color: var(--muted); margin-top: 4px; }
</style>
</head>
<body>

<div class="header">
  <div class="header-tag">Personal Training Program</div>
  <h1>WEEKLY<br><span>PLAN</span></h1>
  <div class="header-sub">105kg → 80kg &nbsp;·&nbsp; เป้าหมาย Body Fat 15% &nbsp;·&nbsp; อายุ 20 ปี</div>
</div>

<div class="stats-bar">
  <div class="stat-box"><div class="stat-val">1,900</div><div class="stat-label">kcal/วัน</div></div>
  <div class="stat-box"><div class="stat-val">150g</div><div class="stat-label">โปรตีน</div></div>
  <div class="stat-box"><div class="stat-val">6</div><div class="stat-label">วันเทรน</div></div>
  <div class="stat-box"><div class="stat-val">25kg</div><div class="stat-label">เป้าลด</div></div>
</div>

<!-- DAILY NUTRITION GUIDE -->
<div class="daily-nutrition">
  <div class="daily-nutrition-header">
    <span>🎯 เป้าสารอาหารรายวัน</span>
    <small>วันเทรนปกติ</small>
  </div>
  <div class="nutrition-total-grid">
    <div class="nutrition-total-item"><div class="nt-val kcal">1,900</div><div class="nt-label">kcal</div></div>
    <div class="nutrition-total-item"><div class="nt-val pro">150g</div><div class="nt-label">โปรตีน</div></div>
    <div class="nutrition-total-item"><div class="nt-val carb">210g</div><div class="nt-label">คาร์บ</div></div>
    <div class="nutrition-total-item"><div class="nt-val fat">55g</div><div class="nt-label">ไขมัน</div></div>
  </div>
  <div class="meal-nutrition-list">
    <div class="meal-nutrition-row">
      <div><div class="mn-meal">🌅 เช้า</div><div class="mn-name">ไข่ 2 ฟอง + ข้าวสวย 1 ทัพพี + ผัก</div></div>
      <div class="mn-macros">
        <div class="mn-macro p"><span>22g</span>โปรตีน</div>
        <div class="mn-macro c"><span>35g</span>คาร์บ</div>
        <div class="mn-macro f"><span>12g</span>ไขมัน</div>
        <div class="mn-macro k"><span>450</span>kcal</div>
      </div>
    </div>
    <div class="meal-nutrition-row">
      <div><div class="mn-meal">⚡ ก่อนเทรน</div><div class="mn-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div>
      <div class="mn-macros">
        <div class="mn-macro p"><span>14g</span>โปรตีน</div>
        <div class="mn-macro c"><span>28g</span>คาร์บ</div>
        <div class="mn-macro f"><span>10g</span>ไขมัน</div>
        <div class="mn-macro k"><span>200</span>kcal</div>
      </div>
    </div>
    <div class="meal-nutrition-row">
      <div><div class="mn-meal">☀️ กลางวัน</div><div class="mn-name">อกไก่ 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div>
      <div class="mn-macros">
        <div class="mn-macro p"><span>50g</span>โปรตีน</div>
        <div class="mn-macro c"><span>55g</span>คาร์บ</div>
        <div class="mn-macro f"><span>8g</span>ไขมัน</div>
        <div class="mn-macro k"><span>550</span>kcal</div>
      </div>
    </div>
    <div class="meal-nutrition-row">
      <div><div class="mn-meal">🥤 หลังเทรน</div><div class="mn-name">นมไขมันต่ำ 1 แก้ว</div></div>
      <div class="mn-macros">
        <div class="mn-macro p"><span>8g</span>โปรตีน</div>
        <div class="mn-macro c"><span>12g</span>คาร์บ</div>
        <div class="mn-macro f"><span>3g</span>ไขมัน</div>
        <div class="mn-macro k"><span>150</span>kcal</div>
      </div>
    </div>
    <div class="meal-nutrition-row">
      <div><div class="mn-meal">🌙 เย็น</div><div class="mn-name">อกไก่ 150g + ข้าวสวย 1 ทัพพี + แกงจืด</div></div>
      <div class="mn-macros">
        <div class="mn-macro p"><span>40g</span>โปรตีน</div>
        <div class="mn-macro c"><span>50g</span>คาร์บ</div>
        <div class="mn-macro f"><span>8g</span>ไขมัน</div>
        <div class="mn-macro k"><span>550</span>kcal</div>
      </div>
    </div>
  </div>
</div>

<div class="section-title">โปรแกรมรายวัน</div>

<!-- MACRO helper -->
<!-- each food-item macro: p=โปรตีน c=คาร์บ f=ไขมัน -->

<!-- DAY 1 - จันทร์ อก + เดินเร็ว -->
<div class="day-card open" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">01</div>
      <div class="day-info">
        <div class="day-name">วันจันทร์</div>
        <div class="day-focus">อก (Chest) + เดินเร็ว</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-yellow">เวท</span>
      <span class="badge badge-green">Cardio</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="section-label">💪 เวทเทรนนิ่ง — อก</div>
    <table class="ex-table">
      <tr><td>Dumbbell Flat Press</td><td>4 × 10–12</td></tr>
      <tr><td>Dumbbell Incline Press</td><td>3 × 10–12</td></tr>
      <tr><td>Dumbbell Fly</td><td>3 × 12–15</td></tr>
      <tr><td>Push Up (ปิดท้าย)</td><td>2 × ล้มเหลว</td></tr>
    </table>
    <div class="section-label">🚶 Cardio — เดินเร็ว</div>
    <div class="cardio-box">
      <div>
        <div class="cardio-name">เดินเร็ว</div>
        <div class="cardio-detail">ก้าวเร็ว แกว่งแขน · รอบหมู่บ้าน หรือวิ่งอยู่กับที่</div>
      </div>
      <div><div class="cardio-time">50</div><div class="cardio-unit">นาที</div></div>
    </div>
    <div class="section-label">🍽️ อาหารวันนี้</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่คน 2 ฟอง + ข้าวสวย 1 ทัพพี + ผักต้ม</div></div><div class="food-kcal">450</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>35g</b></span><span class="food-macro f">ไขมัน <b>12g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">⚡ ก่อนเทรน</div><div class="food-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">200</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>28g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ย่าง 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>55g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">🥤 หลังเทรน</div><div class="food-name">นมไขมันต่ำ 1 แก้ว</div></div><div class="food-kcal">150</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>8g</b></span><span class="food-macro c">คาร์บ <b>12g</b></span><span class="food-macro f">ไขมัน <b>3g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่นึ่ง 150g + ข้าวสวย 1 ทัพพี + แกงจืด</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>40g</b></span><span class="food-macro c">คาร์บ <b>50g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,900</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">134g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">180g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">41g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<!-- DAY 2 - อังคาร หลัง + เดินเร็ว -->
<div class="day-card" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">02</div>
      <div class="day-info">
        <div class="day-name">วันอังคาร</div>
        <div class="day-focus">หลัง (Back) + เดินเร็ว</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-yellow">เวท</span>
      <span class="badge badge-green">Cardio</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="section-label">💪 เวทเทรนนิ่ง — หลัง</div>
    <table class="ex-table">
      <tr><td>Dumbbell Bent Over Row</td><td>4 × 10–12</td></tr>
      <tr><td>Single Arm Row</td><td>3 × 10–12</td></tr>
      <tr><td>Dumbbell Deadlift</td><td>3 × 10</td></tr>
      <tr><td>Dumbbell Pullover</td><td>3 × 12</td></tr>
    </table>
    <div class="section-label">🚶 Cardio — เดินเร็ว</div>
    <div class="cardio-box">
      <div>
        <div class="cardio-name">เดินเร็ว</div>
        <div class="cardio-detail">ก้าวเร็ว แกว่งแขน · รอบหมู่บ้าน หรือวิ่งอยู่กับที่</div>
      </div>
      <div><div class="cardio-time">50</div><div class="cardio-unit">นาที</div></div>
    </div>
    <div class="section-label">🍽️ อาหารวันนี้</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่ดาว 2 ฟอง + ข้าวสวย 1 ทัพพี + ผักต้ม</div></div><div class="food-kcal">450</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>35g</b></span><span class="food-macro f">ไขมัน <b>12g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">⚡ ก่อนเทรน</div><div class="food-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">200</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>28g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ต้ม 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>55g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">🥤 หลังเทรน</div><div class="food-name">นมไขมันต่ำ 1 แก้ว</div></div><div class="food-kcal">150</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>8g</b></span><span class="food-macro c">คาร์บ <b>12g</b></span><span class="food-macro f">ไขมัน <b>3g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่ย่าง 150g + ข้าวสวย 1 ทัพพี + ต้มจืด</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>40g</b></span><span class="food-macro c">คาร์บ <b>50g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,900</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">134g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">180g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">41g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<!-- DAY 3 - พุธ ขา + เดินเบา -->
<div class="day-card" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">03</div>
      <div class="day-info">
        <div class="day-name">วันพุธ</div>
        <div class="day-focus">ขา (Legs) + เดินเบา</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-yellow">เวท</span>
      <span class="badge badge-green">Cardio</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="section-label">💪 เวทเทรนนิ่ง — ขา</div>
    <table class="ex-table">
      <tr><td>Dumbbell Squat</td><td>4 × 12</td></tr>
      <tr><td>Dumbbell Romanian Deadlift</td><td>4 × 10–12</td></tr>
      <tr><td>Dumbbell Lunge</td><td>3 × 12 ข้างละ</td></tr>
      <tr><td>Dumbbell Sumo Squat</td><td>3 × 15</td></tr>
      <tr><td>Calf Raise (ถือดัมเบล)</td><td>3 × 20</td></tr>
    </table>
    <div class="section-label">🚶 Cardio — เดินเบา</div>
    <div class="cardio-box">
      <div>
        <div class="cardio-name">เดินเบา (ขาล้าแล้ว)</div>
        <div class="cardio-detail">เดินช้าๆ ฟื้นฟูกล้ามเนื้อขา · อย่าวิ่ง</div>
      </div>
      <div><div class="cardio-time">30</div><div class="cardio-unit">นาที</div></div>
    </div>
    <div class="section-label">🍽️ อาหารวันนี้</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่คน 2 ฟอง + ข้าวสวย 1 ทัพพี + ผักต้ม</div></div><div class="food-kcal">450</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>35g</b></span><span class="food-macro f">ไขมัน <b>12g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">⚡ ก่อนเทรน</div><div class="food-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">200</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>28g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ย่าง 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>55g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">🥤 หลังเทรน</div><div class="food-name">นมไขมันต่ำ 1 แก้ว</div></div><div class="food-kcal">150</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>8g</b></span><span class="food-macro c">คาร์บ <b>12g</b></span><span class="food-macro f">ไขมัน <b>3g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่นึ่ง 150g + ข้าวสวย 1 ทัพพี + แกงจืด</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>40g</b></span><span class="food-macro c">คาร์บ <b>50g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,900</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">134g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">180g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">41g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<!-- DAY 4 - พฤหัส ไหล่ + เดินเร็ว -->
<div class="day-card" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">04</div>
      <div class="day-info">
        <div class="day-name">วันพฤหัส</div>
        <div class="day-focus">ไหล่ (Shoulder) + เดินเร็ว</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-yellow">เวท</span>
      <span class="badge badge-green">Cardio</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="section-label">💪 เวทเทรนนิ่ง — ไหล่</div>
    <table class="ex-table">
      <tr><td>Dumbbell Overhead Press</td><td>4 × 10–12</td></tr>
      <tr><td>Dumbbell Lateral Raise</td><td>4 × 12–15</td></tr>
      <tr><td>Dumbbell Front Raise</td><td>3 × 12</td></tr>
      <tr><td>Dumbbell Rear Delt Fly</td><td>3 × 15</td></tr>
    </table>
    <div class="section-label">🚶 Cardio — เดินเร็ว</div>
    <div class="cardio-box">
      <div>
        <div class="cardio-name">เดินเร็ว</div>
        <div class="cardio-detail">ก้าวเร็ว แกว่งแขน · รอบหมู่บ้าน หรือวิ่งอยู่กับที่</div>
      </div>
      <div><div class="cardio-time">50</div><div class="cardio-unit">นาที</div></div>
    </div>
    <div class="section-label">🍽️ อาหารวันนี้</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่ดาว 2 ฟอง + ข้าวสวย 1 ทัพพี + ผักต้ม</div></div><div class="food-kcal">450</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>35g</b></span><span class="food-macro f">ไขมัน <b>12g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">⚡ ก่อนเทรน</div><div class="food-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">200</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>28g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ต้ม 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>55g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">🥤 หลังเทรน</div><div class="food-name">นมไขมันต่ำ 1 แก้ว</div></div><div class="food-kcal">150</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>8g</b></span><span class="food-macro c">คาร์บ <b>12g</b></span><span class="food-macro f">ไขมัน <b>3g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่ย่าง 150g + ข้าวสวย 1 ทัพพี + ต้มยำ (ไม่มันมาก)</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>40g</b></span><span class="food-macro c">คาร์บ <b>50g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,900</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">134g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">180g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">41g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<!-- DAY 5 - ศุกร์ แขน + เดินเร็ว -->
<div class="day-card" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">05</div>
      <div class="day-info">
        <div class="day-name">วันศุกร์</div>
        <div class="day-focus">แขน (Bicep + Tricep) + เดินเร็ว</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-yellow">เวท</span>
      <span class="badge badge-green">Cardio</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="section-label">💪 เวทเทรนนิ่ง — แขน</div>
    <table class="ex-table">
      <tr><td>Dumbbell Bicep Curl</td><td>4 × 12</td></tr>
      <tr><td>Hammer Curl</td><td>3 × 12</td></tr>
      <tr><td>Concentration Curl</td><td>3 × 10 ข้างละ</td></tr>
      <tr><td>Tricep Kickback</td><td>4 × 12</td></tr>
      <tr><td>Overhead Tricep Extension</td><td>3 × 12</td></tr>
      <tr><td>Dumbbell Skull Crusher</td><td>3 × 10</td></tr>
    </table>
    <div class="section-label">🚶 Cardio — เดินเร็ว</div>
    <div class="cardio-box">
      <div>
        <div class="cardio-name">เดินเร็ว</div>
        <div class="cardio-detail">ขายังสด · วันนี้ cardio นานสุด</div>
      </div>
      <div><div class="cardio-time">50</div><div class="cardio-unit">นาที</div></div>
    </div>
    <div class="section-label">🍽️ อาหารวันนี้</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่คน 2 ฟอง + ข้าวสวย 1 ทัพพี + ผักต้ม</div></div><div class="food-kcal">450</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>35g</b></span><span class="food-macro f">ไขมัน <b>12g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">⚡ ก่อนเทรน</div><div class="food-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">200</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>28g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ย่าง 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>55g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">🥤 หลังเทรน</div><div class="food-name">นมไขมันต่ำ 1 แก้ว</div></div><div class="food-kcal">150</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>8g</b></span><span class="food-macro c">คาร์บ <b>12g</b></span><span class="food-macro f">ไขมัน <b>3g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่นึ่ง 150g + ข้าวสวย 1 ทัพพี + แกงจืด</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>40g</b></span><span class="food-macro c">คาร์บ <b>50g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,900</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">134g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">180g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">41g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<!-- DAY 6 - เสาร์ พัก -->
<div class="day-card" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">06</div>
      <div class="day-info">
        <div class="day-name">วันเสาร์</div>
        <div class="day-focus">พัก + ยืดเหยียด</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-gray">Rest</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="rest-box">
      <div class="rest-icon">😴</div>
      <div class="rest-text">วันพักผ่อน — กล้ามเนื้อโตตอนพัก ไม่ใช่ตอนเทรน<br><br>ยืดเหยียด 15 นาที · นอนหลับ 7–8 ชั่วโมง · ดื่มน้ำเยอะๆ</div>
    </div>
    <div class="section-label">🍽️ อาหารวันพัก — ลดคาร์บนิดนึง</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่ต้ม 2 ฟอง + ข้าวสวย 1 ทัพพี + ผัก</div></div><div class="food-kcal">400</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>35g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ย่าง 200g + ข้าวสวย 1 ทัพพี + ผัก</div></div><div class="food-kcal">500</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>40g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">🍎 ว่าง</div><div class="food-name">กล้วย 1 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">200</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>28g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่นึ่ง 150g + ผักต้ม + ซุปใส</div></div><div class="food-kcal">400</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>38g</b></span><span class="food-macro c">คาร์บ <b>15g</b></span><span class="food-macro f">ไขมัน <b>6g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,500</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">124g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">118g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">34g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<!-- DAY 7 - อาทิตย์ ฟุตบอล -->
<div class="day-card" onclick="toggleDay(this)">
  <div class="day-header">
    <div class="day-left">
      <div class="day-num">07</div>
      <div class="day-info">
        <div class="day-name">วันอาทิตย์</div>
        <div class="day-focus">⚽ ฟุตบอล</div>
      </div>
    </div>
    <div class="day-badges">
      <span class="badge badge-green">Active</span>
      <span class="chevron">▼</span>
    </div>
  </div>
  <div class="day-body">
    <div class="football-card">
      <div class="big">⚽ FOOTBALL DAY</div>
      <div class="sub">นับเป็น Cardio สูง ~500–700 kcal · ไม่ต้องเพิ่ม cardio</div>
    </div>
    <div class="section-label" style="margin-top:14px">🍽️ อาหารวันนี้ — เพิ่มคาร์บนิดนึง</div>
    <div class="food-grid">
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌅 เช้า</div><div class="food-name">ไข่คน 2 ฟอง + ข้าวสวย 1.5 ทัพพี + ผักต้ม</div></div><div class="food-kcal">500</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>22g</b></span><span class="food-macro c">คาร์บ <b>52g</b></span><span class="food-macro f">ไขมัน <b>12g</b></span></div>
      </div>
      <div class="food-item meal-snack">
        <div class="food-top"><div><div class="food-meal">⚡ ก่อนเตะ</div><div class="food-name">กล้วย 2 ลูก + ไข่ต้ม 2 ฟอง</div></div><div class="food-kcal">260</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>14g</b></span><span class="food-macro c">คาร์บ <b>42g</b></span><span class="food-macro f">ไขมัน <b>10g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">☀️ กลางวัน</div><div class="food-name">อกไก่ 200g + ข้าวสวย 1.5 ทัพพี + ผัก</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>50g</b></span><span class="food-macro c">คาร์บ <b>55g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
      <div class="food-item meal-main">
        <div class="food-top"><div><div class="food-meal">🌙 เย็น</div><div class="food-name">อกไก่นึ่ง 150g + ข้าวสวย 1 ทัพพี + แกงจืด</div></div><div class="food-kcal">550</div></div>
        <div class="food-macros"><span class="food-macro p">โปรตีน <b>40g</b></span><span class="food-macro c">คาร์บ <b>50g</b></span><span class="food-macro f">ไขมัน <b>8g</b></span></div>
      </div>
    </div>
    <div class="day-total">
      <div class="day-total-item"><div class="dt-val kcal">1,860</div><div class="dt-label">kcal รวม</div></div>
      <div class="day-total-item"><div class="dt-val pro">126g</div><div class="dt-label">โปรตีน</div></div>
      <div class="day-total-item"><div class="dt-val carb">199g</div><div class="dt-label">คาร์บ</div></div>
      <div class="day-total-item"><div class="dt-val fat">38g</div><div class="dt-label">ไขมัน</div></div>
    </div>
  </div>
</div>

<div class="tips-grid">
  <div class="tip-box"><div class="tip-icon">💧</div><div class="tip-title">น้ำ</div><div class="tip-text">3–3.5 ลิตร/วัน วันฟุตบอลเพิ่มเป็น 4 ลิตร</div></div>
  <div class="tip-box"><div class="tip-icon">😴</div><div class="tip-title">นอนหลับ</div><div class="tip-text">7–8 ชั่วโมง/คืน สำคัญพอๆ กับการเทรน</div></div>
  <div class="tip-box"><div class="tip-icon">📈</div><div class="tip-title">Progressive Overload</div><div class="tip-text">เพิ่มน้ำหนักทุก 1–2 สัปดาห์เมื่อทำครบ rep ได้สบาย</div></div>
  <div class="tip-box"><div class="tip-icon">🚫</div><div class="tip-title">หลีกเลี่ยง</div><div class="tip-text">น้ำหวาน ของทอด ชาไข่มุก กะทิเข้มข้น</div></div>
</div>

<script>
  function toggleDay(card) { card.classList.toggle('open'); }
</script>
</body>
</html>
HTMLEOF
echo "Done"