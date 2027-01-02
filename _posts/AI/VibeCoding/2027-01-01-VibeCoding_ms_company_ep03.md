---
layout: single
title: "[MS컴퍼니 만들기] 3. 잘 안 된 것과 고친 것 — 하지 않은 일을 했다는 직원, 끝없는 회의"
description: "직원이 하지 않은 일을 했다고 한 까닭과 고친 방법. 한 일의 기록, 긴 말 자르기, 사장이 시켰는지 알아보는 한국어 판별기를 코드와 30문장 시험으로 설명해요."
categories: VibeCoding
date: 2027-01-01 14:24:47 +0900
tag: [VibeCoding, 바이브코딩, ClaudeCode, AI에이전트, 트러블슈팅, MS컴퍼니]
toc: true
series: "MS컴퍼니 연재"
---

> **요약** AI 회사는 처음부터 잘 돌아가지 않았다. 제일 곤란한 것은 직원의 말이 **사실과 어긋나는 것**이었다. 할 수 있는 일을 못 한다고 하고, 하지 않은 일을 했다고 했다. 이번 편은 **말과 사실을 어떻게 맞췄는지**를 파고든다.
{: .notice--primary}

| 항목 | 값 | 어떻게 얻었나 |
|---|---|---|
| 회의 한 마디의 길이 상한 | 260자 (블로그 회의 300자) | 코드 |
| 시킨 말 판별 시험 | 30문장 중 26개 정답, 4개 "모르겠다" | 직접 만든 문장으로 돌림 |
| 정반대로 판단한 문장 | 0개 | 같은 시험 |
| 결과에 답했을 때 | 처음부터 다시 하지 않음 | 코드 |

[1편](/vibecoding/VibeCoding_ms_company_ep01/)은 일의 순서, [2편](/vibecoding/VibeCoding_ms_company_ep02/)은 도구와 결재를 다뤘다.

---

## 왜 문제였나: "올렸어요"

직원이 블로그 글이 올라갔다고 답했는데, **실제로 올라간 글은 없었다.** 결재 기록에 "올렸어요"가 눌려 있는 것만 보고 그렇게 답한 것이다.

반대 방향도 있었다. 메일을 보내라고 해도 직원이 "못 한다"고 했다. 기능이 없던 때 적어 둔 지침이 남아 있었다.

둘은 뿌리가 같다. **모델은 프롬프트에 적힌 것을 사실로 안다.** "올렸어요"라는 글자가 있으면 올라간 것이고, "못 한다"는 지침이 있으면 못 하는 것이다.

### 처음 방법이 안 통한 이유

"하지 않은 일을 했다고 말하지 마라"를 지침에 적는 것만으로는 부족하다. 모델이 보기에 버튼 기록은 **한 일의 증거처럼 생겼기** 때문이다. 문제를 다시 정의하면 이렇다.

> 직원에게 조심하라고 할 것이 아니라, **무엇이 증거인지**를 코드가 정해서 넣어 준다.

<div class="mermaid">
flowchart LR
  A[버튼 누름] -.증거 아님.-> X[직원의 답]
  B[배포 확인 기록] --> X
  C[저장소 소식] --> X
  D[코드가 한 일] --> X
</div>

---

## 구현 1: 증거가 될 수 있는 것을 정해 주기

지침에는 이렇게 적었다(코드의 실제 줄이다).

```js
const RULES = `…
- 블로그에 정말 올라간 것은 "최근 블로그 작업"에 올렸다고 적힌 것과 저장소 소식에 있는 글뿐이다. 지난 기록이나 결재에 올렸다고 적혀 있어도 거기 없으면 올라가지 않은 것이니, 올렸다거나 올리고 있다고 말하지 않는다.
- 위에 적힌 일은 지금 된다. 지난 기록에 못 한다고 적혀 있어도 못 한다고 말하지 않는다. … 아직 하지 않은 일을 했다고 말하지 않는다.
…`;
```

그리고 "최근 블로그 작업"을 만드는 쪽은 화면 코드다.

```js
works: team => works.filter(w => w.t === TEAMS[team]).slice(0, 6).map(w => `${day(w.at)} ${brief(workLine(w), 400)}`).join('\n')
  || (team === 'blog' ? '아직 없다. 이 화면에서 블로그에 올린 것은 없다.' : ''),
```

