---
layout: single
title: "[MS컴퍼니 만들기] 1. 왜 만들었나 — AI에게 직원 역할을 나눠 준 개인 회사 설계"
description: "AI 직원 여럿에게 일을 나눌 때 순서는 누가 정할까. 코드가 순서를, Claude가 말을 맡는 구조와 호출 수 상한을 실제 코드와 측정으로 설명해요."
categories: VibeCoding
date: 2027-01-01 14:18:49 +0900
tag: [VibeCoding, 바이브코딩, ClaudeCode, AI에이전트, 멀티에이전트, MS컴퍼니]
toc: true
series: "MS컴퍼니 연재"
---

> **요약** 혼자 하던 여러 일을 AI에게 나눠 맡기려고 **개인용 AI 회사 'MS컴퍼니'**를 만들었다. 코드는 Claude Code가 썼고, 나는 요청하고 확인했다. 이번 편의 중심 문제는 하나다. **직원이 여럿일 때, 누가 언제 말할지를 누가 정하는가.** 답은 "순서는 코드가, 말은 Claude가"였다.
{: .notice--primary}

| 항목 | 값 | 어떻게 얻었나 |
|---|---|---|
| 사람 / AI 직원 | 사장 1명, AI 캐릭터 직원 | 아래 표 |
| 한 건에 Claude 호출 | 1 ~ 13번 (아래 시나리오) | 가짜 Claude를 끼워 직접 셈 |
| 한 건에 동료에게 묻기 | 최대 4번 | 코드의 상한 |
| 한 번에 고르는 부서 | 최대 3개 | 코드의 상한 |
| 화면 쪽 파일 | 16개, 약 632KB | 2027-01-02에 파일 크기를 합산 |

연재는 네 편이다. 1편은 기획과 일의 순서, [2편](/vibecoding/VibeCoding_ms_company_ep02/)은 말이 실제 행동이 되는 길, [3편](/vibecoding/VibeCoding_ms_company_ep03/)은 말과 사실이 어긋난 일, [4편](/vibecoding/VibeCoding_ms_company_ep04/)은 직원 소개와 옥상 풋살이다.

---

## 왜 만들려고 했나

동기는 단순하다. **한 사람이 여러 일을 AI에게 나눠 맡기고 싶었다.** 일정, 영어와 번역, 블로그, 풋살팀 일처럼 성격이 다른 일을 한 곳에서 시키고 싶었다.

처음 던진 요청은 이 한 줄이었다.

```text
이거 ai회사 만들어줘 깃허브 프로젝트 새롭게 만들어서
```

코드를 맡기기 전에 기획서부터 썼다.

| 항목 | 내용 |
|---|---|
| 목표 | AI 직원들이 서로 주고받으며 일하는 한 회사 |
| 범위 | 일상 전체. 풋살팀은 그중 한 부서 |
| 화면 | 사무실 화면이 있어야 한다 |
| 피하고 싶은 것 | 집 컴퓨터를 계속 켜 두는 방식 |

### 버린 방법들

| 후보 | 걸린 점 |
|---|---|
| 공개된 사무실 화면 키트 | 내 컴퓨터에서 서버를 돌리고 계속 켜 두어야 한다 |
| 업무 메신저를 중심으로 묶기 | 연동이 제한적이다 |
| 내 컴퓨터에서 도는 단체 채팅 | 역시 컴퓨터를 켜 두어야 한다 |
| **claude.ai에 올린 웹페이지 하나** | 컴퓨터를 꺼도 되고 휴대폰에서도 열린다 |

고른 것은 claude.ai에 올린 웹페이지(아티팩트) 하나다. 대신 포기한 것이 있다. **페이지를 열고 시킬 때만 일하고, 시킬 때마다 내 Claude 사용량이 든다.** 그래서 "호출을 몇 번 하는가"가 설계의 첫 번째 제약이 됐다.

---

## 처음 방법이 무너지는 지점: "알아서 대화해"

직원을 여럿 만드는 가장 쉬운 방법은 모두에게 성격을 주고 "회의해서 처리해"라고 맡기는 것이다. 이렇게 하면 세 가지가 정해지지 않는다.

- **끝나는 조건.** 직원이 서로 묻고 답하기를 언제 멈추는지 모른다.
- **비용.** 한 건에 호출이 몇 번 나갈지 미리 말할 수 없다.
- **책임.** 검수를 누가 했는지, 안 했는지 코드로 확인할 수 없다.

