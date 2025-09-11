<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>JLPT N4 단어 500문제</title>
  <style>
    :root {
      --bg: #0b1220;
      --card: #111a2b;
      --ink: #e6ebff;
      --muted: #a9b4d0;
      --accent: #6aa9ff;
      --accent-2: #7df5d2;
      --danger: #ff6b6b;
      --ok: #66e091;
      --yellow: #ffd166;
    }
    *{box-sizing:border-box}
    body {margin:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple SD Gothic Neo", "Noto Sans CJK KR", "Malgun Gothic", "맑은 고딕", sans-serif; color: var(--ink); background: radial-gradient(1200px 800px at 80% -10%, #20345e 0%, #111a2b 35%, #0b1220 70%);}
    header {position: sticky; top: 0; z-index: 10; background: rgba(11,18,32,.8); backdrop-filter: blur(8px); border-bottom: 1px solid #1f2a40}
    .wrap {max-width: 1080px; margin: 0 auto; padding: 18px 20px}
    h1 {font-size: 22px; margin: 0 0 6px; letter-spacing: .2px}
    .sub {color: var(--muted); font-size: 13px}

    .panel {display:grid; grid-template-columns: 1fr; gap:16px; margin-top:16px}
    @media (min-width: 960px){ .panel {grid-template-columns: 320px 1fr;}}

    .card {background: linear-gradient(180deg, #121c2f, #0f1828); border: 1px solid #1c2940; border-radius: 16px; padding: 16px; box-shadow: 0 10px 30px rgba(0,0,0,.25)}

    .controls label {display:block; font-size: 12px; color: var(--muted); margin-bottom: 6px}
    .controls .row {display:grid; grid-template-columns: 1fr 1fr; gap:10px}
    .btn {cursor:pointer; background: var(--accent); color: #061224; border: none; padding: 10px 14px; border-radius: 10px; font-weight: 700; letter-spacing: .2px}
    .btn.alt {background: #1b2a45; color: var(--ink); border:1px solid #2a3c5f}
    .btn.ghost {background: transparent; color: var(--ink); border:1px dashed #2a3c5f}
    .btn.warn {background: var(--yellow); color: #1a1409}
    .btn.danger {background: var(--danger); color: #fff}
    .btn.ok {background: var(--ok); color: #0b2012}
    .btn + .btn {margin-left: 8px}

    .qbox {display:flex; align-items: center; gap:12px; font-size: 20px}
    .badge {font-size: 11px; color: #0b1220; background: var(--accent-2); border-radius: 999px; padding: 3px 8px; font-weight: 800; letter-spacing: .3px}
    .big {font-size: 26px}
    .muted {color: var(--muted)}

    .choices {display:grid; grid-template-columns: 1fr; gap: 10px; margin-top: 16px}
    @media (min-width: 680px){ .choices {grid-template-columns: 1fr 1fr}}
    .choice {padding: 12px; border-radius: 12px; border:1px solid #203252; background: #0e192b; cursor: pointer}
    .choice.correct {border-color: rgba(102,224,145,.8); box-shadow: inset 0 0 0 2px rgba(102,224,145,.25)}
    .choice.wrong {border-color: rgba(255,107,107,.8); box-shadow: inset 0 0 0 2px rgba(255,107,107,.2)}

    .io {display:flex; gap:8px; margin: 12px 0}
    input[type="text"] {width:100%; padding:12px 14px; border-radius: 10px; border:1px solid #203252; background:#0c1627; color:#e6ebff; font-size: 18px}

    .grid {display:grid; grid-template-columns: repeat(2,1fr); gap:10px}
    .pill {display:inline-block; padding:8px 10px; border-radius:100px; border:1px solid #273957; color: var(--muted); font-size: 12px; margin: 3px 3px 0 0}
    .footer {display:flex; flex-wrap:wrap; gap:10px; align-items:center; justify-content: space-between; margin-top: 12px}

    .stat {font-size:12px; color:var(--muted)}
    .kbd {font-family: ui-monospace, Menlo, Consolas, monospace; font-size: 12px; padding:2px 6px; border-radius:6px; background:#0d1526; border:1px solid #233451; color:#b8c6e8}

    .review {display:none}
    .review.active {display:block}
    details {border:1px solid #1c2940; border-radius:12px; padding: 10px 12px; background:#0f1a2c}
    summary {cursor:pointer}
    .small {font-size: 13px}
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <h1>JLPT N4 단어 500문제</h1>
      <div class="sub">연습 모드 / 시험 모드 / 오답노트 · 일본어→한국어 · 한국어→일본어 · 읽기(읽음) 입력까지 한 페이지로! (로컬 저장 지원)</div>
    </div>
  </header>

  <main class="wrap panel">
    <aside class="card controls">
      <div style="display:grid; gap:12px">
        <div>
          <label>모드</label>
          <div class="grid">
            <button class="btn alt" data-mode="practice">연습 모드</button>
            <button class="btn alt" data-mode="exam">시험 모드 (20문항)</button>
          </div>
        </div>
        <div>
          <label>문제 유형</label>
          <div class="grid">
            <label class="pill"><input type="checkbox" class="ty" value="mc_j2k" checked> 객관식: 일본어→한국어</label>
            <label class="pill"><input type="checkbox" class="ty" value="mc_k2j" checked> 객관식: 한국어→일본어</label>
            <label class="pill"><input type="checkbox" class="ty" value="type_jp" checked> 서술: 일본어 쓰기</label>
            <label class="pill"><input type="checkbox" class="ty" value="type_ko" checked> 서술: 한국어 쓰기</label>
            <label class="pill"><input type="checkbox" class="ty" value="type_read" checked> 서술: 읽기(よみ) 쓰기</label>
          </div>
        </div>
        <div>
          <label>풀 문제 수</label>
          <div class="row">
            <input id="count" type="range" min="10" max="60" value="20" oninput="document.getElementById('countv').textContent=this.value">
            <div><span class="kbd" id="countv">20</span> 문항</div>
          </div>
        </div>
        <div class="row">
          <button class="btn" id="start">문제 시작</button>
          <button class="btn ghost" id="shuffle">단어 셔플</button>
        </div>
        <div class="row">
          <button class="btn warn" id="reviewBtn">오답노트</button>
          <button class="btn danger" id="reset">기록 초기화</button>
        </div>
        <details>
          <summary>단어장 보기 (85개)・추가/편집 방법</summary>
          <p class="small muted">단어는 코드 내부 <span class="kbd">lexicon</span> 배열에서 관리합니다. JSON을 내보내고 다시 가져와 커스텀할 수 있어요.</p>
          <div id="lexCount" class="small"></div>
          <ol id="lexList" class="small"></ol>
          <div class="io">
            <button class="btn alt" id="exportLex">단어 JSON 내보내기</button>
            <input type="file" id="importLexFile" accept="application/json" />
          </div>
        </details>
      </div>
    </aside>

    <section class="card">
      <div id="qa">
        <div class="qbox">
          <span class="badge" id="qmeta">READY</span>
          <div id="qtext" class="big" style="margin-left:6px">왼쪽에서 모드/유형을 선택하고 <b>문제 시작</b>을 눌러주세요.</div>
        </div>
        <div id="choices" class="choices"></div>
        <div class="io" id="io" style="display:none">
          <input type="text" id="answer" placeholder="여기에 정답을 입력하세요 (Enter 제출)" autocomplete="off" />
          <button class="btn" id="submit">제출</button>
          <button class="btn alt" id="reveal">정답 보기</button>
        </div>
        <div class="footer">
          <div class="stat"><span id="progress">0/0</span> · 정답 <span id="correct">0</span> · 오답 <span id="wrong">0</span></div>
          <div>
            <button class="btn alt" id="prev">이전</button>
            <button class="btn alt" id="next">다음</button>
            <button class="btn ok" id="finish" style="display:none">채점 완료</button>
          </div>
        </div>
      </div>

      <div id="result" style="display:none">
        <h2>결과</h2>
        <p class="muted">점수와 오답을 확인하세요. 오답은 자동으로 오답노트에 저장됩니다.</p>
        <div class="qbox"><span class="badge">SCORE</span>
          <div class="big" id="score"></div>
        </div>
        <div id="missed"></div>
      </div>

      <div id="review" class="review">
        <h2>오답노트</h2>
        <p class="muted small">최근 세션의 오답이 여기에 쌓입니다. 항목을 클릭하면 해당 유형으로 즉시 연습할 수 있어요.</p>
        <div id="reviewList"></div>
      </div>
    </section>
  </main>

  <script>
    // --- JLPT N4 Lexicon (85 entries). 각 항목: {jp, read, ko}
    let lexicon = [
      {jp:"準備", read:"じゅんび", ko:"준비"},
      {jp:"連絡", read:"れんらく", ko:"연락"},
      {jp:"約束", read:"やくそく", ko:"약속"},
      {jp:"急ぐ", read:"いそぐ", ko:"서두르다"},
      {jp:"片付ける", read:"かたづける", ko:"치우다"},
      {jp:"頼む", read:"たのむ", ko:"부탁하다"},
      {jp:"習慣", read:"しゅうかん", ko:"습관"},
      {jp:"昔", read:"むかし", ko:"옛날"},
      {jp:"都合", read:"つごう", ko:"사정/형편"},
      {jp:"倒れる", read:"たおれる", ko:"쓰러지다"},
      {jp:"決める", read:"きめる", ko:"정하다"},
      {jp:"決まる", read:"きまる", ko:"정해지다"},
      {jp:"汚れる", read:"よごれる", ko:"더러워지다"},
      {jp:"用意", read:"ようい", ko:"준비(용의)"},
      {jp:"予約", read:"よやく", ko:"예약"},
      {jp:"案内", read:"あんない", ko:"안내"},
      {jp:"乗り換える", read:"のりかえる", ko:"갈아타다"},
      {jp:"寂しい", read:"さびしい", ko:"외롭다"},
      {jp:"恥ずかしい", read:"はずかしい", ko:"부끄럽다"},
      {jp:"辞める", read:"やめる", ko:"그만두다"},
      {jp:"続ける", read:"つづける", ko:"계속하다"},
      {jp:"続く", read:"つづく", ko:"계속되다"},
      {jp:"足りる", read:"たりる", ko:"충분하다"},
      {jp:"足す", read:"たす", ko:"더하다"},
      {jp:"合う", read:"あう", ko:"맞다/어울리다"},
      {jp:"間に合う", read:"まにあう", ko:"제시간에 맞다"},
      {jp:"遅れる", read:"おくれる", ko:"늦다/지각하다"},
      {jp:"迎える", read:"むかえる", ko:"맞이하다"},
      {jp:"送る", read:"おくる", ko:"보내다/배웅하다"},
      {jp:"届ける", read:"とどける", ko:"보내다/전달하다"},
      {jp:"届く", read:"とどく", ko:"도착하다"},
      {jp:"謝る", read:"あやまる", ko:"사과하다"},
      {jp:"喜ぶ", read:"よろこぶ", ko:"기뻐하다"},
      {jp:"怒る", read:"おこる", ko:"화내다"},
      {jp:"悲しい", read:"かなしい", ko:"슬프다"},
      {jp:"慣れる", read:"なれる", ko:"익숙해지다"},
      {jp:"集まる", read:"あつまる", ko:"모이다"},
      {jp:"集める", read:"あつめる", ko:"모으다"},
      {jp:"比べる", read:"くらべる", ko:"비교하다"},
      {jp:"見つかる", read:"みつかる", ko:"발견되다"},
      {jp:"見つける", read:"みつける", ko:"찾다/발견하다"},
      {jp:"伝える", read:"つたえる", ko:"전하다"},
      {jp:"伝わる", read:"つたわる", ko:"전해지다"},
      {jp:"予習", read:"よしゅう", ko:"예습"},
      {jp:"復習", read:"ふくしゅう", ko:"복습"},
      {jp:"連れて行く", read:"つれていく", ko:"데리고 가다"},
      {jp:"連れて来る", read:"つれてくる", ko:"데리고 오다"},
      {jp:"迎えに行く", read:"むかえにいく", ko:"마중 나가다"},
      {jp:"迎えに来る", read:"むかえにくる", ko:"마중 오다"},
      {jp:"手伝う", read:"てつだう", ko:"돕다"},
      {jp:"直す", read:"なおす", ko:"고치다"},
      {jp:"直る", read:"なおる", ko:"고쳐지다"},
      {jp:"治す", read:"なおす", ko:"(병을)치유하다"},
      {jp:"治る", read:"なおる", ko:"(병이)낫다"},
      {jp:"壊す", read:"こわす", ko:"부수다/망가뜨리다"},
      {jp:"壊れる", read:"こわれる", ko:"망가지다"},
      {jp:"落とす", read:"おとす", ko:"떨어뜨리다"},
      {jp:"落ちる", read:"おちる", ko:"떨어지다"},
      {jp:"増える", read:"ふえる", ko:"늘다"},
      {jp:"増やす", read:"ふやす", ko:"늘리다"},
      {jp:"減る", read:"へる", ko:"줄다"},
      {jp:"減らす", read:"へらす", ko:"줄이다"},
      {jp:"太る", read:"ふとる", ko:"살찌다"},
      {jp:"痩せる", read:"やせる", ko:"살빠지다"},
      {jp:"吹く", read:"ふく", ko:"불다"},
      {jp:"乾く", read:"かわく", ko:"마르다"},
      {jp:"濡れる", read:"ぬれる", ko:"젖다"},
      {jp:"冷える", read:"ひえる", ko:"차가워지다"},
      {jp:"温める", read:"あたためる", ko:"데우다"},
      {jp:"眠る", read:"ねむる", ko:"잠들다"},
      {jp:"眠い", read:"ねむい", ko:"졸리다"},
      {jp:"安心", read:"あんしん", ko:"안심"},
      {jp:"確認", read:"かくにん", ko:"확인"},
      {jp:"注意", read:"ちゅうい", ko:"주의"},
      {jp:"心配", read:"しんぱい", ko:"걱정"},
      {jp:"相談", read:"そうだん", ko:"상담"},
      {jp:"予定", read:"よてい", ko:"예정"},
      {jp:"出発", read:"しゅっぱつ", ko:"출발"},
      {jp:"到着", read:"とうちゃく", ko:"도착"},
      {jp:"出席", read:"しゅっせき", ko:"출석"},
      {jp:"欠席", read:"けっせき", ko:"결석"},
      {jp:"引っ越す", read:"ひっこす", ko:"이사하다"},
      {jp:"通う", read:"かよう", ko:"다니다"},
      {jp:"込む", read:"こむ", ko:"붐비다"},
      {jp:"空く", read:"すく", ko:"비다/한산하다"}
    ];

    // ---- State
    const $ = (q) => document.querySelector(q);
    const $$ = (q) => Array.from(document.querySelectorAll(q));

    let bank = []; // 문제은행 (500+ 자동 생성)
    let session = { idx:0, items:[], mode:'practice', correct:0, wrong:0, finished:false };

    // ---- Utilities
    const rand = (n) => Math.floor(Math.random()*n);
    const shuffle = (arr) => arr.map(v=>[Math.random(),v]).sort((a,b)=>a[0]-b[0]).map(v=>v[1]);

    function pickDistractors(idx, field, count=3){
      let choices = new Set();
      while(choices.size < count){
        let k = rand(lexicon.length);
        if(k!==idx) choices.add(lexicon[k][field]);
      }
      return Array.from(choices);
    }

    function buildBank(){
      bank = [];
      const types = ["mc_j2k","mc_k2j","type_jp","type_ko","type_read"];
      // 각 단어 당 6유형(마지막은 랜덤 1회 더) → 85*6=510
      lexicon.forEach((w, i)=>{
        types.forEach(t=> bank.push(makeItem(t, i)) );
        bank.push(makeItem(types[rand(types.length)], i)); // extra to exceed 500
      });
      bank = shuffle(bank);
      localStorage.setItem('n4_bank_size', bank.length);
    }

    function makeItem(type, i){
      const w = lexicon[i];
      let stem = {type, i, jp:w.jp, ko:w.ko, read:w.read};
      if(type==="mc_j2k"){
        let opts = [w.ko, ...pickDistractors(i, 'ko')];
        return {...stem, q:`다음의 뜻은?`, prompt:w.jp+`（${w.read}）`, options: shuffle(opts), answer:w.ko}
      }
      if(type==="mc_k2j"){
        let opts = [w.jp, ...pickDistractors(i, 'jp')];
        return {...stem, q:`아래 한국어를 일본어로`, prompt:w.ko, options: shuffle(opts), answer:w.jp}
      }
      if(type==="type_jp"){
        return {...stem, q:`일본어로 쓰세요`, prompt:w.ko, input:true, answer:w.jp}
      }
      if(type==="type_ko"){
        return {...stem, q:`한국어로 쓰세요`, prompt:w.jp+`（${w.read}）`, input:true, answer:w.ko}
      }
      if(type==="type_read"){
        return {...stem, q:`읽기(よみ)를 쓰세요`, prompt:w.jp, input:true, answer:w.read}
      }
      return stem;
    }

    function startSession(){
      const tSel = $$('.ty:checked').map(el=>el.value);
      const count = parseInt($('#count').value,10);
      session = { idx:0, items:[], mode: document.querySelector('[data-mode].active')?.dataset.mode||'practice', correct:0, wrong:0, finished:false };
      // 유형 필터 & 랜덤 추출
      const filtered = bank.filter(x=> tSel.includes(x.type));
      session.items = shuffle(filtered).slice(0, count);
      renderQ();
      $('#result').style.display='none';
      $('#finish').style.display = session.mode==='exam' ? '' : 'none';
      $('#review').classList.remove('active');
      saveState();
    }

    function renderQ(){
      const it = session.items[session.idx];
      if(!it){ return; }
      $('#qmeta').textContent = `${session.mode.toUpperCase()} · ${it.type}`;
      $('#qtext').innerHTML = `<span class="muted">${it.q}</span> <b>→</b> ${it.prompt}`;
      $('#progress').textContent = `${session.idx+1}/${session.items.length}`;
      $('#correct').textContent = session.correct;
      $('#wrong').textContent = session.wrong;

      $('#choices').innerHTML = '';
      $('#io').style.display = it.input? 'flex':'none';
      if(it.options){
        it.options.forEach(opt=>{
          const div = document.createElement('div');
          div.className = 'choice';
          div.textContent = opt;
          div.onclick = () => grade(it, opt, div);
          $('#choices').appendChild(div);
        });
      }
      if(it.input){
        $('#answer').value='';
        setTimeout(()=>$('#answer').focus(), 50);
      }
    }

    function normalize(s){
      return (s||'').toString().trim().replace(/\s+/g,'').toLowerCase();
    }

    function grade(it, userAns, targetEl){
      const ok = normalize(userAns) === normalize(it.answer);
      if(targetEl){ targetEl.classList.add(ok? 'correct':'wrong'); }
      if(it.input){
        // no visual here; handled in submit
      } else {
        if(ok) session.correct++; else { session.wrong++; pushWrong(it, userAns); }
        setTimeout(()=>nextQ(), 220);
      }
      saveState();
    }

    function submitInput(){
      const it = session.items[session.idx];
      const val = $('#answer').value;
      const ok = normalize(val) === normalize(it.answer);
      if(ok){ session.correct++; flashMsg('정답!', 'ok'); }
      else { session.wrong++; flashMsg(`오답 · 정답: ${it.answer}`, 'danger'); pushWrong(it, val); }
      saveState();
      nextQ();
    }

    function nextQ(){
      if(session.idx < session.items.length-1){ session.idx++; renderQ(); }
      else if(session.mode==='exam'){ finishExam(); }
      else { flashMsg('끝! 다음 세트로 시작하거나 모드를 바꿔보세요.', 'ok'); }
    }
    function prevQ(){ if(session.idx>0){ session.idx--; renderQ(); }}

    function finishExam(){
      session.finished = true;
      const total = session.items.length;
      const score = Math.round(100*session.correct/Math.max(1,total));
      $('#score').textContent = `${session.correct} / ${total}점 (${score}점)`;
      $('#missed').innerHTML = buildMissedHtml();
      $('#result').style.display='block';
      saveState();
      window.scrollTo({top:0, behavior:'smooth'});
    }

    function buildMissedHtml(){
      const wrongs = getWrongLog();
      if(!wrongs.length) return '<p>오답이 없습니다. 훌륭해요! 🎉</p>';
      return '<ol>' + wrongs.map(w=>`<li><b>${w.prompt}</b> → 정답 <span class="kbd">${w.answer}</span> <span class="muted">(유형: ${w.type})</span></li>`).join('') + '</ol>';
    }

    function pushWrong(it, userAns){
      const log = getWrongLog();
      log.push({type:it.type, prompt:it.prompt, answer:it.answer, your:userAns, ts:Date.now()});
      localStorage.setItem('n4_wrong', JSON.stringify(log.slice(-300))); // 최근 300개만 유지
      renderReview();
    }
    function getWrongLog(){
      try { return JSON.parse(localStorage.getItem('n4_wrong')||'[]'); } catch(e){ return [] }
    }

    function renderReview(){
      const list = getWrongLog().slice().reverse();
      const box = $('#reviewList');
      if(!box) return;
      if(!list.length){ box.innerHTML = '<p class="muted">오답이 아직 없어요.</p>'; return; }
      box.innerHTML = list.map((w,i)=>{
        return `<details><summary>${i+1}. <b>${w.prompt}</b> → <span class="kbd">${w.answer}</span> <span class="muted">(${w.type})</span></summary>
        <div class="small muted">나의 답: ${w.your||'-'} · ${new Date(w.ts).toLocaleString()}</div>
        <div style="margin-top:6px"><button class="btn alt small" data-retry='${JSON.stringify(w).replace(/'/g,"&apos;")}' onclick="retryOne(this)">이 유형으로 다시 풀기</button></div>
        </details>`
      }).join('');
    }

    window.retryOne = (btn)=>{
      try{
        const w = JSON.parse(btn.getAttribute('data-retry'));
        // 해당 prompt/answer/type에 맞는 새로운 항목 구성
        let i = lexicon.findIndex(v=> v.jp===w.prompt || v.ko===w.prompt);
        if(i<0){ i = 0; }
        let item = makeItem(w.type, i);
        item.prompt = w.prompt; // prompt 고정
        item.answer = w.answer; // 정답 고정
        session = {idx:0, items:[item], mode:'practice', correct:0, wrong:0, finished:false};
        $('#result').style.display='none';
        $('#finish').style.display='none';
        renderQ();
        flashMsg('오답 한 문제 재도전!', 'warn');
      }catch(e){ console.warn(e) }
    }

    function saveState(){ localStorage.setItem('n4_session', JSON.stringify(session)); }
    function loadState(){ try { const s = JSON.parse(localStorage.getItem('n4_session')||'null'); if(s){ session=s; } }catch(e){} }

    function flashMsg(txt, kind='alt'){
      const b = document.createElement('div');
      b.textContent = txt;
      b.style.position='fixed'; b.style.right='16px'; b.style.bottom='16px';
      b.style.padding='10px 14px'; b.style.borderRadius='12px'; b.style.zIndex='9999';
      b.style.color = '#061224';
      b.style.fontWeight = '800';
      b.style.letterSpacing = '.3px';
      const bg = {ok:'var(--ok)', danger:'var(--danger)', warn:'var(--yellow)', alt:'var(--accent)'}[kind]||'var(--accent)';
      b.style.background = bg;
      document.body.appendChild(b);
      setTimeout(()=>{ b.style.transition='all .5s'; b.style.opacity='0'; b.style.transform='translateY(10px)'; }, 1200);
      setTimeout(()=> b.remove(), 1800);
    }

    // ---- Events
    $$('#start, #next, #prev, #finish, #shuffle, #reset, #reveal, #submit').forEach(btn=>{
      if(!btn) return;
      btn.addEventListener('click', (e)=>{
        const id = e.target.id;
        if(id==='start') startSession();
        if(id==='next') nextQ();
        if(id==='prev') prevQ();
        if(id==='finish') finishExam();
        if(id==='shuffle'){ lexicon = shuffle(lexicon); buildBank(); flashMsg('단어 순서 셔플 완료'); renderLexicon(); }
        if(id==='reset'){ localStorage.clear(); flashMsg('로컬 기록이 초기화되었습니다', 'danger'); renderReview(); }
        if(id==='reveal'){ const it=session.items[session.idx]; flashMsg('정답: '+it.answer, 'warn'); }
        if(id==='submit'){ submitInput(); }
      })
    });

    $$('#qa').forEach(box=> box.addEventListener('keydown', (e)=>{ if(e.key==='Enter'){ const it=session.items[session.idx]; if(it?.input) submitInput(); } }))

    $$('[data-mode]').forEach(b=>{
      b.addEventListener('click', ()=>{
        $$('[data-mode]').forEach(x=>x.classList.remove('active'));
        b.classList.add('active');
        flashMsg(`모드: ${b.dataset.mode==='practice'?'연습':'시험'}`);
      })
    });

    $('#reviewBtn').addEventListener('click', ()=>{
      $('#review').classList.toggle('active');
      renderReview();
    })

    $('#exportLex').addEventListener('click', ()=>{
      const blob = new Blob([JSON.stringify(lexicon, null, 2)], {type:'application/json'});
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'jlpt-n4-lexicon.json';
      a.click();
    });

    $('#importLexFile').addEventListener('change', (ev)=>{
      const f = ev.target.files?.[0];
      if(!f) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const data = JSON.parse(reader.result);
          if(Array.isArray(data) && data[0]?.jp && data[0]?.ko){
            lexicon = data; buildBank(); renderLexicon(); flashMsg('단어장 교체 완료', 'ok');
          } else { alert('형식 오류: [{jp, read, ko}, ...] 형태의 JSON이 필요합니다.'); }
        } catch(e){ alert('JSON 파싱 오류: '+e.message); }
      };
      reader.readAsText(f);
    });

    function renderLexicon(){
      const list = $('#lexList');
      $('#lexCount').textContent = `단어 수: ${lexicon.length}개 · 문제은행: ${(localStorage.getItem('n4_bank_size')||bank.length)}문항 자동 생성`;
      list.innerHTML = lexicon.map((w,i)=>`<li>${i+1}. <b>${w.jp}</b>（${w.read}） — ${w.ko}</li>`).join('');
    }

    // ---- Init
    buildBank();
    loadState();
    renderQ();
    renderLexicon();
  </script>
</body>
</html>