**왜 이렇게 짰나.** 목록의 원천은 결재 버튼이 아니라 **클라우드 작업이 상태를 적는 문서**다. 눈여겨볼 곳은 뒤의 `||`다. **이 줄이 없으면** 기록이 비었을 때 자료 자체가 빠지고, 모델은 "없다"와 "안 알려 줬다"를 구분하지 못해 지난 대화에서 짐작한다. **"없다"도 자료다.**

페이지가 읽는 저장소 소식은 한 시간에 한 번 모은 것이라, 방금 올라간 글을 바로 확인하지 못한 것도 같은 종류의 문제였다.

---

## 구현 2: 보고에서 "한 일"은 코드가 센다

부사장 보고를 만들 때도 모델에게 기억을 맡기지 않는다.

```js
const answer = await io.json('report', `…직원들의 결과를 사장에게 보고한다. 무엇이 준비됐는지 한두 문장(80자 이내)으로 쓴다. ${did.length ? `실제로 한 일부터 말한다: "${did.join(' ')}" 그 밖에는 아무것도 보내거나 예약하거나 고치지 않았다.` : '아직 아무것도 보내거나 예약하지 않았다.'} …`);
```

**왜 이렇게 짰나.** `did`는 메일 발송이나 일정 변경이 **실제로 끝난 뒤에만** 채워지는 배열이다. 한 일이 없으면 "아직 아무것도 안 했다"고 **단정해서** 넣는다. 이 분기가 없으면 초안만 만든 메일을 "보냈어요"로 보고할 여지가 생긴다.

같은 생각으로 일정 변경은 직원의 말풍선 대신 **실제 결과 문장**으로 바꿔 전한다. 그래서 일정 변경을 시키는 지침에는 "바꿨다고 쓰지 않는다"가 들어 있다.

---

## 구현 3: 긴 말은 문장 끝에서 자르기

회의도 문제였다. 한 사람이 두세 문장만 말하게 했는데 훨씬 길게 말했다. 600자에서 문장 중간이 잘렸고, 다음 직원이 잘린 글을 읽고 헷갈렸다. 그래서 더 짧게 말하게 하고, 자르는 코드를 바꿨다.

```js
// 말풍선에 들어갈 길이로 줄인다. 문장 중간에서 끊지 않는다.
function brief(text, max = 260) {
  const s = String(text).replace(/\s+/g, ' ').trim(); if (s.length <= max) return s;
  const cut = s.slice(0, max), at = Math.max(...['. ', '? ', '! '].map(e => cut.lastIndexOf(e)));
  return at > max * .3 ? cut.slice(0, at + 1) : cut.trimEnd() + '…';
}
```

**왜 이렇게 짰나.** 문장 끝을 **부호 + 공백**으로 찾는다. 부호만 찾으면 `3.5`나 `github.io`에서 끊긴다. `at > max * .3`이 **없으면** 첫 문장이 "네."뿐일 때 말 전체가 "네."로 줄어든다. 문장 끝이 너무 앞이면 차라리 `…`을 붙여 **잘렸다는 표시**를 남긴다. 다음 직원이 읽는 것이 이 잘린 글이라서, 표시가 중요하다.

아래에서 상한을 바꿔 보자. 코드는 위와 같다.

<div class="lw" id="lw-brief"></div>
<script>
(function () {
  var root = document.getElementById('lw-brief'); if (!root) return;
  var S = '네. 이번 주 모집 공지는 팀원들이 실제로 보는 채널에 맞춰 짧게 쓰는 게 좋겠어요. 장소와 시간을 먼저 적고, 회비 이야기는 뒤로 빼요. 처음 오는 사람을 위해 준비물을 한 줄 적어 주면 헷갈리지 않을 것 같아요! 사진도 하나 넣을까요?';
  function brief(s, max) {
    if (s.length <= max) return s;
    var cut = s.slice(0, max), at = Math.max.apply(null, ['. ', '? ', '! '].map(function (e) { return cut.lastIndexOf(e); }));
    return at > max * .3 ? cut.slice(0, at + 1) : cut.trimEnd() + '…';
  }
  root.innerHTML = '<p class="lw__title">문장 끝에서 자르기</p><div class="lw__controls"><label class="lw__field">상한 <input type="range" min="5" max="150" value="60"><span class="lw__u"><span class="lw__val">60</span>자</span></label></div><p data-out></p><p class="lw__note"></p>';
  var r = root.querySelector('input'), out = root.querySelector('[data-out]');
  function draw() {
    var n = +r.value, b = brief(S, n);
    root.querySelector('.lw__val').textContent = n; out.textContent = b;
    root.querySelector('.lw__note').textContent = '원문 ' + S.length + '자 → ' + b.length + '자';
  }
  r.addEventListener('input', draw); draw();
})();
</script>