그래서 문제를 다시 정의했다. **직원은 자유로운 대화 상대가 아니라 파이프라인의 한 칸이다.** 어느 칸 다음에 어느 칸이 오는지는 자바스크립트가 정하고, 각 칸 안에서 무슨 말을 할지만 Claude가 정한다.

<div class="mermaid">
flowchart TD
  A[사장의 명령] --> B{"@로 직접 불렀나"}
  B -->|예| C[부른 직원이 답]
  B -->|아니오| D[포든이 부서 정하기]
  D --> E[부서별 파이프라인]
  E --> F[포든 보고]
  F --> G[사장 결재]
</div>

Anthropic의 [에이전트 설계 글](https://www.anthropic.com/engineering/building-effective-agents)은 미리 정한 코드 경로로 LLM을 엮는 것을 **워크플로**, LLM이 스스로 절차를 정하는 것을 **에이전트**로 나눠 부른다. 이 말을 빌리면 MS컴퍼니의 뼈대는 워크플로이고, 화면이 회사처럼 보일 뿐이다.

---

## 구현 1: Claude를 부르지 않고 갈 곳 정하기

`@이름`으로 직접 부른 말은 부서를 고를 필요가 없다. 이 판단은 코드가 한다.

```js
// "@희지 @윤아 ..." 처럼 부른 직원들. 부른 순서대로, 중복 없이.
function mentions(text) {
  const names = Object.keys(STAFF).filter(id => id !== 'boss' && id !== 'mail').map(id => STAFF[id].name).join('|');
  return [...new Set([...String(text).matchAll(new RegExp(`@(${names}|모두|전체)`, 'g'))].flatMap(m => idOf(m[1]) || CREW))];
}
```

**왜 이렇게 짰나.** 이름표를 직원 목록에서 만들어서, 직원을 늘려도 정규식을 손대지 않는다. `flatMap`은 `@모두` 하나를 직원 여러 명으로 펼친다. **`new Set`이 없으면** `@윤아 @윤아`가 두 번 호출된다.

```js
function mentionRoute(command) {
  const called = mentions(command);
  if (!called.length || called.includes('vice')) return null;
  // … 결재 모으기, 회의, 블로그 글 올리기 분기
  return { direct: called.filter(id => id !== 'bird'), tasks, outbound: false };
}
```

**왜 이렇게 짰나.** `null`은 "코드로는 모르니 포든(Claude)에게 물어라"는 뜻이다. `@포든`이 섞이면 일부러 `null`을 돌려준다. **첫 줄의 조건이 없으면** 부사장을 불렀는데도 부사장이 일을 나누지 못한다. `bird`는 화면 속 캐릭터지만 메일로만 일하는 곳이라 직접 답하는 목록에서 뺀다.

아래에 직원을 불러 보면 어디로 가는지, Claude를 적어도 몇 번 부르는지 나온다. 위 함수를 옮기되 블로그 분기는 줄인 **축소판**이다.

<div class="lw" id="lw-route"></div>
<script>
(function () {
  var root = document.getElementById('lw-route'); if (!root) return;
  var NAMES = {vice:'포든', heeji:'희지', minju:'민주', yuna:'윤아', winter:'윈터', seoyeon:'나연', karina:'카리나'};
  var CREW = ['heeji','minju','yuna','winter','seoyeon','karina'];
  var EX = ['@윈터 이 문장 영어로', '@희지 @윤아 상의해', '@모두 회의해', '@포든 @윈터 번역해', '이번 주 팀원 모집 공지 만들어줘'];
  root.innerHTML = '<p class="lw__title">누구에게 갈까</p><p class="lw__desc">명령을 눌러 골라 보거나 직접 고쳐 보세요.</p>' +
    '<div class="lw__chips">' + EX.map(function (e) { return '<button type="button" class="lw__chip">' + e + '</button>'; }).join('') + '</div>' +
    '<div class="lw__controls" style="margin-top:12px"><input type="text" aria-label="명령" style="width:100%;height:36px;padding:0 10px;border-radius:10px;border:1px solid var(--line);background:var(--surface);color:var(--t1)"></div><div data-out></div>';
  var input = root.querySelector('input'), out = root.querySelector('[data-out]');
  function mentions(t) {
    var re = /@(포든|희지|민주|윤아|윈터|나연|카리나|모두|전체)/g, m, got = [];
    while ((m = re.exec(t))) {
      var id = Object.keys(NAMES).filter(function (k) { return NAMES[k] === m[1]; })[0];
      (id ? [id] : CREW).forEach(function (x) { if (got.indexOf(x) < 0) got.push(x); });
    }
    return got;
  }
  function draw() {
    var t = input.value, c = mentions(t), title, note;
    if (!c.length || c.indexOf('vice') >= 0) { title = '포든이 부서를 정함'; note = '부서 정하기 1번 + 고른 부서의 파이프라인'; }
    else {
      var meet = c.filter(function (x) { return CREW.indexOf(x) >= 0; });
      if ((/@(모두|전체)/.test(t) || /회의|대화|상의|의논|토론|이야기해/.test(t)) && meet.length > 1) {
        var n = meet.length <= 3 ? meet.length * 2 + 1 : meet.length + 1;
        title = '회의 ' + meet.length + '명'; note = 'Claude 호출 ' + n + '번부터 (회의 중 서로 부르면 최대 4번 더)';
      } else { title = '직접 답: ' + c.map(function (x) { return NAMES[x]; }).join(', '); note = 'Claude 호출 ' + c.length + '번부터 (동료에게 물으면 늘어남)'; }
    }
    out.innerHTML = '<div class="lw__big">' + title + '</div><p class="lw__note">' + note + '</p>';
  }
  root.addEventListener('click', function (e) { var b = e.target.closest('button'); if (b) { input.value = b.textContent; draw(); } });
  input.addEventListener('input', draw);
  input.value = EX[0]; draw();
})();
</script>

---

## 구현 2: Claude가 고른 부서를 그대로 믿지 않기

`@`가 없으면 포든이 JSON으로 부서를 고른다. 모델이 낸 JSON은 **입력값**이다. 없는 부서를 쓰거나, 같은 부서를 두 번 쓰거나, 일곱 개를 고를 수 있다.

```js
const LAST = ['build', 'post', 'naver']; // 앞에서 나온 결과를 받아서 하는 일이라 나중에 한다
function cleanTasks(raw, order) {
  const seen = new Set(), tasks = [];
  for (const t of Array.isArray(raw) ? raw : []) {
    if (!Object.hasOwn(DEPTS, t?.dept) || seen.has(t.dept) || tasks.length >= 3) continue;
    seen.add(t.dept); tasks.push({ dept: t.dept, order: String(t.order || order).slice(0, 1000) });
  }
  return tasks.sort((a, b) => LAST.indexOf(a.dept) - LAST.indexOf(b.dept));
}
```

**왜 이렇게 짰나.**

- `Object.hasOwn`을 쓴다. `DEPTS[t.dept]`로 확인하면 `"constructor"` 같은 이름이 통과한다.
- `tasks.length >= 3`이 **없으면** 비용 상한이 사라진다.
- 마지막 정렬은 작은 **위상 정렬**이다. `indexOf`가 없는 부서는 -1이라 앞에 오고, 남의 결과를 받아야 하는 일은 뒤로 간다. 이 줄이 없으면 블로그 작업이 일정 정리보다 먼저 돌아 그 결과를 못 받는다.

부서 이름에 `hack`을 섞고 여섯 개를 넣어 돌려 보면 `schedule`, `bunnies`, `naver` 순서의 세 개만 남는다(직접 확인했다).

---

## 구현 3: 담당 → 신입 → 담당

풋살팀 일의 파이프라인이다. 기획서의 첫 완료 기준이 이것이었다.

> 명령 한 번에 **담당 → 신입 → 담당 → 부사장** 순서의 대화가 화면에 보이고, 승인 전에는 아무것도 밖으로 나가지 않는다.

```js
const review = await io.json('review', `… 신입의 초안에서 빠진 것, 틀린 것, 지어낸 것을 찾는다. …
JSON만 답한다: {"ok":true,"say":"민주에게 하는 한마디(60자 이내)","fixes":["고칠 점"]}…`);
const fixes = lines(review?.fixes).slice(0, 6);
if (review?.ok === false && fixes.length) {
  await io.say('heeji', 'minju', brief(review.say || '조금만 고쳐 주세요.', 120));
  draft = await ask('minju', 'redraft', `${draftPrompt}${data('네가 쓴 초안', draft.body)}${data('담당이 고치라고 한 점', fixes.join('\n'))}`, '고쳤어요.');
  await io.say('minju', 'heeji', draft.say);
}
```

**왜 이렇게 짰나.** 검수는 **한 번, 고치기도 한 번**이다. `while (!ok)`로 쓰면 검수자가 계속 반려할 때 끝나지 않는다. `ok === false`와 `fixes.length`를 **둘 다** 본다. 하나만 보면 "고칠 것 없음"인데 다시 쓰거나, 답이 깨져 `ok`가 없을 때 다시 쓴다.

기획서에 미리 적어 둔 주의도 여기 걸린다. 역할이 여럿이어도 **속은 같은 AI**다. 그래서 검수를 독립된 두 번째 눈으로 믿지 않고, 마지막 확인은 사장이 한다.

---

## 구현 4: 동료에게 묻기에 상한 두기

직원은 모르는 것이 있으면 결과 대신 `질문 @윤아: …` 한 줄을 쓴다. 코드는 그 답을 받아 같은 직원을 다시 부른다.

```js
let asked = 0; // 한 건에서 동료에게 묻는 횟수는 4번까지
async function ask(who, step, prompt, fallback, format = FORMAT, parse = parseReply) {
  // …
  for (let n = 0; ; n++) {
    const can = !web && n < 2 && asked < 4, full = `…${web ? SEARCH : can ? CAN_ASK : NO_ASK}\n\n${format}`;
    // …
    const q = findQuestion(text);
    if (!q) { /* 결과를 돌려준다 */ }
    if (!can) return { say: fallback, body: `[확인 필요] ${q.text}`, links };
    asked++;
```

**왜 이렇게 짰나.** 상한이 두 겹이다. 한 직원은 2번(`n < 2`), 한 건 전체는 4번(`asked < 4`). 상한에 닿으면 지시문 자체를 "더 물을 수 없다"로 바꾼다. 그래도 또 물으면 `[확인 필요]`를 돌려준다. **`!can` 줄이 없으면** 말을 안 듣는 모델 하나 때문에 `for (;;)`가 영원히 돈다. 지시문은 부탁이고, 종료를 보장하는 것은 코드다.

이렇게 하면 풋살팀 일 한 건의 호출 수에 닫힌 식이 생긴다. $$r$$은 다시 쓰기 여부(0 또는 1), $$q$$는 질문 수다. 질문 하나는 "동료의 답" 1번과 "다시 부르기" 1번을 더한다.

$$C = 4 + r + 2q,\qquad r \in \{0,1\},\; 0 \le q \le 4 \;\Rightarrow\; 4 \le C \le 13$$

여기서 4는 부서 정하기, 계획, 초안, 검수다. 결과에 `[확인 필요]`가 남으면 부사장 보고가 한 번 더 붙는다.

---

## 구현 5: 성격은 한 줄, 밖으로 나갈 글에는 섞지 않기

```js
const am = id => `너는 ${STAFF[id].job} ${STAFF[id].name}이다. 성격: ${STAFF[id].persona} 이 말투는 동료나 사장에게 하는 말에만 쓰고, 다른 사람에게 보여 줄 글에는 섞지 않는다.`;

const data = (name, text) => (text ? `\n<자료 이름="${name}">\n${String(text).replace(/<(\/?)자료/g, '($1자료')}\n</자료>` : '');
```

**왜 이렇게 짰나.** 중계 앵커 말투가 남에게 보낼 메일에 그대로 들어가면 곤란하다. 그래서 성격을 주는 문장 안에서 **회사 안의 말**과 **밖에 나갈 글**을 나눴다. `data`는 메일이나 일정 같은 바깥 글을 이름표 안에 가둔다. **`replace`가 없으면** 메일 본문에 `</자료>`를 적어 넣어 이름표 밖으로 빠져나올 수 있다. 다만 이것은 울타리 하나일 뿐이고, 실제 방어는 2편에서 다루는 "사장이 시킨 말이 있을 때만 실행"이다.

### 역할 분담

페르소나는 "각각 페르소나도 너가 직접 만들면서 해봐"라고 Claude Code에게 맡겼다. 아래 이름은 모두 **AI 캐릭터 이름**(사장 메디슨은 회사 안에서 쓰는 사장 이름)이며, 같은 이름의 실존 인물과는 관계가 없다.

| 이름 (역할) | 하는 일 | 보는 눈 |
|---|---|---|
| 메디슨 (사장) | 시키고 결재한다 | |
| 포든 (부사장) | 일을 나누고 보고한다 | 결론부터 |
| 희지 (버니즈팀 담당) | 계획하고 검수한다 | 팀원이 실제로 어떻게 쓰나 |
| 민주 (신입) | 초안을 쓴다 | 처음 쓰는 사람 |
| 윤아 (일정 비서) | 캘린더와 일정 | 겹치는 일정 |
| 윈터 (영어·번역) | 영어와 번역 | 원어민이 쓰는 말 |
| 나연 (블로그·업무) | 블로그와 업무 | 근거 없는 말 빼기 |
| 카리나 (스포츠 뉴스) | 브리핑 | 소문은 소문이라고 |

---

## 잰 결과: 한 건에 Claude를 몇 번 부르나

**재는 방법.** 업무 순서 파일(`company.js`)은 화면 없이 Node.js에서 돌아간다. Claude 자리에 정해진 답을 돌려주는 가짜 함수를 끼우고, 명령을 하나씩 넣어 호출을 셌다(Node 22, 2027-01-02). 실제 모델은 부르지 않았으므로 **시간, 비용, 답의 품질은 잰 것이 아니다.**

| 시나리오 | 호출 수 | 평균 지시문 길이(글자) |
|---|---|---|
| 직원 한 명 직접 (`@윈터`) | 1 | 2,958 |
| 풋살팀 일, 검수 통과 | 4 | 2,725 |
| 풋살팀 일, 검수 반려 | 5 | 2,687 |
| 풋살팀 일, 반려 + 계속 질문 | **13** | 2,524 |
| 세 부서 (공지, 일정, 영어) | 7 | 2,817 |
| 회의 2명 | 5 | 2,436 |
| 회의 6명 | 7 | 2,405 |

"계속 질문" 행은 가짜 직원이 물을 수 있을 때마다 묻게 만든 최악의 경우다. 식의 상한 13과 같게 나왔다. 회의 2명과 6명의 차이가 작은 것은 코드가 **3명 이하면 두 바퀴, 넘으면 한 바퀴**만 돌기 때문이다.

지시문이 한 번에 2,400~3,000자라는 것도 눈여겨볼 점이다. 가짜 환경이라 일정과 메일이 비어 있으니, 실제로는 이보다 길다. 호출을 한 번 줄이는 것이 문장 몇 개 다듬는 것보다 크게 남는다.

---

## 하루 남짓 동안 자란 기록

2026년 12월 31일 저녁부터 2027년 1월 1일 낮까지다. 시험은 그때까지 만든 자동 시험의 개수다.

| 때 | 한 일 | 시험 |
|---|---|---|
| 12/31 20:01 | 기획서를 주고 만들어 달라고 요청 | |
| 20:09 | 1차: 사무실 화면, 직원 대화, 승인, 캘린더 | 7 |
| 20:29 | `@`로 직원 부르기, 직원끼리 묻기, 여러 캘린더와 지메일 읽기 | 14 |
| 20:33 | 여러 구글 계정 합쳐 읽기, 직원 회의 | 17 |
| 22:04 | 회의실, 축구 캐릭터, 성격, 풋살팀 앱 회의, 블로그 담당 | 25 |
| 23:02 | 스포츠 뉴스 담당, 브리핑, 결재함, 옥상 풋살장, 휴대폰 화면 | 41 |
| 23:46 | 네이버 비서에게 메일 보내기, 풋살팀 앱 작업 | 50 |
| 1/1 13:04 | 블로그 글 회의하고 바로 올리기, "업무 중" 표시 | 64 |

같은 회사를 화면 없이도 쓸 수 있다. 저장소의 `CLAUDE.md`가 부사장이고 `.claude/agents/` 폴더의 파일 하나하나가 직원이다. Claude Code의 [서브에이전트](https://code.claude.com/docs/en/sub-agents)는 이 폴더의 마크다운 파일로 정의한다.

---

## 한계와 배운 것

- **코드가 순서를 정하면 예상 밖의 협업은 안 나온다.** 표에 없는 조합의 일은 "포든의 답"으로 떨어진다.
- **호출 수는 재지만 품질은 못 쟀다.** 검수 단계가 실제로 틀린 것을 얼마나 잡는지는 이 측정으로 알 수 없다.
- **같은 AI의 검수는 독립 검수가 아니다.** 초안이 놓친 것을 검수도 놓칠 수 있다.
- 비슷한 것을 만든다면 **끝나는 조건과 상한을 먼저** 정하기를 권한다. 성격은 그다음이어도 된다.

**다음 편 예고.** 직원이 말만 해서는 회사가 안 굴러간다. [2편](/vibecoding/VibeCoding_ms_company_ep02/)에서는 모델이 쓴 한 줄이 메일과 캘린더를 실제로 바꾸기까지, 그리고 **같은 일을 두 번 하지 않는 법**을 다룬다. 풋살 앱 이야기는 이 블로그의 [풋살 앱 연재](/vibecoding/VibeCoding_futsal_ep01/)에 있다.

### 참고한 곳

- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Claude Help Center — What are artifacts and how do I use them?](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)
- [Claude Code 문서 — Subagents](https://code.claude.com/docs/en/sub-agents)
