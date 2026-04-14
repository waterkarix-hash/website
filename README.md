# website
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>מד הנואשות</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #fafafa; min-height: 100vh; display: flex; align-items: flex-start; justify-content: center; padding: 2rem 1rem; }
.quiz-wrap { max-width: 520px; width: 100%; background: #fff; border-radius: 16px; border: 1px solid #e5e5e5; padding: 2rem 1.5rem; }
.progress-bar-bg { height: 6px; background: #f0f0f0; border-radius: 99px; margin-bottom: 2rem; }
.progress-bar-fill { height: 6px; border-radius: 99px; background: #D4537E; transition: width 0.4s ease; }
.q-num { font-size: 12px; color: #888; margin-bottom: 8px; letter-spacing: 0.05em; text-transform: uppercase; }
.q-text { font-size: 20px; font-weight: 500; color: #111; line-height: 1.4; margin-bottom: 1.5rem; }
.options { display: flex; flex-direction: column; gap: 10px; }
.opt-btn { background: #fff; border: 1px solid #ddd; border-radius: 12px; padding: 14px 18px; text-align: right; font-size: 15px; color: #111; cursor: pointer; transition: border-color 0.2s, background 0.2s; line-height: 1.4; font-family: Arial, sans-serif; }
.opt-btn:hover { border-color: #D4537E; background: #fdf5f8; }
.opt-btn.selected { border: 2px solid #D4537E; background: #FBEAF0; color: #72243E; }
.nav { display: flex; justify-content: space-between; align-items: center; margin-top: 1.5rem; }
.next-btn { background: #D4537E; color: white; border: none; border-radius: 8px; padding: 12px 28px; font-size: 15px; font-weight: 500; cursor: pointer; opacity: 0; pointer-events: none; transition: opacity 0.2s; font-family: Arial, sans-serif; }
.next-btn.visible { opacity: 1; pointer-events: all; }
.result-wrap { text-align: center; padding: 1rem 0; }
.meter-wrap { margin: 1.5rem 0; }
.meter-bg { height: 20px; background: #f0f0f0; border-radius: 99px; overflow: hidden; }
.meter-fill { height: 20px; border-radius: 99px; transition: width 1s ease; }
.score-label { font-size: 13px; color: #888; margin-top: 6px; display: flex; justify-content: space-between; }
.result-badge { display: inline-block; padding: 8px 24px; border-radius: 99px; font-size: 14px; font-weight: 500; margin: 1rem 0; }
.result-title { font-size: 26px; font-weight: 500; color: #111; margin-bottom: 0.5rem; }
.result-desc { font-size: 15px; color: #666; line-height: 1.6; margin-bottom: 1.5rem; max-width: 380px; margin-left: auto; margin-right: auto; }
.restart-btn { background: transparent; border: 1px solid #ddd; border-radius: 8px; padding: 10px 24px; font-size: 14px; color: #666; cursor: pointer; font-family: Arial, sans-serif; }
.emoji-big { font-size: 52px; margin-bottom: 1rem; display: block; }
.share-line { font-size: 13px; color: #888; margin-top: 1rem; }
.hint-text { font-size: 13px; color: #888; }
</style>
</head>
<body>
<div class="quiz-wrap" id="app">
  <div id="quiz-view">
    <div class="progress-bar-bg"><div class="progress-bar-fill" id="prog" style="width:0%"></div></div>
    <div class="q-num" id="q-num">שאלה 1 מתוך 7</div>
    <div class="q-text" id="q-text"></div>
    <div class="options" id="opts"></div>
    <div class="nav">
      <div class="hint-text" id="hint">בחר תשובה כדי להמשיך</div>
      <button class="next-btn" id="next-btn">הבא &larr;</button>
    </div>
  </div>
  <div id="result-view" style="display:none"></div>
</div>

<script>
const questions = [
  {
    text: "היא לא ענתה על הודעה שלך כבר 6 שעות. מה אתה עושה?",
    opts: [
      { text: "שולח עוד הודעה — 'הכל בסדר?' 🥺", score: 3 },
      { text: "שולח 'ראיתי שקראת' + 3 נקודות", score: 4 },
      { text: "ממשיך ביום שלי — היא תענה כשתרצה", score: 0 },
      { text: "עולה לסטורי רק כדי שתראה אותך", score: 5 }
    ]
  },
  {
    text: "יצאתם לאכול ביחד — מגיע החשבון. מה קורה?",
    opts: [
      { text: "אני משלם הכל — ובכלל לא מצפה שתחזיר", score: 3 },
      { text: "חצי חצי, זה הוגן לשנינו", score: 0 },
      { text: "אני מציע לשלם, אם היא מתנגדת — חצי חצי", score: 1 },
      { text: "אני משלם ואז מקווה שהיא תזכור לי את זה", score: 4 }
    ]
  },
  {
    text: "היא ביטלה תוכניות ברגע האחרון. כבר פעם שלישית החודש.",
    opts: [
      { text: "בסדר גמור! בטח היה לה משהו חשוב 🙏", score: 5 },
      { text: "מדבר איתה על זה בשלווה", score: 0 },
      { text: "קצת עצוב אבל מנסה להבין", score: 1 },
      { text: "מבטל תוכניות שלי רק כדי להיות פנוי אם תחזור בה", score: 4 }
    ]
  },
  {
    text: "חבר שלך אומר לך 'היא לא שווה את הזמן שלך.' אתה:",
    opts: [
      { text: "מתנגד בחריפות — אתה לא מכיר אותה!", score: 3 },
      { text: "שוקל את מה שאמר ברצינות", score: 0 },
      { text: "מקשיב אבל מחליט בעצמך", score: 1 },
      { text: "מפסיק לדבר איתו כדי לא לשמוע את זה", score: 5 }
    ]
  },
  {
    text: "היא העלתה סטורי עם חבר'ה — בלעדיך. אתה:",
    opts: [
      { text: "לוחץ לייק מיד — כדי שתראה", score: 4 },
      { text: "שולח 'מי זה הבחור עם הכוס?'", score: 5 },
      { text: "לא מתייחס, עם החיים שלה", score: 0 },
      { text: "קצת מקנא אבל לא אומר כלום", score: 1 }
    ]
  },
  {
    text: "היא אמרה 'בוא נישאר חברים'. אתה:",
    opts: [
      { text: "מסכים ומקווה שזה ישתנה — נשאר קרוב", score: 5 },
      { text: "לוקח ריחוק — צריך זמן לעצמך", score: 0 },
      { text: "אומר שזה קשה לך ומסביר את עצמך", score: 1 },
      { text: "ממשיך להיות הגבר הכי נחמד שהיא מכירה", score: 4 }
    ]
  },
  {
    text: "מה הדבר שהכי מניע אותך בחיים?",
    opts: [
      { text: "שהיא תאהב אותי", score: 5 },
      { text: "להיות הגרסה הכי טובה של עצמי", score: 0 },
      { text: "משפחה, חברים, עבודה — והיא חלק מזה", score: 1 },
      { text: "תלוי ביום... לפעמים היא, לפעמים אני", score: 3 }
    ]
  }
];

const results = [
  {
    min: 0, max: 5,
    emoji: "🏆",
    badge: "בעל ערך עצמי", badgeBg: "#E1F5EE", badgeText: "#085041",
    title: "לא נואש בכלל",
    desc: "אתה מבין שהערך שלך לא תלוי באישור של אף אחד. נשאר עצמאי, נשאר מעניין — בדיוק ככה שומרים על כבוד עצמי אמיתי.",
    meterColor: "#1D9E75", meterPct: 8
  },
  {
    min: 6, max: 12,
    emoji: "😎",
    badge: "בדרך הנכונה", badgeBg: "#E6F1FB", badgeText: "#0C447C",
    title: "כמעט בקצה הנכון",
    desc: "רוב הזמן אתה עם עצמך — אבל יש כמה רגעים שאתה 'מישמש'. שים לב לדפוסים האלה, הם הסימן הראשון.",
    meterColor: "#378ADD", meterPct: 30
  },
  {
    min: 13, max: 20,
    emoji: "😬",
    badge: "מתחיל להריח", badgeBg: "#FAEEDA", badgeText: "#633806",
    title: "נואש-ביניים",
    desc: "יש לך ערך עצמי — אבל לפעמים הפחד מדחייה גובר. אתה עושה דברים שאתה יודע שלא אמורים לעשות. הגיע הזמן לדיאגנוז.",
    meterColor: "#EF9F27", meterPct: 58
  },
  {
    min: 21, max: 35,
    emoji: "🚨",
    badge: "מצב חירום", badgeBg: "#FBEAF0", badgeText: "#72243E",
    title: "נואש קלאסי",
    desc: "אתה שם אותה לפני עצמך, לפני החברים שלך, לפני הזמן שלך. כשמישהו רואה עד כמה אתה מוכן — זה דוחה, לא מושך. הגיע הזמן לעצור.",
    meterColor: "#D4537E", meterPct: 88
  }
];

let current = 0, scores = [], selected = null;

function getResult(total) {
  return results.find(r => total >= r.min && total <= r.max) || results[3];
}

function render() {
  const q = questions[current];
  document.getElementById('q-num').textContent = `שאלה ${current + 1} מתוך ${questions.length}`;
  document.getElementById('q-text').textContent = q.text;
  document.getElementById('prog').style.width = `${(current / questions.length) * 100}%`;
  selected = null;
  document.getElementById('next-btn').classList.remove('visible');
  document.getElementById('hint').textContent = 'בחר תשובה כדי להמשיך';
  const opts = document.getElementById('opts');
  opts.innerHTML = '';
  q.opts.forEach((o, i) => {
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    btn.textContent = o.text;
    btn.onclick = () => {
      document.querySelectorAll('.opt-btn').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      selected = i;
      document.getElementById('next-btn').classList.add('visible');
      document.getElementById('hint').textContent = '';
    };
    opts.appendChild(btn);
  });
}

document.getElementById('next-btn').onclick = () => {
  if (selected === null) return;
  scores.push(questions[current].opts[selected].score);
  current++;
  if (current >= questions.length) showResult();
  else render();
};

function showResult() {
  const total = scores.reduce((a, b) => a + b, 0);
  const r = getResult(total);
  document.getElementById('quiz-view').style.display = 'none';
  const rv = document.getElementById('result-view');
  rv.style.display = 'block';
  rv.innerHTML = `
    <div class="result-wrap">
      <span class="emoji-big">${r.emoji}</span>
      <div class="result-badge" style="background:${r.badgeBg};color:${r.badgeText}">${r.badge}</div>
      <div class="result-title">${r.title}</div>
      <div class="result-desc">${r.desc}</div>
      <div class="meter-wrap">
        <div style="display:flex;justify-content:space-between;font-size:13px;color:#888;margin-bottom:6px">
          <span>בעל ערך</span><span>נואש</span>
        </div>
        <div class="meter-bg"><div class="meter-fill" id="mfill" style="width:0%;background:${r.meterColor}"></div></div>
        <div class="score-label"><span>ציון: ${total} מתוך 35</span></div>
      </div>
      <div class="share-line">שתף חבר שצריך לשמוע את זה 👇</div>
      <br>
      <button class="restart-btn" onclick="restart()">עשה שוב &rarr;</button>
    </div>
  `;
  setTimeout(() => {
    const fill = document.getElementById('mfill');
    if (fill) fill.style.width = r.meterPct + '%';
  }, 100);
}

function restart() {
  current = 0; scores = []; selected = null;
  document.getElementById('quiz-view').style.display = 'block';
  document.getElementById('result-view').style.display = 'none';
  document.getElementById('result-view').innerHTML = '';
  render();
}

render();
</script>
</body>
</html>