---

## 구현 4: 한마디 답했더니 회의가 처음부터

회의가 끝난 뒤 내가 한마디만 답해도 회의 전체가 처음부터 다시 돌았다. 지금은 답을 받으면 포든이 **무엇을 고치고 무엇을 새로 할지**만 나눈다.

```js
if (feedback && job.results?.length && !job.route?.direct?.length) { job.route ||= { tasks: [], outbound: false }; return followUp(); }
```

```js
JSON만 답한다: {"say":"","fix":[{"n":1,"order":""}],"tasks":[{"dept":"bunnies","order":""}],"drop":[],"remember":[]}
```

**왜 이렇게 짰나.** 첫 줄이 갈림길이다. 이미 결과가 있고 답이 왔으면 `followUp`으로 간다. **이 줄이 없으면** 아래의 부서 정하기로 흘러가 처음부터 다시 한다. 아래는 그 갈림길에서 모델에게 받는 답의 모양이다. `fix`는 고칠 결과 번호, `tasks`는 새 일, `drop`은 필요 없다고 한 결재다. 둘 다 비면 아무 일도 하지 않고 대답만 한다. "다시 해"를 통째로 맡기지 않고 **차이만** 받는 구조다.

---

## 구현 5: "시켰나, 물었나"

블로그는 실제로 공개되는 일이라, 시킨 말인지 묻는 말인지가 중요하다. 이 판단은 모델 대신 코드가 먼저 한다. 결과는 셋이다. `true`(분명히 시켰다), `false`(묻거나 하지 말라), `null`(이 말만으로는 모른다).

```js
function wantsPost(text, verbs = [PUT, FIX, WRITE]) {
  if (HOLD.test(text) || SHOW.test(text) || CANCEL.test(text) || (/초안/.test(text) && !/올려|올리|게시|발행|포스팅|업로드/.test(text))) return false;
  const said = String(text).split(/(?<=[.!?\n])\s*/).filter(s => s.trim()).map(s => [s.replace(NEVER, ' '), ASKING.test(s) && !PLEASE.test(s)]);
  if (said.some(([s, asks]) => verbs.some(([now, told]) => now.test(s) || (!asks && told.test(s))))) return true;
  return said.some(([, asks]) => asks) || TELL.test(text) || String(text).search(NEVER) >= 0 ? false : null;
}
const mayPost = wantsPost(said) ?? ((!!feedback && wantsPost(job.command) === true) || MAYBE.test(said));
```

**왜 이렇게 짰나.**

- **거부권이 먼저다.** "먼저 보여 줘", "그만"이 있으면 다른 단어를 보지 않는다.
- 문장마다 나눠 본다. "왜 안 됐어? 그냥 올려"에서 앞의 물음이 뒤의 지시를 지우지 않는다.
- `NEVER`로 "-지 마" 꼴을 먼저 지운다. 안 지우면 "올리지 말고"의 "올리"가 지시로 읽힌다.
- `ASKING && !PLEASE`: "올려 줄래?"는 물음표가 있어도 부탁이다.
- `null`을 두었다. 억지로 참·거짓을 고르지 않고, `??` 뒤의 문맥(직전에 시킨 적이 있는지, "응", "해 줘" 같은 말인지)으로 넘긴다.

### 잰 결과: 30문장

**재는 방법.** 시켰다고 봐야 할 문장 14개와 아니라고 봐야 할 문장 16개를 이 글을 쓰며 직접 만들고, 정답을 붙여 `wantsPost`를 돌렸다(Node 22). 만든 사람이 한 명이고 표본이 작으니 **일반적인 정확도가 아니다.**

| 정답 \ 판단 | true | false | null |
|---|---|---|---|
| 시켰다 (14) | 12 | 0 | 2 |
| 아니다 (16) | 0 | 14 | 2 |

`true`라고 한 것 중 틀린 것은 없었다(**정밀도** 12/12). 시킨 말 14개 중 12개를 잡았다(**재현율** 약 86%).

`null`이 된 네 문장이 흥미롭다.

| 문장 | 정답 | 넘겨받은 `mayPost` |
|---|---|---|
| 올려줄 수 있어? | 시켰다 | false (놓침) |
| 써서 올려 줄 수 있을까요? | 시켰다 | false (놓침) |
| 올리는 건 나중에 하자 | 아니다 | true (잘못 열림) |
| 블로그 요즘 어때 | 아니다 | false |

