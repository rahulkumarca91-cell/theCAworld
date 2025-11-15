theCAworld

CA students notes, MCQs, and blogs

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="utf-8" />

<meta name="viewport" content="width=device-width, initial-scale=1" />

<title>theCAworld - CA Students Platform</title>

<link rel="stylesheet" href="style.css" />

</head>

<body>



<header class="topbar">

  <div class="brand">

    <h1>theCAworld</h1>

    <p>Notes • MCQs • ICAI Updates</p>

  </div>

  <nav class="nav">

    <a href="#notes">Notes</a>

    <a href="#mcq">MCQs</a>

    <a href="#updates">ICAI</a>

    <a href="#contact">Contact</a>

  </nav>

  <div>

    <label style="color:#fff;font-size:13px">Dark</label>

    <input id="themeToggle" type="checkbox" />

  </div>

</header>



<main class="container">

  <section class="hero">

    <div class="hero-left">

      <h2>Welcome CA Aspirants — theCAworld</h2>

      <p class="muted">High-quality notes, daily MCQs, RTP/MTP, and strategies for CA Foundation, Inter \& Final.</p>

      <div class="cta"><a class="btn" href="#notes">Start Learning</a></div>

      <div style="margin-top:12px">

        <div class="badge">Next Exam Countdown</div>

        <div class="countdown" id="countdown"></div>

      </div>

    </div>

  </section>



  <div class="controls">

    <div class="search">

      <input id="searchInput" placeholder="Search notes, MCQs..." />

    </div>

    <div>

      <select id="categoryFilter">

        <option value="all">All Categories</option>

        <option value="foundation">CA Foundation</option>

        <option value="intermediate">CA Intermediate</option>

        <option value="final">CA Final</option>

        <option value="mcq">MCQs</option>

      </select>

    </div>

  </div>



  <div class="grid">

    <section>

      <div class="card" id="notes">

        <h3>Latest Notes</h3>

        <div class="cards-grid" id="notesGrid"></div>

      </div>



      <div style="height:14px"></div>



      <div class="card" id="mcq">

        <h3>MCQ Practice — Quick Quiz</h3>

        <div class="quiz" id="quizArea">

          <div id="questionText"></div>

          <div class="options" id="options"></div>

          <div style="display:flex;gap:8px;margin-top:8px">

            <button id="prevQ" class="btn" style="background:#ccc;color:#111">Prev</button>

            <button id="nextQ" class="btn">Next</button>

            <button id="submitQuiz" class="btn" style="background:#0b9e5f">Submit</button>

          </div>

          <div id="quizResult" style="margin-top:10px;font-weight:700"></div>

        </div>

      </div>



      <div style="height:14px"></div>



      <div class="card" id="updates">

        <h3>ICAI Updates</h3>

        <div class="blog-list" id="blogList"></div>

      </div>



      <div style="height:14px"></div>



      <div class="card">

        <strong>Subscribe</strong>

        <small class="muted">Free updates</small>

        <input type="email" id="emailSub" placeholder="Your email" />

        <button id="subBtn" class="btn">Subscribe</button>

      </div>



    </section>

  </div>

</main>



<footer>

  © 2025 theCAworld · Made with ❤️ by Rahul · All Rights Reserved

</footer>



<script src="script.js"></script>

</body>

</html>

:root{

  --primary:#1A73E8; --dark:#0D47A1; --bg:#ffffff; --text:#111; --muted:#666; --card:#fff;

}

\[data-theme='dark']{

  --bg:#0b1220; --text:#e6eef8; --muted:#b8c7df; --card:#071024;

}

body{margin:0;font-family:Inter,Arial,sans-serif;background:var(--bg);color:var(--text);line-height:1.5}

