[index (3).html](https://github.com/user-attachments/files/36069495/index.3.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>익명 예절 대화방</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Jua&family=Gowun+Dodum&display=swap" rel="stylesheet">
<style>
/* VOICE 다정하고 또렷한 교실 게시판 / IDEA 쪽지를 주고받는 우체통 / PICTURE 말풍선 대화창과 봉투
   COLOUR 우체통 빨강 + 크림 종이 + 하늘색 말풍선 / TYPE Jua 제목, Gowun Dodum 본문 / LAYOUT 한 열 카드, 선생님 화면은 넓은 격자 */
:root{color-scheme:light dark;--bg:light-dark(#fff8ec,#1d1a16);--card:light-dark(#ffffff,#2a2621);--ink:light-dark(#2b2118,#f5ede2);--soft:light-dark(#7a6a5a,#bfb2a3);--red:#e2483d;--red2:light-dark(#ffe3df,#4a2522);--sky:light-dark(#dff0ff,#20384d);--line:light-dark(#efe3d0,#3c362f);--ok:#1f9d6b}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.55 "Gowun Dodum",system-ui,sans-serif;overflow-x:clip}
h1,h2,h3,.jua{font-family:Jua,"Gowun Dodum",sans-serif;font-weight:400;line-height:1.15;margin:0}
button,input,textarea{font:inherit;color:inherit}
input,textarea{width:100%;font-size:18px;padding:12px 14px;border:2px solid var(--line);border-radius:14px;background:var(--card)}
input:focus,textarea:focus,button:focus-visible{outline:3px solid #f6a623;outline-offset:2px}
.btn{min-height:48px;padding:10px 20px;border:0;border-radius:14px;background:var(--red);color:#fff;font-family:Jua,sans-serif;font-size:19px;cursor:pointer}
.btn.ghost{background:var(--card);color:var(--ink);border:2px solid var(--line)}
.btn:disabled{opacity:.45;cursor:not-allowed}
.wrap{max-width:640px;margin:0 auto;padding:20px 16px 40px}
.card{background:var(--card);border:2px solid var(--line);border-radius:22px;padding:22px}
.err{color:var(--red);min-height:1.4em;font-size:15px;margin-top:6px}
.muted{color:var(--soft);font-size:15px}
.hidden{display:none!important}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
.top{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:12px 16px;background:var(--red);color:#fff}
.top h1{font-size:22px}.top a{color:#fff;font-size:14px;opacity:.85}
.steps{display:flex;gap:6px;flex-wrap:wrap;margin:0 0 16px}
.steps span{font-size:13px;padding:4px 10px;border-radius:99px;background:var(--line);color:var(--soft)}
.steps span.on{background:var(--red);color:#fff}
.field{margin:14px 0}.field label{display:block;font-family:Jua;font-size:19px;margin-bottom:6px}
.hero{text-align:center;padding:30px 10px}
.hero h2{font-size:30px;margin-bottom:8px}
.dots{display:inline-flex;gap:8px;margin-top:18px}.dots i{width:12px;height:12px;border-radius:50%;background:var(--red);animation:b 1.2s infinite}
.dots i:nth-child(2){animation-delay:.2s}.dots i:nth-child(3){animation-delay:.4s}
@keyframes b{0%,80%,100%{transform:scale(.6);opacity:.4}40%{transform:scale(1);opacity:1}}
</style>
<div id="net" class="hidden" role="status" style="position:fixed;left:50%;bottom:16px;transform:translateX(-50%);z-index:9;background:#2b2118;color:#fff;padding:10px 16px;border-radius:12px;font-size:15px">연결이 잠시 불안정해요. 다시 연결하는 중…</div>
<header class="top"><h1>💬 익명 예절 대화방</h1><a href="#teacher" id="modeLink">선생님 화면</a></header>

<!-- 학생 화면 -->
<main id="student" class="wrap">
  <div class="steps" id="steps"></div>

  <section id="sJoin" class="card">
    <h2 style="font-size:28px">대화방에 들어가요</h2>
    <p class="muted">본명은 선생님만 볼 수 있어요. 친구들에게는 닉네임만 보여요.</p>
    <form id="fJoin">
      <div class="field"><label for="jCode">방 코드</label><input id="jCode" inputmode="numeric" maxlength="6" placeholder="예: 382519" autocomplete="off"></div>
      <div class="field"><label for="jName">내 이름 (또는 번호)</label><input id="jName" maxlength="10" placeholder="예: 김하늘" autocomplete="off"></div>
      <button class="btn" style="width:100%">들어가기</button>
      <div class="err" id="eJoin"></div>
    </form>
  </section>

  <section id="sNick" class="card hidden">
    <h2 style="font-size:28px">닉네임을 지어요</h2>
    <p class="muted">친구들은 이 닉네임만 보게 돼요. 내 이름이나 친구 이름을 쓰지 말고, 듣기 좋은 닉네임을 지어 봐요.</p>
    <form id="fNick">
      <div class="field"><label for="nNick">닉네임 (1~10글자)</label><input id="nNick" maxlength="10" placeholder="예: 반짝이는별" autocomplete="off"></div>
      <button class="btn" style="width:100%">이 닉네임으로 할래요</button>
      <div class="err" id="eNick"></div>
    </form>
  </section>

  <section id="sWait" class="card hero hidden">
    <h2 id="wTitle">잠깐 기다려요</h2>
    <p id="wText" class="muted"></p>
    <div class="dots"><i></i><i></i><i></i></div>
  </section>
</main>

<style>
#sChat{display:flex;flex-direction:column;height:calc(100dvh - 56px);max-width:720px;margin:0 auto;padding:12px 12px 14px}
.chead{background:var(--card);border:2px solid var(--line);border-radius:18px;padding:12px 14px}
.chead .row{display:flex;justify-content:space-between;align-items:center;gap:10px}
.topic{font-family:Jua;font-size:21px}
.timer{font-family:Jua;font-size:26px;color:var(--red);font-variant-numeric:tabular-nums;white-space:nowrap}
.mates{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px}
.mates span{font-size:14px;padding:3px 10px;border-radius:99px;background:var(--sky)}
.mates span.me{background:var(--red);color:#fff}
.tips{font-size:13px;color:var(--soft);margin-top:6px}
.msgs{flex:1;overflow-y:auto;padding:14px 4px;display:flex;flex-direction:column;gap:10px}
.m{max-width:80%;align-self:flex-start}.m .who{font-size:13px;color:var(--soft);margin:0 6px 2px}
.m .bub{background:var(--sky);padding:9px 14px;border-radius:18px 18px 18px 6px;overflow-wrap:anywhere;white-space:pre-wrap}
.m.mine{align-self:flex-end;text-align:right}.m.mine .bub{background:var(--red);color:#fff;border-radius:18px 18px 6px 18px;text-align:left}
.sys{align-self:center;font-size:14px;color:var(--soft);background:var(--line);padding:4px 12px;border-radius:99px}
.send{display:flex;gap:8px}.send input{flex:1}
</style>
<section id="sChat" class="hidden">
  <div class="chead">
    <div class="row"><div class="topic" id="cTopic"></div><div class="timer" id="cTimer">7:00</div></div>
    <div id="cPeekRow" class="hidden" style="margin-top:6px"><button class="peek" id="cPeek" type="button">내 역할 살짝 보기</button></div>
    <div class="mates" id="cMates"></div>
    <div class="tips">바른 말 · 끝까지 읽고 답하기 · 친구 의견 존중하기 · 줄임말·욕설 쓰지 않기</div>
  </div>
  <div class="msgs" id="cMsgs" aria-live="polite"></div>
  <form class="send" id="fSend"><input id="cInput" maxlength="200" placeholder="예쁜 말로 이야기해 봐요" autocomplete="off"><button class="btn">보내기</button></form>
  <div class="err" id="eSend"></div>
</section>

<style>
.pick{display:flex;flex-wrap:wrap;gap:8px}
.pick label{cursor:pointer}
.pick input{position:absolute;opacity:0;width:1px;height:1px}
.pick span{display:inline-block;min-height:44px;padding:10px 16px;border-radius:14px;border:2px solid var(--line);background:var(--card)}
.pick input:checked+span{border-color:var(--red);background:var(--red2);font-weight:700}
.pick input:focus-visible+span{outline:3px solid #f6a623}
.env{display:block;width:100%;border:0;background:none;cursor:pointer;padding:0}
.env svg{width:min(320px,80%);height:auto;animation:w 2.4s ease-in-out infinite}
@keyframes w{0%,100%{transform:rotate(-3deg)}50%{transform:rotate(3deg)}}
.note{background:var(--card);border:2px dashed var(--red);border-radius:18px;padding:16px;margin-top:12px;text-align:left}
.tag{display:inline-block;font-size:15px;padding:4px 12px;margin:3px 4px 3px 0;border-radius:99px;background:var(--red2)}
</style>
<style>
.role{border-radius:22px;padding:26px 20px;text-align:center}
.role.maf{background:#2b1d2e;color:#fff;border:3px solid #9b5de5}
.role.cit{background:var(--sky);border:3px solid #4da3ff}
.role h2{font-size:32px;margin:6px 0 10px}
.role ul{text-align:left;margin:12px auto;max-width:420px;padding-left:20px}
.role .warn{background:#fff3;border-radius:12px;padding:8px 12px;font-size:15px;margin-top:10px}
.bar{display:flex;align-items:center;gap:10px;margin:6px 0}.bar b{width:7em;text-align:right;font-weight:400;overflow-wrap:anywhere}
.bar i{display:block;height:26px;border-radius:8px;background:var(--line);min-width:4px}.bar i.maf{background:#9b5de5}.bar span{white-space:nowrap}
.peek{border:0;background:#9b5de5;color:#fff;border-radius:99px;padding:4px 12px;font-size:13px;cursor:pointer;min-height:30px}
</style>
<main id="sPraiseWrap" class="wrap hidden">
  <section id="sRole" class="card hero hidden">
    <div id="roClosed">
      <h2>✉️ 역할 봉투가 왔어요!</h2>
      <p class="muted">옆 친구가 보지 않게 화면을 가리고 봉투를 열어요</p>
      <button class="env" id="roEnv" aria-label="역할 봉투 열기"><svg viewBox="0 0 200 140"><rect x="10" y="20" width="180" height="110" rx="12" fill="#fff" stroke="#9b5de5" stroke-width="4"/><path d="M14 26 L100 88 L186 26" fill="#efe4ff" stroke="#9b5de5" stroke-width="4" stroke-linejoin="round"/><circle cx="100" cy="70" r="14" fill="#9b5de5"/><text x="100" y="76" text-anchor="middle" font-size="18" fill="#fff">?</text></svg></button>
    </div>
    <div id="roOpen" class="hidden"></div>
  </section>
  <section id="sVote" class="card hidden">
    <h2 style="font-size:28px">마피아는 누구일까요? 🔍</h2>
    <p class="muted">대화 예절을 일부러 지키지 않은 친구를 한 명 골라요.</p>
    <form id="fVote">
      <div class="field"><label>마피아라고 생각하는 친구</label><div class="pick" id="vWho"></div></div>
      <div class="field"><label>어떤 예절을 안 지켰나요? (골라도 되고 안 골라도 돼요)</label><div class="pick" id="vItems"></div></div>
      <button class="btn" style="width:100%">이 친구로 지목하기</button>
      <div class="err" id="eVote"></div>
    </form>
  </section>
  <section id="sPraise" class="card">
    <h2 style="font-size:28px">예절을 가장 잘 지킨 친구는?</h2>
    <p class="muted">한 명만 골라요. 누가 보냈는지는 친구에게 비밀이에요.</p>
    <form id="fPraise">
      <div class="field"><label>친구 닉네임</label><div class="pick" id="pWho"></div></div>
      <div class="field"><label>어떤 예절을 잘 지켰나요? (여러 개 골라도 돼요)</label><div class="pick" id="pItems"></div></div>
      <div class="field"><label for="pNote">더 하고 싶은 말 (안 써도 돼요)</label><textarea id="pNote" rows="2" maxlength="150" placeholder="예: 내 말을 끝까지 읽고 답해 줘서 고마웠어!"></textarea></div>
      <button class="btn" style="width:100%">비밀 칭찬 보내기 💌</button>
      <div class="err" id="ePraise"></div>
    </form>
  </section>
  <section id="sReveal" class="card hero hidden">
    <div id="rClosed">
      <h2>💌 비밀 메세지가 왔어요!</h2>
      <p class="muted">봉투를 눌러서 열어 봐요</p>
      <button class="env" id="rEnv" aria-label="비밀 메세지 열기"><svg viewBox="0 0 200 140"><rect x="10" y="20" width="180" height="110" rx="12" fill="#fff" stroke="#e2483d" stroke-width="4"/><path d="M14 26 L100 88 L186 26" fill="#ffe3df" stroke="#e2483d" stroke-width="4" stroke-linejoin="round"/><path d="M100 60c-8-12-26-6-20 8 3 7 20 18 20 18s17-11 20-18c6-14-12-20-20-8z" fill="#e2483d"/></svg></button>
    </div>
    <div id="rOpen" class="hidden"></div>
  </section>
</main>

<!-- 선생님 화면 -->
<style>
#tMode .btn.sel{background:var(--red);color:#fff;border-color:var(--red)}#tMode .btn{font-size:16px;min-height:40px;padding:6px 14px}
#teacher{max-width:1240px;margin:0 auto;padding:18px max(3vw,14px) 40px}
.tgrid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.6fr);gap:18px;align-items:start}
@media(max-width:900px){.tgrid{grid-template-columns:minmax(0,1fr)}}
.codebox{display:flex;flex-wrap:wrap;gap:18px;align-items:center;justify-content:space-between}
.code{font-family:Jua;font-size:clamp(44px,7vw,72px);letter-spacing:.08em;color:var(--red);line-height:1}
.phase{display:flex;gap:6px;flex-wrap:wrap}.phase span{padding:6px 12px;border-radius:99px;background:var(--line);font-size:14px;color:var(--soft)}
.phase span.on{background:var(--red);color:#fff}
.ctrl{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:14px}
.big{font-family:Jua;font-size:30px;font-variant-numeric:tabular-nums}
table{width:100%;border-collapse:collapse;font-size:15px}
th,td{text-align:left;padding:7px 6px;border-bottom:1px solid var(--line)}
th{font-weight:400;color:var(--soft);font-size:13px}
.on-dot{display:inline-block;width:9px;height:9px;border-radius:50%;background:#bbb;margin-right:6px}
.on-dot.ok{background:var(--ok)}
.x{border:0;background:none;color:var(--soft);cursor:pointer;min-height:32px}
.groups{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px}
.g{background:var(--card);border:2px solid var(--line);border-radius:16px;padding:12px;display:flex;flex-direction:column;max-height:360px}
.g h3{font-size:18px}.g .gt{font-size:13px;color:var(--soft);margin:2px 0 6px}
.g .gl{overflow-y:auto;flex:1;font-size:14px}
.g .gl p{margin:4px 0;overflow-wrap:anywhere}.g .gl b{font-weight:700}.g .gl small{color:var(--soft)}
h2.sec{font-size:22px;margin:22px 0 10px}
details{margin-top:12px}summary{cursor:pointer;color:var(--soft);font-size:15px}
</style>
<main id="teacher" class="hidden">
  <section id="tLogin" class="card" style="max-width:560px;margin:20px auto">
    <h2 style="font-size:28px">선생님 화면</h2>
    <p class="muted">새 방을 만들면 6자리 방 코드가 나와요. 방과 기록은 만든 지 24시간이 지나면 자동으로 지워져요. 비밀번호는 이 방을 관리할 때만 써요.</p>
    <div class="field"><label for="tPin">선생님 비밀번호 (4자 이상)</label><input id="tPin" type="password" autocomplete="off"></div>
    <div class="ctrl"><button class="btn" id="tNew">새 방 만들기</button></div>
    <details><summary>이미 만든 방으로 들어가기</summary>
      <div class="field"><label for="tCode">방 코드</label><input id="tCode" inputmode="numeric" maxlength="6"></div>
      <button class="btn ghost" id="tOpen">들어가기</button>
    </details>
    <div class="err" id="eT"></div>
  </section>

  <div id="tDash" class="hidden">
    <section class="card codebox">
      <div><div class="muted">학생들이 입력할 방 코드</div><div class="code" id="tCodeBig"></div><div class="muted" id="tRound"></div></div>
      <div style="flex:1;min-width:260px">
        <div class="ctrl" id="tMode" style="margin:0 0 12px"><span class="muted">다음 매칭 모드</span><button class="btn ghost" data-m="praise">💌 칭찬 모드 (2~3명)</button><button class="btn ghost" data-m="mafia">😈 마피아 모드 (4~5명)</button></div>
        <div class="phase" id="tPhase"></div>
        <div class="ctrl" id="tCtrl"></div>
        <div class="err" id="eT2"></div>
      </div>
    </section>

    <div class="tgrid">
      <section>
        <h2 class="sec">학생 <span class="muted" id="tCount"></span></h2>
        <div class="card" style="padding:10px 14px;overflow-x:auto">
          <table><thead><tr><th>본명</th><th>닉네임</th><th>모둠</th><th>역할</th><th>완료</th><th></th></tr></thead><tbody id="tPlayers"></tbody></table>
        </div>
        <details><summary>대화 주제 목록 고치기 (한 줄에 하나, 모둠마다 랜덤)</summary>
          <textarea id="tTopics" rows="9" style="margin-top:8px;font-size:15px"></textarea></details>
        <details><summary>칭찬을 못 받은 친구에게 보여 줄 선생님 응원 메시지</summary>
          <textarea id="tCheer" rows="3" style="margin-top:8px;font-size:15px"></textarea>
          <button class="btn ghost" id="tCheerSave" style="margin-top:6px">저장</button></details>
        <div class="card" style="margin-top:18px;border-color:var(--red2)">
          <h3 style="font-size:19px">우리 반 기록 지우기</h3>
          <p class="muted" style="margin:6px 0 10px">이 방의 학생 명단, 대화, 칭찬, 투표 기록을 모두 지우고 방을 닫아요. 지운 기록은 되돌릴 수 없어요. 누르지 않아도 24시간이 지나면 자동으로 지워져요.</p>
          <button class="btn" id="tDel" style="background:#8c2a22">기록 모두 지우기</button>
        </div>
      </section>
      <section>
        <h2 class="sec">모둠별 실시간 대화</h2>
        <div class="groups" id="tGroups"><p class="muted">매칭을 시작하면 모둠별 대화가 여기에 보여요.</p></div>
        <h2 class="sec" id="tResTitle">비밀 칭찬 (선생님만 보여요)</h2>
        <div class="card" style="padding:10px 14px;overflow-x:auto"><table><thead id="tResHead"><tr><th>보낸 친구</th><th>받은 친구</th><th>칭찬한 예절</th><th>하고 싶은 말</th></tr></thead><tbody id="tPraises"><tr><td colspan="4" class="muted">아직 없어요</td></tr></tbody></table></div>
      </section>
    </div>
  </div>
</main>

<script>
{
const SB='https://oxlmwkvbgxszuhguwxif.supabase.co';
const KEY='eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im94bG13a3ZiZ3hzenVoZ3V3eGlmIiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODgyNjQ4NzYsImV4cCI6MjEwMzg0MDg3Nn0.91VC1LGKPe8MOWNbg5KfWXR5jAHZIyh4d4HXP8uz9_4';
const ITEMS=['바르고 고운 말을 썼어요','친구 말을 끝까지 읽고 답했어요','존댓말·부드러운 말투를 썼어요','친구 의견에 공감해 주었어요','주제에 맞게 이야기했어요','줄임말·욕설을 쓰지 않았어요','친구를 대화에 끼워 주었어요'];
const VIOL=['줄임말·초성만 썼어요','친구 말을 무시했어요','주제와 상관없는 말을 했어요','퉁명스러운 말투를 썼어요','같은 말을 도배했어요','대답을 안 하고 딴소리했어요','친구 말을 끊고 자기 말만 했어요'];
const MISSION=['줄임말이나 초성(ㅇㅇ, ㄱㄱ)만 쓰기','친구가 물어봐도 못 본 척하기','주제와 상관없는 이야기 꺼내기','“그래서?”, “몰라” 같은 퉁명스러운 말투 쓰기','같은 말이나 이모티콘 여러 번 보내기'];
const TOPICS=['겨울 방학에 꼭 해 보고 싶은 일','내가 제일 좋아하는 급식 메뉴와 그 이유','우리 반에 생겼으면 하는 물건이나 규칙','가장 기억에 남는 체험학습','친구에게 추천하고 싶은 책이나 영화','하루 동안 동물이 될 수 있다면 무슨 동물?','눈이 많이 오면 하고 싶은 놀이','내가 요즘 연습하고 있는 것','로봇 친구가 생긴다면 시키고 싶은 일','친구가 속상해할 때 해 줄 수 있는 말'];
const $=id=>document.getElementById(id);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const ls={get(k){try{return localStorage.getItem(k)}catch(e){return null}},set(k,v){try{localStorage.setItem(k,v)}catch(e){}},del(k){try{localStorage.removeItem(k)}catch(e){}}};
async function rpc(fn,args){
  let r;try{r=await fetch(SB+'/rest/v1/rpc/'+fn,{method:'POST',headers:{apikey:KEY,Authorization:'Bearer '+KEY,'Content-Type':'application/json'},body:JSON.stringify(args)})}catch(e){const er=new Error('인터넷 연결을 확인해 주세요.');er.status=0;throw er}
  const t=await r.text();
  if(!r.ok){let m='연결에 문제가 생겼어요. 잠시 뒤 다시 해 봐요.';try{m=JSON.parse(t).message||m}catch(e){}const er=new Error(m);er.status=r.status;throw er}
  return t?JSON.parse(t):null;
}
const flaky=e=>e.status===0||e.status===429||e.status>=500;
function net(bad){$('net').classList.toggle('hidden',!bad)}
const uid=()=>(crypto.randomUUID?crypto.randomUUID():Date.now().toString(36)+Math.random().toString(36).slice(2));
let skew=0;const now=()=>Date.now()+skew;
const mmss=ms=>{ms=Math.max(0,ms);const s=Math.ceil(ms/1000);return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')};
const shuffle=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};

/* ---------- 학생 ---------- */
const S={pid:ls.get('oe_pid'),tok:ls.get('oe_tok'),code:ls.get('oe_code'),last:0,round:null,st:null,screen:null,timer:null,poll:null,opened:false};
function steps(n){const maf=S.st&&S.st.mode==='mafia'&&S.st.phase!=='nick';$('steps').innerHTML=(maf?['본명','닉네임','역할 확인','대화하기','마피아 찾기']:['본명','닉네임','매칭','대화하기','칭찬하기']).map((s,i)=>`<span class="${i===n?'on':''}">${i+1}. ${s}</span>`).join('')}
function show(name){
  if(S.screen===name)return;S.screen=name;
  ['sJoin','sNick','sWait'].forEach(id=>$(id).classList.toggle('hidden',id!==name));
  $('student').classList.toggle('hidden',!['sJoin','sNick','sWait'].includes(name));
  $('sChat').classList.toggle('hidden',name!=='sChat');
  $('sPraiseWrap').classList.toggle('hidden',!['sPraise','sReveal','sRole','sVote'].includes(name));
  ['sPraise','sReveal','sRole','sVote'].forEach(id=>$(id).classList.toggle('hidden',id!==name));
  if(name==='sNick')setTimeout(()=>$('nNick').focus(),50);
  if(name==='sChat')setTimeout(()=>$('cInput').focus(),50);
}
function wait(title,text,step){steps(step);$('wTitle').textContent=title;$('wText').textContent=text;show('sWait')}
$('fJoin').addEventListener('submit',async e=>{e.preventDefault();$('eJoin').textContent='';
  const code=$('jCode').value.trim(),name=$('jName').value.trim();
  if(!/^\d{4,6}$/.test(code)){$('eJoin').textContent='방 코드 숫자를 입력해 주세요.';return}
  if(!name){$('eJoin').textContent='이름을 입력해 주세요.';return}
  const tok=uid();
  try{const id=await rpc('oe_join',{p_code:code,p_real:name,p_token:tok});
    Object.assign(S,{pid:id,tok,code,last:0,round:null});ls.set('oe_pid',id);ls.set('oe_tok',tok);ls.set('oe_code',code);startPoll()}
  catch(err){$('eJoin').textContent=err.message}});
$('fNick').addEventListener('submit',async e=>{e.preventDefault();$('eNick').textContent='';
  const v=$('nNick').value.trim();if(!v){$('eNick').textContent='닉네임을 입력해 주세요.';return}
  try{await rpc('oe_set_nick',{p_player:S.pid,p_token:S.tok,p_nick:v});tick()}catch(err){$('eNick').textContent=err.message}});
$('fSend').addEventListener('submit',async e=>{e.preventDefault();const v=$('cInput').value.trim();if(!v)return;$('eSend').textContent='';
  $('cInput').value='';try{await rpc('oe_send',{p_player:S.pid,p_token:S.tok,p_body:v});tick()}catch(err){$('eSend').textContent=err.message;$('cInput').value=v}});
$('fPraise').addEventListener('submit',async e=>{e.preventDefault();$('ePraise').textContent='';
  const who=document.querySelector('input[name=pw]:checked');const items=[...document.querySelectorAll('input[name=pi]:checked')].map(x=>x.value);
  if(!who){$('ePraise').textContent='칭찬할 친구를 골라 주세요.';return}
  if(!items.length){$('ePraise').textContent='잘 지킨 예절을 하나 이상 골라 주세요.';return}
  try{await rpc('oe_praise',{p_player:S.pid,p_token:S.tok,p_to_nick:who.value,p_items:items,p_note:$('pNote').value});tick()}catch(err){$('ePraise').textContent=err.message}});
$('rEnv').addEventListener('click',()=>{S.opened=true;renderReveal()});
function roleCard(){const m=S.st.is_mafia;
  return m?`<div class="role maf"><div style="font-size:54px">😈</div><h2>당신은 마피아입니다</h2><p>대화하는 동안 <b>일부러</b> 대화 예절을 지키지 마세요. 친구들에게 들키지 않게 조금씩 해야 해요!</p><p style="margin:0">이런 미션 중에 골라서 해 봐요</p><ul>${MISSION.map(x=>`<li>${esc(x)}</li>`).join('')}</ul><div class="warn">⚠️ 욕설, 놀리는 말, 외모 이야기, 친구의 진짜 이름 말하기는 마피아도 절대 안 돼요.</div></div>`
   :`<div class="role cit"><div style="font-size:54px">😊</div><h2>당신은 마피아가 아닙니다</h2><p>대화 예절을 잘 지키면서 이야기해요.<br>그리고 <b>예절을 일부러 안 지키는 친구</b>가 누구인지 잘 살펴봐요!</p></div>`}
$('roEnv').addEventListener('click',()=>{S.roleOpen=true;$('roClosed').classList.add('hidden');const o=$('roOpen');o.classList.remove('hidden');
  o.innerHTML=roleCard()+`<button class="btn" id="roOk" style="width:100%;margin-top:16px">확인했어요 (화면 가리기)</button>`;
  $('roOk').addEventListener('click',async()=>{try{await rpc('oe_seen_role',{p_player:S.pid,p_token:S.tok});tick()}catch(err){}})});
$('cPeek').addEventListener('click',()=>{const b=$('cPeek');b.textContent=S.st.is_mafia?'😈 나는 마피아! (미션 수행 중)':'😊 나는 마피아가 아니에요';setTimeout(()=>b.textContent='내 역할 살짝 보기',2500)});
$('fVote').addEventListener('submit',async e=>{e.preventDefault();$('eVote').textContent='';
  const who=document.querySelector('input[name=vw]:checked');const items=[...document.querySelectorAll('input[name=vi]:checked')].map(x=>x.value);
  if(!who){$('eVote').textContent='마피아라고 생각하는 친구를 골라 주세요.';return}
  try{await rpc('oe_vote',{p_player:S.pid,p_token:S.tok,p_to_nick:who.value,p_items:items});tick()}catch(err){$('eVote').textContent=err.message}});
function renderMafia(){
  const st=S.st,r=st.result;show('sReveal');steps(4);$('rClosed').classList.add('hidden');$('rOpen').classList.remove('hidden');
  if(!r){$('rOpen').innerHTML='<h2>결과를 불러오는 중…</h2>';return}
  const votes=r.votes||[],max=Math.max(1,...votes.map(v=>v.count)),top=votes.filter(v=>v.count===max&&v.count>0);
  const caught=top.length===1&&top[0].mafia;
  $('rOpen').innerHTML=`<div style="font-size:54px">${caught?'🎉':'😈'}</div><h2>마피아는 “${esc(r.mafia_nick||'?')}”였어요!</h2>
    <p class="jua" style="font-size:22px;margin:8px 0 16px;color:${caught?'var(--ok)':'#9b5de5'}">${caught?'우리 모둠이 마피아를 찾았어요!':'마피아가 들키지 않았어요!'}</p>
    ${st.is_mafia?`<div class="note" style="border-color:#9b5de5"><p style="margin:0">미션 끝! 이제 마피아 역할은 끝났어요. 다음 판에는 예절 지키기 모드로 돌아와요 🙂</p></div>`:''}
    <div style="text-align:left;margin-top:16px"><p class="muted" style="margin:0 0 6px">받은 표</p>${votes.map(v=>`<div class="bar"><b>${esc(v.nick)}${v.mafia?' 😈':''}</b><i class="${v.mafia?'maf':''}" style="width:${v.count/max*60}%"></i><span>${v.count}표</span></div>`).join('')}</div>
    ${(r.items||[]).length?`<div style="text-align:left;margin-top:16px"><p class="muted" style="margin:0 0 6px">친구들이 알아챈 마피아의 행동</p>${r.items.map(i=>`<span class="tag">${esc(i.item)} ${i.count}</span>`).join('')}</div>`:''}
    <p class="muted" style="margin-top:16px">선생님이 다음 판을 열 때까지 기다려요</p>`;
}

function addMsgs(list){
  const box=$('cMsgs');const near=box.scrollHeight-box.scrollTop-box.clientHeight<80;
  for(const m of list){if(m.id<=S.last)continue;S.last=m.id;
    const d=document.createElement('div');d.className='m'+(m.mine?' mine':'');
    const w=document.createElement('div');w.className='who';w.textContent=m.mine?'나 ('+m.nick+')':m.nick;
    const b=document.createElement('div');b.className='bub';b.textContent=m.body;d.append(w,b);box.append(d)}
  if(near||list.some(m=>m.mine))box.scrollTop=box.scrollHeight;
}
function renderReveal(){
  const st=S.st;show('sReveal');steps(4);
  $('rClosed').classList.toggle('hidden',S.opened);$('rOpen').classList.toggle('hidden',!S.opened);
  if(!S.opened)return;
  const rec=st.received||[];
  if(rec.length){
    $('rOpen').innerHTML=`<h2>${esc(st.nick)}에게 온 비밀 칭찬 ${rec.length}개</h2><p class="muted">누가 보냈는지는 비밀이에요 🤫</p>`+
      rec.map(p=>`<div class="note">${(p.items||[]).map(i=>`<span class="tag">${esc(i)}</span>`).join('')}${p.note?`<p style="margin:10px 0 0">“${esc(p.note)}”</p>`:''}</div>`).join('')+
      `<p class="muted" style="margin-top:16px">선생님이 다음 판을 열 때까지 기다려요</p>`;
  }else{
    $('rOpen').innerHTML=`<h2>선생님이 보내는 응원</h2><div class="note"><p style="margin:0">${esc(st.cheer)}</p></div><p class="muted" style="margin-top:16px">선생님이 다음 판을 열 때까지 기다려요</p>`;
  }
}
function render(){
  const st=S.st;if(!st)return;
  if(S.round!==st.round){S.round=st.round;S.last=0;S.opened=false;S.screen=null;S.roleOpen=false;$('cMsgs').innerHTML='';$('nNick').value='';$('pNote').value='';$('pWho').innerHTML='';$('vWho').innerHTML='';$('roClosed').classList.remove('hidden');$('roOpen').classList.add('hidden');}
  const inGroup=st.group_no!=null&&(st.mates||[]).length>1;
  if(st.phase==='nick'){
    if($('cMsgs').childElementCount){$('cMsgs').innerHTML='';$('pWho').innerHTML=''}
    if(!st.nick)return steps(1),show('sNick');
    return wait('“'+st.nick+'” 준비 완료!',`선생님이 모둠을 매칭할 때까지 기다려요. 지금 ${st.waiting}명이 준비했어요.`,2);
  }
  if(st.phase==='role'){
    if(!inGroup)return wait('이번 판은 쉬어 가요','매칭이 끝난 뒤에 들어왔어요. 다음 판에 함께해요!',2);
    if(st.role_seen)return wait('역할을 확인했어요 🤫','선생님이 대화를 시작할 때까지 기다려요. 내 역할은 비밀!',2);
    steps(2);if(S.screen!=='sRole'){show('sRole');if(!S.roleOpen){$('roClosed').classList.remove('hidden');$('roOpen').classList.add('hidden')}}return;
  }
  if(st.phase==='chat'){
    if(!inGroup)return wait('이번 판은 쉬어 가요','매칭이 끝난 뒤에 들어왔어요. 다음 판에 함께해요!',2);
    steps(3);
    if(S.screen!=='sChat'){$('cTopic').textContent='주제: '+st.topic;$('cPeekRow').classList.toggle('hidden',st.mode!=='mafia');
      $('cMates').innerHTML=st.mates.map(m=>`<span class="${m.me?'me':''}">${esc(m.nick)}${m.me?' (나)':''}</span>`).join('');
      if(!$('cMsgs').childElementCount){const s=document.createElement('div');s.className='sys';s.textContent='모둠이 정해졌어요! 먼저 인사를 건네 볼까요?';$('cMsgs').append(s)}}
    show('sChat');addMsgs(st.messages||[]);return;
  }
  if(st.phase==='praise'){
    if(!inGroup)return wait('칭찬 시간이에요','이번 판은 친구들이 칭찬하는 동안 기다려요.',4);
    if(st.praised)return wait('칭찬을 보냈어요 💌','다른 친구들이 칭찬을 다 보내면 비밀 메세지를 열 수 있어요.',4);
    if(!$('pWho').childElementCount){
      $('pWho').innerHTML=st.mates.filter(m=>!m.me).map(m=>`<label><input type="radio" name="pw" value="${esc(m.nick)}"><span>${esc(m.nick)}</span></label>`).join('');
      $('pItems').innerHTML=ITEMS.map(i=>`<label><input type="checkbox" name="pi" value="${esc(i)}"><span>${esc(i)}</span></label>`).join('');}
    steps(4);return show('sPraise');
  }
  if(st.phase==='vote'){
    if(!inGroup)return wait('마피아 찾기 시간','이번 판은 친구들이 투표하는 동안 기다려요.',4);
    if(st.voted)return wait('지목을 마쳤어요 🔍','모둠 친구들이 다 고르면 결과가 공개돼요.',4);
    if(!$('vWho').childElementCount){
      $('vWho').innerHTML=st.mates.filter(m=>!m.me).map(m=>`<label><input type="radio" name="vw" value="${esc(m.nick)}"><span>${esc(m.nick)}</span></label>`).join('');
      $('vItems').innerHTML=VIOL.map(i=>`<label><input type="checkbox" name="vi" value="${esc(i)}"><span>${esc(i)}</span></label>`).join('');}
    steps(4);return show('sVote');
  }
  if(st.phase==='reveal'){if(!inGroup)return wait('결과 발표 시간','선생님이 다음 판을 열 때까지 기다려요.',4);
    if(st.mode==='mafia'){if(S.screen!=='sReveal'||!$('rOpen').dataset.m){renderMafia();$('rOpen').dataset.m=st.result?'1':''}return}
    $('rOpen').dataset.m='';if(S.screen!=='sReveal')renderReveal();return}
}
async function tick(){
  if(!S.pid)return;
  try{const st=await rpc('oe_sync',{p_player:S.pid,p_token:S.tok,p_after:S.round===null?0:S.last,p_rev:S.round===null?null:S.rev});
    skew=new Date(st.now).getTime()-Date.now();S.fail=0;net(false);
    if(st.same)return;
    S.rev=st.rev;
    if(S.st&&S.st.round!==st.round){S.last=0}
    S.st=st;render()}
  catch(err){if(flaky(err)){S.fail=(S.fail||0)+1;if(S.fail>1)net(true);return}
    if(/접속 정보/.test(err.message)){ls.del('oe_pid');S.pid=null;clearTimeout(S.poll);steps(0);show('sJoin');$('eJoin').textContent='방이 닫혔거나 접속 정보가 없어요. 선생님께 방 코드를 다시 받아 들어와 주세요.'}}
}
function sGap(){if(document.hidden)return 10000;const ph=S.st&&S.st.phase;return ph==='chat'?1500:ph==='reveal'?4000:ph==='nick'?3000:2500}
async function sLoop(){clearTimeout(S.poll);if(!S.pid||location.hash==='#teacher')return;await tick();if(!S.pid||location.hash==='#teacher')return;
  const ms=S.fail?Math.min(20000,1500*2**S.fail):sGap();clearTimeout(S.poll);S.poll=setTimeout(sLoop,ms+Math.random()*500)}
function startPoll(){S.rev=null;sLoop();
  clearInterval(S.timer);S.timer=setInterval(()=>{const st=S.st;if(st&&st.phase==='chat'&&st.chat_ends_at){const left=new Date(st.chat_ends_at).getTime()-now();$('cTimer').textContent=mmss(left);$('cTimer').style.opacity=left<60000?(Math.floor(left/500)%2?1:.5):1}},250)}

/* ---------- 선생님 ---------- */
const T={mode:ls.get('oe_mode')==='mafia'?'mafia':'praise',code:ls.get('oe_tcode'),pin:ls.get('oe_tpin'),last:0,round:null,st:null,msgs:{},poll:null,busy:false};
$('tTopics').value=ls.get('oe_topics')||TOPICS.join('\n');
function paintMode(){$('tMode').querySelectorAll('[data-m]').forEach(b=>b.classList.toggle('sel',b.dataset.m===T.mode))}paintMode();
$('tMode').addEventListener('click',e=>{const b=e.target.closest('[data-m]');if(!b)return;T.mode=b.dataset.m;ls.set('oe_mode',T.mode);paintMode()});
$('tTopics').addEventListener('input',()=>ls.set('oe_topics',$('tTopics').value));
$('tNew').addEventListener('click',async()=>{$('eT').textContent='';const pin=$('tPin').value.trim();
  try{const code=await rpc('oe_create_room',{p_pin:pin});enterT(code,pin)}catch(err){$('eT').textContent=err.message}});
$('tOpen').addEventListener('click',()=>{$('eT').textContent='';enterT($('tCode').value.trim(),$('tPin').value.trim())});
$('tDel').addEventListener('click',async()=>{const b=$('tDel');
  if(b.dataset.sure!=='1'){b.dataset.sure='1';b.textContent='정말 지울까요? 한 번 더 누르면 지워져요';setTimeout(()=>{b.dataset.sure='';b.textContent='기록 모두 지우기'},4000);return}
  b.disabled=true;try{await rpc('oe_t_delete_room',{p_code:T.code,p_pin:T.pin});
    clearTimeout(T.poll);T.poll=null;ls.del('oe_tcode');ls.del('oe_tpin');Object.assign(T,{code:null,pin:null,st:null,rev:null,round:null,msgs:{},last:0});
    $('tDash').classList.add('hidden');$('tLogin').classList.remove('hidden');$('tPin').value='';$('tCode').value='';$('eT').textContent='우리 반 기록을 모두 지웠어요. 새 방을 만들어 다시 시작할 수 있어요.'}
  catch(err){$('eT2').textContent=err.message}finally{b.disabled=false;b.dataset.sure='';b.textContent='기록 모두 지우기'}});
$('tCheerSave').addEventListener('click',async()=>{try{await rpc('oe_t_cheer',{p_code:T.code,p_pin:T.pin,p_text:$('tCheer').value});$('tCheerSave').textContent='저장했어요';setTimeout(()=>$('tCheerSave').textContent='저장',1500)}catch(err){$('eT2').textContent=err.message}});
async function enterT(code,pin){
  try{const st=await rpc('oe_t_sync',{p_code:code,p_pin:pin,p_after:0,p_rev:null});Object.assign(T,{code,pin,last:0,round:null,msgs:{},rev:st.rev,full:Date.now(),fail:0});ls.set('oe_tcode',code);ls.set('oe_tpin',pin);
    $('tLogin').classList.add('hidden');$('tDash').classList.remove('hidden');$('tCodeBig').textContent=code;$('tCheer').value=st.cheer;applyT(st);
    tSched()}
  catch(err){$('eT').textContent=err.message}
}
async function tTick(){
  const full=Date.now()-T.full>10000;
  try{const st=await rpc('oe_t_sync',{p_code:T.code,p_pin:T.pin,p_after:T.last,p_rev:full?null:T.rev});T.fail=0;net(false);
    if(full)T.full=Date.now();
    if(st.same){skew=new Date(st.now).getTime()-Date.now();return}
    T.rev=st.rev;applyT(st)}
  catch(err){if(flaky(err)){T.fail=(T.fail||0)+1;if(T.fail>1)net(true);return}$('eT2').textContent=err.message}}
function tGap(){return T.fail?Math.min(20000,2000*2**T.fail):document.hidden?10000:(T.st&&T.st.phase==='chat')?2000:3000}
async function tLoop(){clearTimeout(T.poll);if(location.hash!=='#teacher'||!T.code)return;await tTick();if(location.hash!=='#teacher')return;clearTimeout(T.poll);T.poll=setTimeout(tLoop,tGap()+Math.random()*400)}
function tSched(){clearTimeout(T.poll);T.poll=setTimeout(tLoop,tGap())}
async function act(a){$('eT2').textContent='';try{await rpc('oe_t_action',{p_code:T.code,p_pin:T.pin,p_action:a});await tTick()}catch(err){$('eT2').textContent=err.message}}
function sizesM(n){if(n<6)return[n];const g=Math.ceil(n/5),b=Math.floor(n/g),x=n%g;return[...Array(x).fill(b+1),...Array(g-x).fill(b)]}
function sizes(n){if(n<=3)return[n];const r=n%3,k=Math.floor(n/3);if(r===0)return Array(k).fill(3);if(r===2)return[...Array(k).fill(3),2];return[...Array(k-1).fill(3),2,2]}
async function match(){
  const st=T.st;const tn=Date.now()+skew;const ps=st.players.filter(p=>p.nick&&tn-new Date(p.last_seen).getTime()<30000);if(ps.length<2){$('eT2').textContent='접속 중이고 닉네임을 정한 학생이 2명 이상이어야 해요.';return}
  const prev=new Set();const byKey={};for(const h of st.history){(byKey[h.round+'-'+h.group]??=[]).push(h.player)}
  for(const g of Object.values(byKey))for(const a of g)for(const b of g)if(a<b)prev.add(a+b);
  const maf=T.mode==='mafia';if(maf&&ps.length<3){$('eT2').textContent='마피아 모드는 3명 이상이어야 해요.';return}
  const sz=maf?sizesM(ps.length):sizes(ps.length);let best=null,bestScore=1e9;
  for(let t=0;t<400&&bestScore>0;t++){const sh=shuffle(ps.map(p=>p.id));const gs=[];let i=0;for(const s of sz){gs.push(sh.slice(i,i+s));i+=s}
    let sc=0;for(const g of gs)for(const a of g)for(const b of g)if(a<b&&prev.has(a+b))sc++;if(sc<bestScore){bestScore=sc;best=gs}}
  const pool=shuffle($('tTopics').value.split('\n').map(s=>s.trim()).filter(Boolean));if(!pool.length)pool.push('자유 주제');
  const mc={};for(const h of st.history)if(h.mafia)mc[h.player]=(mc[h.player]||0)+1;
  const rows=[];best.forEach((g,gi)=>{let m=null;if(maf){const lo=Math.min(...g.map(id=>mc[id]||0));m=shuffle(g.filter(id=>(mc[id]||0)===lo))[0]}
    g.forEach(id=>rows.push({player:id,group:gi+1,topic:pool[gi%pool.length],mafia:id===m}))});
  try{$('eT2').textContent='';await rpc('oe_t_apply_groups',{p_code:T.code,p_pin:T.pin,p_groups:rows,p_minutes:7,p_mode:T.mode});await tTick();
    if(bestScore>0)$('eT2').textContent=`인원이 적어서 지난 판 모둠과 겹치는 짝이 ${bestScore}쌍 있어요.`}
  catch(err){$('eT2').textContent=err.message}
}
function applyT(st){
  skew=new Date(st.now).getTime()-Date.now();
  if(T.round!==st.round){T.round=st.round;T.last=0;T.msgs={}}
  for(const m of st.messages){if(m.id<=T.last)continue;T.last=m.id;(T.msgs[m.group]??=[]).push(m)}
  if(st.phase==='nick')T.msgs={};
  T.st=st;
  const MF=st.mode==='mafia'&&st.phase!=='nick';
  const PH=MF?{nick:'1. 닉네임',role:'2. 역할 봉투',chat:'3. 대화 (7분)',vote:'4. 마피아 찾기',reveal:'5. 결과 공개'}:{nick:'1. 닉네임 정하기',chat:'2. 대화 (7분)',praise:'3. 칭찬하기',reveal:'4. 비밀 메세지 공개'};
  $('tRound').textContent=st.round+'번째 판';
  $('tPhase').innerHTML=Object.entries(PH).map(([k,v])=>`<span class="${k===st.phase?'on':''}">${v}</span>`).join('');
  const ps=st.players,ready=ps.filter(p=>p.nick).length,grouped=ps.filter(p=>p.group!=null),done=grouped.filter(p=>st.phase==='role'?p.role_seen:st.phase==='vote'?p.voted:p.praised).length;
  $('tCount').textContent=`${ps.length}명 접속`;
  let c='';
  if(st.phase==='nick')c=`<span class="big">${ready}</span><span class="muted">/ ${ps.length}명 닉네임 완료</span><button class="btn" data-a="match">랜덤 매칭 시작</button>`;
  if(st.phase==='role')c=`<span class="big">${done}</span><span class="muted">/ ${grouped.length}명 역할 확인</span><button class="btn" data-a="start_chat">대화 시작 (7분)</button><button class="btn ghost" data-a="quick">바로 재매칭</button>`;
  if(st.phase==='vote')c=`<span class="big">${done}</span><span class="muted">/ ${grouped.length}명 지목 완료 · <span id="tTimer2">${mmss(new Date(st.praise_ends_at).getTime()-now())}</span> 남음</span><button class="btn" data-a="reveal">결과 지금 공개</button><button class="btn ghost" data-a="quick">바로 재매칭</button>`;
  if(st.phase==='chat')c=`<span class="big" id="tTimer">${mmss(new Date(st.chat_ends_at).getTime()-now())}</span><button class="btn ghost" data-a="add_minute">1분 더</button><button class="btn ghost" data-a="end_chat">대화 끝내기</button><button class="btn ghost" data-a="quick">바로 재매칭</button>`;
  if(st.phase==='praise')c=`<span class="big">${done}</span><span class="muted">/ ${grouped.length}명 칭찬 완료 · <span id="tTimer2">${mmss(new Date(st.praise_ends_at).getTime()-now())}</span> 남음</span><button class="btn" data-a="reveal">비밀 메세지 지금 공개</button><button class="btn ghost" data-a="quick">바로 재매칭</button>`;
  if(st.phase==='reveal')c=`<span class="muted">학생들이 비밀 메세지를 열어 보고 있어요.</span><button class="btn" data-a="quick">바로 재매칭 (닉네임 그대로)</button>`;
  c+=`<button class="btn ghost" data-a="renick" title="모든 학생이 닉네임을 새로 정해요">전체 닉네임 바꾸기</button>`;
  const ck=[st.round,st.phase,ready,ps.length,done].join('|');if($('tCtrl').dataset.k!==ck){$('tCtrl').innerHTML=c;$('tCtrl').dataset.k=ck}
  const t=Date.now()+skew;
  $('tPlayers').innerHTML=ps.map(p=>`<tr><td><span class="on-dot ${t-new Date(p.last_seen).getTime()<25000?'ok':''}"></span>${esc(p.real)}</td><td>${esc(p.nick||'—')}</td><td>${p.group??'—'}</td><td>${MF&&p.mafia?'😈':''}</td><td>${(st.phase==='role'?p.role_seen:st.phase==='vote'?p.voted:p.praised)?'✔':''}</td><td><button class="x" data-kick="${esc(p.id)}" title="내보내기">✕</button></td></tr>`).join('')||'<tr><td colspan="6" class="muted">아직 아무도 들어오지 않았어요</td></tr>';
  const gs={};for(const p of grouped)(gs[p.group]??=[]).push(p);
  const gbox=$('tGroups');
  if(Object.keys(gs).length){
    const prevScroll={};gbox.querySelectorAll('.gl').forEach(el=>prevScroll[el.dataset.g]=[el.scrollTop,el.scrollHeight-el.scrollTop-el.clientHeight<40]);
    gbox.innerHTML=Object.entries(gs).sort((a,b)=>a[0]-b[0]).map(([g,m])=>`<div class="g"><h3>${g}모둠 · ${m.map(x=>(MF&&x.mafia?'😈':'')+esc(x.nick)+'<small class="muted">('+esc(x.real)+')</small>').join(', ')}</h3><div class="gt">주제: ${esc(m[0].topic)}</div><div class="gl" data-g="${g}">${(T.msgs[g]||[]).map(x=>`<p><b>${esc(x.nick)}</b><small>(${esc(x.real)})</small>: ${esc(x.body)}</p>`).join('')||'<p class="muted">아직 대화가 없어요</p>'}</div></div>`).join('');
    gbox.querySelectorAll('.gl').forEach(el=>{const p=prevScroll[el.dataset.g];el.scrollTop=(!p||p[1])?el.scrollHeight:p[0]});
  }else gbox.innerHTML='<p class="muted">매칭을 시작하면 모둠별 대화가 여기에 보여요.</p>';
  $('tResTitle').textContent=MF?'마피아 지목 (선생님만 보여요)':'비밀 칭찬 (선생님만 보여요)';
  $('tResHead').innerHTML=MF?'<tr><th>지목한 친구</th><th>지목당한 친구</th><th>알아챈 행동</th><th>정답?</th></tr>':'<tr><th>보낸 친구</th><th>받은 친구</th><th>칭찬한 예절</th><th>하고 싶은 말</th></tr>';
  if(MF){const v=st.votes||[];$('tPraises').innerHTML=v.length?v.sort((a,b)=>a.group-b.group).map(p=>`<tr><td>${esc(p.from_nick)} <small class="muted">(${esc(p.from_real)})</small></td><td>${esc(p.to_nick)} <small class="muted">(${esc(p.to_real)})</small></td><td>${(p.items||[]).map(esc).join(', ')}</td><td>${p.to_mafia?'⭕':'❌'}</td></tr>`).join(''):'<tr><td colspan="4" class="muted">아직 없어요</td></tr>';}
  else $('tPraises').innerHTML=st.praises.length?st.praises.sort((a,b)=>a.group-b.group).map(p=>`<tr><td>${esc(p.from_nick)} <small class="muted">(${esc(p.from_real)})</small></td><td>${esc(p.to_nick)} <small class="muted">(${esc(p.to_real)})</small></td><td>${(p.items||[]).map(esc).join(', ')}</td><td>${esc(p.note||'')}</td></tr>`).join(''):'<tr><td colspan="4" class="muted">아직 없어요</td></tr>';
}
$('tCtrl').addEventListener('click',e=>{const b=e.target.closest('[data-a]');if(!b||T.busy)return;T.busy=true;b.disabled=true;
  const a=b.dataset.a;
  if(a==='renick'&&b.dataset.sure!=='1'){b.dataset.sure='1';b.textContent='정말 바꿀까요? 한 번 더 누르기';T.busy=false;b.disabled=false;
    setTimeout(()=>{if(b.isConnected){b.dataset.sure='';b.textContent='전체 닉네임 바꾸기'}},3000);return}
  const run=a==='match'?match():a==='quick'?act('next_keep').then(match):act(a);
  run.finally(()=>{T.busy=false;b.disabled=false})});
$('tPlayers').addEventListener('click',async e=>{const b=e.target.closest('[data-kick]');if(!b)return;
  if(b.dataset.sure!=='1'){b.dataset.sure='1';b.textContent='정말?';setTimeout(()=>{b.dataset.sure='';b.textContent='✕'},2500);return}
  try{await rpc('oe_t_kick',{p_code:T.code,p_pin:T.pin,p_player:b.dataset.kick});tTick()}catch(err){$('eT2').textContent=err.message}});
setInterval(()=>{const st=T.st;if(!st)return;if(st.phase==='chat'&&$('tTimer'))$('tTimer').textContent=mmss(new Date(st.chat_ends_at).getTime()-now());if((st.phase==='praise'||st.phase==='vote')&&$('tTimer2'))$('tTimer2').textContent=mmss(new Date(st.praise_ends_at).getTime()-now())},500);

/* ---------- 화면 전환 ---------- */
function route(){
  const t=location.hash==='#teacher';
  $('teacher').classList.toggle('hidden',!t);$('modeLink').textContent=t?'학생 화면':'선생님 화면';$('modeLink').href=t?'#':'#teacher';
  if(t){$('student').classList.add('hidden');$('sChat').classList.add('hidden');$('sPraiseWrap').classList.add('hidden');clearInterval(S.poll);
    if(T.code&&T.pin&&!T.poll){$('tPin').value=T.pin;$('tCode').value=T.code;enterT(T.code,T.pin)}}
  else{clearInterval(T.poll);T.poll=null;S.screen=null;
    if(S.pid&&S.tok){show('sWait');steps(2);startPoll()}else{steps(0);show('sJoin');if(S.code)$('jCode').value=S.code}}
}
window.addEventListener('hashchange',route);
document.addEventListener('visibilitychange',()=>{if(document.hidden)return;if(location.hash==='#teacher'){if(T.code&&T.poll)tLoop()}else if(S.pid)sLoop()});
route();
}
</script>
</body>
</html>