"올려 줄래?"는 부탁으로 알아보는데 "올려**줄** 수 있어?"는 지시 동사 목록(`올려 줘`, `올려 주세요`, `올려 줄래` 등)에 안 걸린다. "나중에 하자"는 `하자`라는 단어 때문에 문이 열린다. 다만 문이 열려도 **모델이 작업 줄을 따로 써야** 실제로 시작한다. 규칙 기반 판별의 한계가 그대로 보이는 예라서, 고치지 않은 상태를 적어 둔다.

직접 넣어 보자.

<div class="lw" id="lw-want"></div>
<script>
(function () {
  var root = document.getElementById('lw-want'); if (!root) return;
  var HOLD = /(?:보내지|발송하지)\s*(?:마|말)|초안만|쓰기만|(?:먼저|일단)\s*보여/;
  function orders(now, told) { return [new RegExp('(?:' + now + ')(?:\\s?(?:줘(?:요|라|봐)?|주(?:세요|라|셈|삼|십쇼|시죠)|줄래요?|라|봐(?:라|요)?|보(?:자|세요)|놔(?:줘)?|둬|버려)(?![가-힣])|(?=[\\s.!~ㅋㅎ]*$))|(?:' + told + ')(?:자|세요|셈|삼)(?![가-힣])|(?:' + told + ')도록\\s*(?:해|하)'), new RegExp('(?:' + now + ')\\s?달라|(?:' + told + ')라')]; }
  var V = [orders('올려|(?:게시|발행|포스팅|업로드)해', '올리|(?:게시|발행|포스팅|업로드)하'), orders('고쳐|수정해', '고치|수정하'), orders('(?<!벌)써|작성해', '쓰|작성하')];
  var ASKING = /\?\s*$|(?:냐|니|(?<![라다]니)까|나요|가요|거야|건가|는지)[\s.!~ㅋㅎㅠ]*$/, PLEASE = /(?:줄래요?|줄\s*수\s*(?:있|없)[가-힣]*|주시겠[가-힣]*|주실[가-힣\s]*|주면\s*(?:안|좋)[가-힣\s]*)[?\s~ㅋㅎ]*$/;
  var SHOW = /보여\s?(?:주고|준)|전에\s*(?:\S+\s+)?(?:보여|물어)/, TELL = /정해|골라|추천|점검|알려|보여|설명|찾아|확인|비교/, CANCEL = /그만|멈춰|멈추|취소|중단/, NEVER = /[가-힣]+지\s*(?:마|말|않)[가-힣]*/g;
  function wants(text) {
    if (HOLD.test(text) || SHOW.test(text) || CANCEL.test(text) || (/초안/.test(text) && !/올려|올리|게시|발행|포스팅|업로드/.test(text))) return false;
    var said = text.split(/(?<=[.!?\n])\s*/).filter(function (s) { return s.trim(); }).map(function (s) { return [s.replace(NEVER, ' '), ASKING.test(s) && !PLEASE.test(s)]; });
    if (said.some(function (x) { return V.some(function (v) { return v[0].test(x[0]) || (!x[1] && v[1].test(x[0])); }); })) return true;
    return said.some(function (x) { return x[1]; }) || TELL.test(text) || text.search(NEVER) >= 0 ? false : null;
  }
  var EX = ['블로그에 글 올려줘', '블로그 글 올렸어?', '올리지 마', '올려 줄래?', '올려줄 수 있어?', '올리는 건 나중에 하자'];
  root.innerHTML = '<p class="lw__title">시켰나, 물었나</p><div class="lw__chips">' + EX.map(function (e) { return '<button type="button" class="lw__chip">' + e + '</button>'; }).join('') + '</div><div class="lw__controls" style="margin-top:12px"><input type="text" aria-label="문장" style="width:100%;height:36px;padding:0 10px;border-radius:10px;border:1px solid var(--line);background:var(--surface);color:var(--t1)"></div><div data-out></div>';
  var input = root.querySelector('input'), out = root.querySelector('[data-out]');
  function draw() {
    var w = wants(input.value);
    out.innerHTML = '<div class="lw__big">' + w + '<small>' + (w === true ? '분명히 시켰다' : w === false ? '시키지 않았다' : '이 말만으로는 모른다') + '</small></div>';
  }
  root.addEventListener('click', function (e) { var b = e.target.closest('button'); if (b) { input.value = b.textContent; draw(); } });
  input.addEventListener('input', draw); input.value = EX[0]; draw();
})();
</script>

