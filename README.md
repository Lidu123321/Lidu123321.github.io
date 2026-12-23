# 个人简历
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#f7f6f2">
<title>个人档案 — 一路走来</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Noto+Serif+SC:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{--paper:#f7f6f2;--ink:#171816;--muted:#77786f;--line:#deddd5;--accent:#a65f43;--sage:#7d8975;--serif:'Noto Serif SC',serif;--sans:'Manrope','Noto Serif SC',sans-serif;--mono:'DM Mono',monospace}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--sans);overflow-x:hidden}a{color:inherit;text-decoration:none}button{font:inherit}
.topbar{position:fixed;z-index:20;top:0;left:0;right:0;padding:18px 4.2vw;display:flex;justify-content:space-between;align-items:center;background:linear-gradient(180deg,rgba(247,246,242,.96),rgba(247,246,242,.72));backdrop-filter:blur(12px);border-bottom:1px solid rgba(222,221,213,.65)}
.brand{font:500 12px var(--mono);letter-spacing:.12em;text-transform:uppercase}.nav{display:flex;gap:25px;font-size:12px;color:#55564f}.nav a:hover{color:var(--accent)}.admin{border:1px solid var(--line);background:transparent;padding:8px 13px;border-radius:99px;font-size:11px;cursor:pointer}.admin:hover{border-color:var(--ink)}
main{max-width:1440px;margin:auto}.hero{min-height:100svh;position:relative;overflow:hidden;padding:17vh 7vw 8vh;display:flex;flex-direction:column;justify-content:center}
.kicker{font:11px var(--mono);letter-spacing:.18em;color:var(--accent);text-transform:uppercase}.hero h1{font:600 clamp(64px,12.5vw,180px)/.98 var(--serif);letter-spacing:-.075em;margin:26px 0 20px;position:relative;z-index:2;max-width:1000px}.hero h1 span{display:block;color:transparent;-webkit-text-stroke:1px var(--ink);margin-left:12vw}
.hero-sub{font:400 clamp(14px,1.35vw,18px)/2 var(--serif);color:#5f6059;max-width:440px;margin-left:4px;position:relative;z-index:2}.hero-bottom{position:absolute;bottom:34px;left:7vw;right:7vw;display:flex;justify-content:space-between;align-items:end;font:10px var(--mono);color:var(--muted);letter-spacing:.08em}
.orbit{position:absolute;width:min(68vw,780px);aspect-ratio:1;border:1px solid rgba(125,137,117,.24);border-radius:50%;right:-8vw;top:12%;opacity:.75}.orbit:before,.orbit:after{content:"";position:absolute;border:1px solid rgba(166,95,67,.2);border-radius:50%;inset:13%}.orbit:after{inset:29%}.orbit-dot{position:absolute;width:10px;height:10px;background:var(--accent);border-radius:50%;top:17%;left:20%;box-shadow:0 0 0 8px rgba(166,95,67,.09)}
.hero-mark{position:absolute;right:10vw;top:43%;font:10px var(--mono);color:var(--muted);writing-mode:vertical-rl;letter-spacing:.2em}
.section{padding:120px 9vw;border-top:1px solid var(--line)}.section-head{display:grid;grid-template-columns:1fr 2fr;gap:40px;margin-bottom:62px}.eyebrow{font:11px var(--mono);letter-spacing:.16em;color:var(--accent)}h2{font:500 clamp(30px,4vw,54px)/1.25 var(--serif);letter-spacing:-.04em;margin:0}.intro{font:15px/2 var(--serif);color:#66675f;max-width:650px;margin:8px 0 0}
.profile-grid{display:grid;grid-template-columns:1fr 1.4fr;gap:8vw}.profile-note{font:clamp(20px,2.2vw,30px)/1.8 var(--serif);max-width:440px}.profile-note em{color:var(--accent);font-style:normal}.facts{display:grid;grid-template-columns:1fr 1fr;gap:28px 34px}.fact{border-top:1px solid var(--line);padding-top:13px}.fact label{display:block;font:10px var(--mono);letter-spacing:.12em;color:var(--muted);margin-bottom:10px}.fact p{font:14px/1.9 var(--serif);margin:0;color:#44453f}
.timeline{position:relative;margin-left:10px}.timeline:before{content:"";position:absolute;left:108px;top:8px;bottom:8px;width:1px;background:var(--line)}.event{display:grid;grid-template-columns:85px 1fr;gap:48px;padding:0 0 48px;position:relative}.event:before{content:"";position:absolute;left:103px;top:7px;width:11px;height:11px;border-radius:50%;background:var(--paper);border:1px solid var(--accent)}.year{font:11px var(--mono);color:var(--accent);padding-top:4px}.event h3{font:500 21px var(--serif);margin:0 0 10px}.event p{font:14px/2 var(--serif);color:#66675f;max-width:680px;margin:0}.event small{display:block;font:10px var(--mono);color:#99998f;margin-top:12px;letter-spacing:.08em}
.chapters{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.chapter{min-height:270px;padding:26px;background:#eeede7;display:flex;flex-direction:column;justify-content:space-between;transition:transform .3s}.chapter:nth-child(2){background:#e8e9e2}.chapter:nth-child(3){background:#eee5de}.chapter:hover{transform:translateY(-5px)}.chapter .num{font:11px var(--mono);color:var(--accent)}.chapter h3{font:500 24px var(--serif);margin:28px 0 12px}.chapter p{font:13px/1.9 var(--serif);color:#66675f;margin:0}.chapter .tag{font:10px var(--mono);color:#898a80;letter-spacing:.1em}
.project-list{border-top:1px solid var(--line)}.project{display:grid;grid-template-columns:100px 1fr 1.2fr;gap:25px;padding:25px 0;border-bottom:1px solid var(--line);align-items:start}.project .date{font:10px var(--mono);color:var(--accent)}.project h3{font:500 19px var(--serif);margin:0}.project p{font:13px/1.9 var(--serif);color:#696a62;margin:0}
.reflection{background:#20221f;color:#f5f3ed;padding:120px 9vw;position:relative;overflow:hidden}.reflection:after{content:"";position:absolute;width:440px;height:440px;border:1px solid rgba(245,243,237,.12);border-radius:50%;right:-90px;top:15px;box-shadow:0 0 0 45px rgba(245,243,237,.025),0 0 0 90px rgba(245,243,237,.02)}.reflection .eyebrow{color:#c58a70}.reflection h2{max-width:720px;margin:30px 0 35px}.reflection .quote{font:clamp(18px,2vw,26px)/2 var(--serif);color:#c9c8c0;max-width:760px;position:relative;z-index:1}.reflection .quote strong{color:#fff;font-weight:500}
.values{display:grid;grid-template-columns:repeat(4,1fr);gap:30px}.value{border-top:1px solid var(--line);padding-top:16px}.value b{font:500 18px var(--serif)}.value p{font:13px/1.9 var(--serif);color:#6c6d65}
.footer{padding:60px 9vw 40px;display:flex;justify-content:space-between;align-items:end;color:var(--muted);font:10px var(--mono);letter-spacing:.08em}.footer strong{font:500 24px var(--serif);color:var(--ink);display:block;margin-bottom:12px}
[contenteditable="true"]{outline:1px dashed rgba(166,95,67,.6);outline-offset:4px;border-radius:2px}.edit-hint{position:fixed;z-index:30;bottom:18px;left:50%;transform:translateX(-50%);background:#20221f;color:white;border-radius:99px;padding:11px 18px;font-size:11px;box-shadow:0 8px 30px #0002;display:none;white-space:nowrap}.editing .edit-hint{display:block}.edit-actions{position:fixed;z-index:31;right:18px;bottom:18px;display:none;gap:8px}.editing .edit-actions{display:flex}.edit-actions button{border:0;border-radius:99px;padding:11px 16px;background:#20221f;color:white;font-size:11px;cursor:pointer}.edit-actions button.secondary{background:#e8e7e0;color:#222}
@media(max-width:800px){.nav{display:none}.topbar{padding:15px 5vw}.hero{padding:18vh 7vw 10vh;min-height:90svh}.hero h1{font-size:clamp(58px,15vw,112px)}.orbit{width:110vw;right:-53vw;top:20%}.hero-mark{right:7vw}.section{padding:82px 7vw}.section-head{grid-template-columns:1fr;gap:18px;margin-bottom:40px}.profile-grid{grid-template-columns:1fr;gap:40px}.facts{gap:22px}.timeline:before{left:75px}.event{grid-template-columns:55px 1fr;gap:42px}.event:before{left:70px}.chapters{grid-template-columns:1fr}.chapter{min-height:210px}.project{grid-template-columns:65px 1fr;gap:12px}.project p{grid-column:2}.values{grid-template-columns:1fr 1fr;gap:25px}.reflection{padding:82px 7vw}.footer{padding:45px 7vw;gap:25px;flex-direction:column;align-items:start}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*:before,*:after{transition:none!important}}
</style>
</head>
<body>
<header class="topbar">
  <a class="brand" href="#top">PERSONAL ARCHIVE / 001</a>
  <nav class="nav"><a href="#profile">关于我</a><a href="#timeline">人生轨迹</a><a href="#chapters">经历与转折</a><a href="#projects">作品与成长</a><a href="#reflection">心路手记</a></nav>
  <button class="admin" id="editBtn">进入编辑</button>
</header>
<main id="top">
<section class="hero">
  <div class="orbit" aria-hidden="true"><i class="orbit-dot"></i></div>
  <div class="hero-mark" aria-hidden="true">A LIFE IN PROGRESS · 不断成为</div>
  <div class="kicker" data-edit>PERSONAL ARCHIVE · 个人成长档案</div>
  <h1 data-edit>一路走来，<span>成为自己</span></h1>
  <p class="hero-sub" data-edit>这里记录我的来处、经历、选择与思考。不是一份定论，而是一段仍在继续书写的人生。</p>
  <div class="hero-bottom"><span data-edit>个人记录 · 持续更新</span><span>SCROLL TO EXPLORE ↓</span></div>
</section>

<section class="section" id="profile">
  <div class="section-head"><div class="eyebrow">01 / PROFILE</div><div><h2>关于我</h2><p class="intro" data-edit>用自己的语言介绍自己。不必急着定义自己，可以从成长环境、性格特点、兴趣、在意的事情，以及正在努力成为的样子开始。</p></div></div>
  <div class="profile-grid">
    <div class="profile-note" data-edit>我相信，<em>认识自己</em>不是找到一个固定答案，而是在经历、选择和反思中，逐渐看清自己真正重视的东西。</div>
    <div class="facts">
      <div class="fact"><label>基本信息 / BASICS</label><p data-edit>姓名或称呼：待填写<br>出生年份：待填写<br>家乡：待填写<br>目前所在地：待填写</p></div>
      <div class="fact"><label>当前状态 / NOW</label><p data-edit>目前的身份、学习或工作状态，以及人生所处的阶段。</p></div>
      <div class="fact"><label>性格关键词 / CHARACTER</label><p data-edit>例如：理性、敏感、好奇、坚持、慢热……请换成真正符合自己的词。</p></div>
      <div class="fact"><label>兴趣与热爱 / INTERESTS</label><p data-edit>记录长期感兴趣的事、愿意投入时间的事，以及让自己感到充实的时刻。</p></div>
    </div>
  </div>
</section>

<section class="section" id="timeline">
  <div class="section-head"><div class="eyebrow">02 / TIMELINE</div><div><h2>人生轨迹</h2><p class="intro" data-edit>把人生拆成一个个阶段。写下发生了什么、当时的感受、做过的决定，以及这些经历给今天的自己留下了什么。</p></div></div>
  <div class="timeline">
    <article class="event"><div class="year" data-edit>早年</div><div><h3 data-edit>成长的起点</h3><p data-edit>家庭、童年、家乡、早期的性格形成与记忆。哪些人或事情影响了小时候的我？</p><small data-edit>关键词 · 家庭 / 童年 / 初识世界</small></div></article>
    <article class="event"><div class="year" data-edit>求学期</div><div><h3 data-edit>探索与建立自我</h3><p data-edit>求学经历、重要老师与朋友、成绩起伏、兴趣变化，以及第一次认真思考未来的时刻。</p><small data-edit>关键词 · 学习 / 友谊 / 选择</small></div></article>
    <article class="event"><div class="year" data-edit>转折期</div><div><h3 data-edit>第一次重要转弯</h3><p data-edit>记录一次改变方向的选择、一次挫折或一次新的机会。它为什么重要？我失去了什么，又获得了什么？</p><small data-edit>关键词 · 决定 / 挑战 / 成长</small></div></article>
    <article class="event"><div class="year" data-edit>现在</div><div><h3 data-edit>正在经历的阶段</h3><p data-edit>目前最重要的目标、正在解决的问题、生活的重心，以及对未来的真实期待。</p><small data-edit>关键词 · 当下 / 积累 / 向前</small></div></article>
    <article class="event"><div class="year" data-edit>未来</div><div><h3 data-edit>想去的方向</h3><p data-edit>不必写成确定的计划。写下希望抵达的生活状态、想完成的事情，以及希望自己成为怎样的人。</p><small data-edit>关键词 · 愿景 / 可能 / 长期主义</small></div></article>
  </div>
</section>

<section class="section" id="chapters">
  <div class="section-head"><div class="eyebrow">03 / CHAPTERS</div><div><h2>经历与转折</h2><p class="intro" data-edit>人生不只有时间顺序，也有一些值得单独展开的章节。把对自己影响最大的经历放在这里。</p></div></div>
  <div class="chapters">
    <article class="chapter"><div><span class="num">CHAPTER 01</span><h3 data-edit>一次重要的选择</h3><p data-edit>当时面临什么选择？为什么这样决定？如果重新来过，我会怎么理解那时的自己？</p></div><span class="tag" data-edit>DECISION / 选择</span></article>
    <article class="chapter"><div><span class="num">CHAPTER 02</span><h3 data-edit>一次低谷与重建</h3><p data-edit>曾经遇到的困难、失落或迷茫。如何走过来？现在回看，有什么新的理解？</p></div><span class="tag" data-edit>RESILIENCE / 韧性</span></article>
    <article class="chapter"><div><span class="num">CHAPTER 03</span><h3 data-edit>一次突破与收获</h3><p data-edit>让自己感到骄傲的努力、成果或改变。它证明了什么，又带来了什么新的可能？</p></div><span class="tag" data-edit>GROWTH / 成长</span></article>
  </div>
</section>

<section class="section" id="projects">
  <div class="section-head"><div class="eyebrow">04 / WORK & LEARNING</div><div><h2>作品、学习与积累</h2><p class="intro" data-edit>记录做过的项目、研究、工作、创作、技能和阶段性成果。重点不只是结果，也包括过程中的方法与收获。</p></div></div>
  <div class="project-list">
    <article class="project"><div class="date" data-edit>年份 / 阶段</div><h3 data-edit>项目或经历名称</h3><p data-edit>背景与目标：我负责什么、采取了哪些行动、最终结果如何，以及这段经历让我学会了什么。</p></article>
    <article class="project"><div class="date" data-edit>年份 / 阶段</div><h3 data-edit>学习与能力积累</h3><p data-edit>记录掌握的知识、技能、方法或长期训练。可以附上成果、链接或值得回顾的资料。</p></article>
    <article class="project"><div class="date" data-edit>年份 / 阶段</div><h3 data-edit>值得保存的成果</h3><p data-edit>论文、作品、证书、比赛、实践、旅行、个人计划，或任何对自己有意义的完成事项。</p></article>
  </div>
</section>

<section class="reflection" id="reflection">
  <div class="eyebrow">05 / INNER NOTES</div>
  <h2 data-edit>有些成长，发生在无人看见的地方。</h2>
  <p class="quote" data-edit>“我曾经怎样理解世界？后来哪些想法改变了？我如何面对遗憾、关系、压力和不确定性？<strong>这些没有标准答案的问题，也值得被认真记录。</strong>”</p>
</section>

<section class="section" id="values">
  <div class="section-head"><div class="eyebrow">06 / VALUES</div><div><h2>我的原则与相信</h2><p class="intro" data-edit>写下支撑自己做决定的原则。它们可以随着经历改变，不需要刻意写得宏大。</p></div></div>
  <div class="values">
    <div class="value"><b data-edit>关于自我</b><p data-edit>我希望如何对待自己？什么事情不能轻易妥协？</p></div>
    <div class="value"><b data-edit>关于关系</b><p data-edit>我如何理解亲密关系、友情、家庭与边界？</p></div>
    <div class="value"><b data-edit>关于工作</b><p data-edit>我看重怎样的工作方式、价值创造与长期发展？</p></div>
    <div class="value"><b data-edit>关于生活</b><p data-edit>我理想中的日常是什么样？什么让我感到幸福？</p></div>
  </div>
</section>

<footer class="footer"><div><strong data-edit>人生仍在书写。</strong><span data-edit>这是我的个人档案，记录过去，也留给未来。</span></div><div>PERSONAL ARCHIVE · <span id="year"></span></div></footer>
</main>
<div class="edit-hint">编辑模式已开启：点击页面中的文字即可修改，完成后记得保存。</div>
<div class="edit-actions"><button class="secondary" id="exportBtn">导出备份</button><button class="secondary" id="importBtn">导入备份</button><button id="saveBtn">保存更改</button><button class="secondary" id="exitBtn">退出编辑</button></div>
<input type="file" id="importFile" accept="application/json" hidden>
<script>
(() => {
 const KEY='personal_archive_content_v1', PASS='personal_archive_pass_v1';
 const editBtn=document.getElementById('editBtn'), saveBtn=document.getElementById('saveBtn');
 const editable=()=>Array.from(document.querySelectorAll('[data-edit]'));
 document.getElementById('year').textContent=new Date().getFullYear();
 function snapshot(){return editable().map((el,i)=>({i,html:el.innerHTML}));}
 function save(){localStorage.setItem(KEY,JSON.stringify(snapshot()));}
 function restore(){
   try{const data=JSON.parse(localStorage.getItem(KEY)||'null');if(Array.isArray(data))data.forEach(x=>{const el=editable()[x.i];if(el&&typeof x.html==='string')el.innerHTML=x.html;});}catch(e){console.warn('档案读取失败',e);}
 }
 let editing=false;
 function setEditing(on){editing=on;document.body.classList.toggle('editing',on);document.querySelectorAll('[data-edit]').forEach(el=>el.contentEditable=on?'true':'false');editBtn.textContent=on?'编辑中':'进入编辑';}
 function enter(){
   let stored=localStorage.getItem(PASS);
   if(!stored){
     const p=prompt('首次使用：请设置个人编辑密码（请自行妥善保管）');
     if(!p)return;
     if(p.length<4){alert('密码至少需要 4 位。');return;}
     localStorage.setItem(PASS,p);alert('编辑密码已设置。请注意：这是本地个人档案的基础访问锁，不适合防范有意查看网页源代码的人。');
   }else{
     const p=prompt('请输入编辑密码');
     if(p===null)return;
     if(p!==stored){alert('密码不正确。');return;}
   }
   setEditing(true);
 }
 editBtn.addEventListener('click',()=>editing?setEditing(false):enter());
 saveBtn.addEventListener('click',()=>{save();alert('已保存到当前浏览器。建议定期导出备份。');});
 document.getElementById('exitBtn').addEventListener('click',()=>{save();setEditing(false);});
 document.getElementById('exportBtn').addEventListener('click',()=>{
   save();const blob=new Blob([JSON.stringify({version:1,content:snapshot()},null,2)],{type:'application/json'});
   const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='个人档案备份.json';a.click();URL.revokeObjectURL(a.href);
 });
 document.getElementById('importBtn').addEventListener('click',()=>document.getElementById('importFile').click());
 document.getElementById('importFile').addEventListener('change',async e=>{
   const f=e.target.files[0];if(!f)return;
   try{const obj=JSON.parse(await f.text());const data=Array.isArray(obj)?obj:obj.content;if(!Array.isArray(data))throw new Error();
     data.forEach(x=>{const el=editable()[x.i];if(el&&typeof x.html==='string')el.innerHTML=x.html;});save();alert('备份已导入并保存。');
   }catch(err){alert('文件格式不正确，无法导入。');}e.target.value='';
 });
 restore();
 // Save a safety copy when leaving the page.
 window.addEventListener('beforeunload',()=>{if(editing)save();});
})();
</script>
</body>
</html>