.topbar{display:flex;justify-content:space-between;padding:14px 18px;background:linear-gradient(90deg,var(--primary),var(--dark));color:#fff;align-items:center}

.nav a{color:#fff;text-decoration:none;margin-left:12px;font-weight:600}

.container{max-width:1100px;margin:22px auto;padding:0 16px}

.hero{background:var(--card);padding:26px;border-radius:12px;display:flex;gap:20px;align-items:center;box-shadow:0 6px 24px rgba(10,20,40,0.06)}

.card{background:var(--card);padding:16px;border-radius:10px;box-shadow:0 6px 20px rgba(8,12,30,0.06);margin-bottom:14px}

.cards-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}

.btn{background:var(--primary);color:#fff;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:700;cursor:pointer}

input, select{padding:10px;border-radius:8px;border:1px solid #e6eef8;width:100%}

footer{text-align:center;padding:18px;color:var(--muted);margin-top:30px}

// Dark mode toggle

const toggle = document.getElementById('themeToggle');

if(localStorage.getItem('theme')==='dark'){document.documentElement.setAttribute('data-theme','dark'); toggle.checked=true}

toggle.addEventListener('change',e=>{if(e.target.checked){document.documentElement.setAttribute('data-theme','dark');localStorage.setItem('theme','dark')}else{document.documentElement.removeAttribute('data-theme');localStorage.setItem('theme','light')}})



// Countdown

const targetDate=new Date(2026,0,20,0,0,0)

function updateCountdown(){const now=new Date(),diff=targetDate-now,el=document.getElementById('countdown');if(diff<=0){el.innerHTML='<div style="padding:6px;color:var(--muted)">No upcoming exam set</div>';return}const d=Math.floor(diff/86400000),h=Math.floor((diff%86400000)/3600000),m=Math.floor((diff%3600000)/60000),s=Math.floor((diff%60000)/1000);el.innerHTML=`<div><strong>${d}</strong><small>Days</small></div><div><strong>${h}</strong><small>Hours</small></div><div><strong>${m}</strong><small>Minutes</small></div><div><strong>${s}</strong><small>Seconds</small></div>`}

setInterval(updateCountdown,1000);updateCountdown();



// Load data

fetch('data.json').then(r=>r.json()).then(data=>{

  const notesGrid=document.getElementById('notesGrid');

  data.notes.forEach(n=>{

    const div=document.createElement('div'); div.className='card note';

    div.innerHTML=`<h4>${n.title}</h4><p class="muted">${n.summary}</p><a href="${n.link}" target="\\\\\\\_blank" class="btn">Download PDF</a>`;

    notesGrid.appendChild(div);

  });

  const blogList=document.getElementById('blogList');

  data.blogs.forEach(b=>{

    const div=document.createElement('div'); div.className='post';

    div.innerHTML=`<h4>${b.title}</h4><p class="muted">${b.summary}</p><a href="${b.link}" target="\\\\\\\_blank" class="btn">Read More</a>`;

    blogList.appendChild(div);

  });



  // MCQ Quiz

  const quizQuestions=data.mcqs;

  let qIndex=0,answers=\[];

  const questionText=document.getElementById('questionText'),optionsEl=document.getElementById('options');

  function renderQuestion(){const cur=quizQuestions\[qIndex];questionText.innerText=`Q${qIndex+1}. ${cur.question}`;optionsEl.innerHTML='';cur.options.forEach((o,i)=>{const btn=document.createElement('button');btn.innerText=o;btn.className='btn';btn.onclick=()=>{answers\[qIndex]=i;Array.from(optionsEl.children).forEach(c=>c.style.borderColor='#e9eef8');btn.style.borderColor='#1A73E8'};optionsEl.appendChild(btn)})}

  document.getElementById('nextQ').addEventListener('click',()=>{if(qIndex<quizQuestions.length-1)qIndex++;renderQuestion()})

  document.getElementById('prevQ').addEventListener('click',()=>{if(qIndex>0)qIndex--;renderQuestion()})

  document.getElementById('submitQuiz').addEventListener('click',()=>{let score=0;quizQuestions.forEach((qq,i)=>{if(answers\[i]===qq.answer)score++});document.getElementById('quizResult').innerText=`You scored ${score} / ${quizQuestions.length}`})

  renderQuestion();

});



// Subscription

document.getElementById('subBtn').addEventListener('click',()=>{

  const email=document.getElementById('emailSub').value.trim();

  if(!email||!email.includes('@')){alert('Enter a valid email');return}

  let subs=JSON.parse(localStorage.getItem('theCA\_subs')||'\[]'); subs.push({email,ts:Date.now()}); localStorage.setItem('theCA\_subs',JSON.stringify(subs)); alert('Subscribed — saved locally.')

})

{

  "notes":\[

    {"title":"Accounting Quick Revision","category":"intermediate","summary":"Short summary \& PDF download.","link":"notes/accounting.pdf"},

    {"title":"Law Most Expected","category":"foundation","summary":"Important questions compiled for exams.","link":"notes/law.pdf"},

    {"title":"FR – Key Formulas \& Summaries","category":"final","summary":"High-yield formulas and examples.","link":"notes/fr.pdf"}

  ],

  "mcqs":\[

    {"question":"Which accounting concept requires recording of revenue when earned?","options":\["Matching","Accrual","Conservatism","Going Concern"],"answer":1},

    {"question":"GST stands for?","options":\["Goods and Services Tax","General Sales Tax","Gross Sales Tax","Government Service Tax"],"answer":0},

    {"question":"Auditor is appointed by?","options":\["Shareholders","Board of Directors","Central Government","ICAI"],"answer":0}

  ],

  "blogs":\[

    {"title":"How to Prepare for CA Foundation in 60 Days","summary":"Smart strategy \& daily timetable inside.","link":"blog/ca-foundation-60days.html"},

    {"title":"CA Inter Best Revision Plan","summary":"Follow this plan to boost your scores.","link":"blog/ca-inter-revision.html"},

    {"title":"CA Final: Last 15 Days Strategy","summary":"High-scoring chapters you should focus on.","link":"blog/ca-final-15days.html"}

  ]

}

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="utf-8"/>

<meta name="viewport" content="width=device-width, initial-scale=1"/>

<title>How to Prepare for CA Foundation in 60 Days</title>

<link rel="stylesheet" href="../style.css"/>

</head>

<body>

<header class="topbar">

  <div class="brand"><h1>theCAworld</h1></div>

</header>

<main class="container">

<h2>How to Prepare for CA Foundation in 60 Days</h2>

<p>Step-by-step strategy, daily timetable, and tips for high scoring.</p>

</main>

<footer>© 2025 theCAworld</footer>

</body>

</html>