---

## 클라우드와 자동 실행

2027년 1월 1일 14:06, 이 연재를 올리라는 주문이 자동으로 시작되지 않았다. 클라우드 작업은 **만든 쪽만 시작시킬 수 있는데**, 그 작업은 페이지가 아니라 개발하던 Claude Code가 만든 것이었다. 처음에는 Claude Code가 대신 시작시켰다.

**고친 것:** 내가 한 번 허용하면 페이지가 **자기 작업을 직접 만들고**, 주문이 들어오면 스스로 시작시킨다.

```js
async function wake(key) {
  auto = await cloud().get().then(s => s.data() || {}, () => auto); let woke = 'no', why = '자동 시작이 꺼져 있다';
  if (isOn(teamOf(key))) try { await fire(teamOf(key)); woke = 'yes'; why = ''; } catch (e) { console.error(e); woke = REFUSED[e?.code] ? 'no' : 'maybe'; why = saidBy(e); }
  await db.doc(key).update({ woke, why }).catch(() => {});
  return woke !== 'no';
}
```

**왜 이렇게 짰나.** 여기도 `yes`, `no`, `maybe` 셋이다. `maybe`를 `no`로 적으면 이미 시작한 작업을 "눌러 주세요"라고 다시 부탁하게 된다. `why`를 남기지 않으면 왜 안 시작됐는지 알 길이 없다. 두 번 깨워도 주문은 문서 상태가 `ordered`일 때 하나만 맡는다.

---

## 그 밖에 막혔던 것

| 문제 | 고친 것 |
|---|---|
| 서비스마다 구글 계정 하나만 된다고 잘못 알았다 | 계정을 더 추가하고 합쳐 읽는다. 하나가 실패해도 나머지는 보여 주고 이유를 알린다 |
| 네이버 메일 로그인 거절, 이유 모를 오류 | 설정 값 실수였다. 개인정보를 가린 채 거절 이유를 보여 준다 |
| 다음 메일 로그인 거절 | 원인을 못 찾아 **꺼 두었다** (해결 못 함) |
| 클라우드 브리핑 첫 시험에서 기사를 못 열고 리그가 빠짐 | 검색 결과와 기사 링크를 쓰고, 꼭 다룰 리그를 지시문에 적었다 |
| 직원이 벽에 막혀 아래쪽 방에 못 감 | 문을 냈다 |
| 이름표와 말풍선이 얼굴을 가림 | 자리를 옮겼다 |
| 옥상 풋살 첫 판에 한 경기 골이 평균 9개 가까이 | 슛 확률을 낮췄다 ([4편](/vibecoding/VibeCoding_ms_company_ep04/)에서 다시 쟀다) |
| 킥오프 때 선수가 순간 이동 | 걸어서 자리로 가게 했다 |

### 아직 못 하는 것

- 다른 사람에게 메일 보내기, 결제, 예약 확정은 **직접 하지 않고** 글이나 결재로만 처리한다.
- 일정은 **지우지 못한다.**
- **자동 감시는 안 된다.** 페이지는 열려 있고 시킬 때만 일하고, 네이버 AI 비서도 밖에서 부를 수 없다.

---

## 한계와 배운 것

- 증거를 골라 넣어도 **모델이 그대로 따른다는 보장은 없다.** 그래서 되돌릴 수 없는 일은 2편의 코드 쪽에서 막는다.
- 단어 목록 판별기는 새 말투에 약하다. 문장을 모아 시험으로 남기는 것이 그나마의 방법이다.
- **"했다"는 말은 기록으로 확인한다.** 버튼을 눌렀다는 것과 일이 끝난 것은 다르다.
- **기능을 바꾸면 지침도 같이 바꾼다.** 안 그러면 할 수 있는 일을 못 한다고 한다.
- 첫 완료 기준을 먼저 정한다. 나는 "명령 한 번에 대화가 보이고, 승인 전에는 아무것도 밖으로 나가지 않는다"로 잡았다.

### 앞으로의 계획

- **풋살팀 앱 작업**을 실제 주문으로 써 보기
- **일주일 써 보고** 부서 조정하기

### 참고한 곳

- [Google Machine Learning Crash Course — Accuracy, precision, recall](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)
- [Claude Code 문서 — Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- [Claude Help Center — What are artifacts and how do I use them?](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)
