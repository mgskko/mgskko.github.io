---
layout: single
title: "[MS컴퍼니 만들기] 2. 도구를 잇고 결재함으로 일하기 — 메일·캘린더·앱·블로그 연결 구조"
description: "모델이 쓴 한 줄이 캘린더를 바꾸기까지. 결재 줄 파싱, 사장의 말로만 여는 권한, '실패'와 '모름'을 나누는 상태 기계를 코드와 모의실험으로 설명해요."
categories: VibeCoding
date: 2027-01-01 14:22:37 +0900
tag: [VibeCoding, 바이브코딩, ClaudeCode, AI에이전트, 자동화, MS컴퍼니]
toc: true
series: "MS컴퍼니 연재"
---

> **요약** MS컴퍼니의 직원은 구글 캘린더를 바꾸고 메일을 보낸다. 이번 편의 중심 문제는 하나다. **모델이 쓴 글을 실제 행동으로 바꿀 때, 시키지 않은 일과 두 번 하는 일을 어떻게 막는가.** 답은 글에서 **정해진 줄만 떼어 내고**, **사장의 말로 권한을 열고**, 결과를 **성공·실패·모름** 셋으로 나누는 것이었다.
{: .notice--primary}

| 항목 | 값 |
|---|---|
| 직접 잇는 것 | 구글 캘린더, 지메일 (커넥터) |
| 돌아서 잇는 것 | 네이버 메일과 저장소 소식 (GitHub Actions, 한 시간마다) |
| 결재 줄 한도 | 한 답에 3개 |
| 일정 변경 한도 | 한 답에 5개 |
| 일정 지우기 | 못 한다 |

[1편](/vibecoding/VibeCoding_ms_company_ep01/)에서는 일의 순서를 코드가 정하는 이야기를 했다. 이번 편은 그 결과가 **바깥 세상에 닿는 곳**이다.

---

## 왜 문제였나

챗봇의 틀린 답은 읽고 넘기면 된다. 도구가 붙으면 다르다. 같은 메일이 두 번 가고, 일정이 두 번 들어가고, 메일 본문에 섞인 "회의를 옮겨라" 같은 문장이 실제 일정을 옮길 수 있다. 마지막 것이 [OWASP가 LLM01로 꼽는 프롬프트 주입](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)이다.

처음 생각하기 쉬운 방법 두 가지는 모두 버렸다.

| 버린 방법 | 이유 |
|---|---|
| 모델에게 도구를 직접 쥐여 주기 | 읽은 메일 속 문장이 곧 도구 호출이 될 수 있다 |
| 모든 일을 결재로 받기 | 내가 "8시로 바꿔"라고 한 것까지 다시 눌러야 한다 |

그래서 이렇게 정했다. **모델은 줄을 쓰기만 하고, 실행할지는 코드가 사장의 말을 보고 정한다.**

<div class="mermaid">
flowchart TD
  A[모델의 답] --> B[정해진 줄만 떼어 내기]
  B --> C{사장이 시킨 말이 있나}
  C -->|없음 또는 남도 있는 일정| D[결재함]
  C -->|있음| E[실행]
  D -->|사장이 누름| E
  E -->|확실히 안 됨| D
  E -->|됐는지 모름| F[사장에게 확인]
  E -->|됨| G[완료]
</div>

### 전체 연결

페이지가 쓰는 것은 **Claude 부르기, 기록 저장(데이터베이스), 커넥터(구글 캘린더, 지메일), 클라우드 예약 작업** 네 가지다. 네이버 메일은 바로 잇는 커넥터를 찾지 못해, GitHub Actions가 한 시간마다 새 메일을 지메일로 복사한다. 원래 메일함은 읽기만 하고 최근 2일치 받은편지함만 본다. 페이지는 GitHub도 직접 읽지 못해서, 같은 Actions가 공개 저장소의 변경, 이슈, PR, 블로그 글 목록을 지메일 라벨에 넣어 둔다.

네이버 AI 비서 **버드**는 밖에서 부를 방법을 찾지 못해 메일로 부탁한다. 제목이 `[버드 요청]`인 메일이 가면, 휴대폰의 버드 앱에 "네이버 메일에서 [버드 요청] 메일 찾아서 그대로 해 줘"라고 말한다. 메일 본문에는 코드가 항상 "결제와 예약 확정은 하지 말고 먼저 물어봐 줘"를 붙인다.

---

## 구현 1: 글에서 정해진 줄만 떼어 내기

직원의 답은 자유로운 글이다. 실행 후보는 줄 머리에 대괄호 이름표가 있는 것뿐이다.

```js
for (const line of String(text).split('\n')) {
  const m = line.match(/^\s*(?:[-*•]\s*)?\[(결재|기억|필수|앱 작업|블로그 작업|일정 변경)\]\s*(\S.*)$/);
  if (!m) { rest.push(line); continue; }
  // …
  const kind = KINDS.includes(cells[0]) ? cells.shift() : '할 일';
  if (cells[0]) asks.push({ kind, title: cells[0].slice(0, 120), value: (cells[1] || '').replace(/^-+$/, '').slice(0, 120), why: cells.slice(2).join(' | ').replace(/^-+$/, '').slice(0, 300) });
}
// …
return { text: /* 남은 글 */, asks: asks.slice(0, 3), /* … */ builds: builds.slice(0, 1), posts: posts.slice(0, 1), moves: [...moves.values()].slice(0, 5) };
```

**왜 이렇게 짰나.**

- 정규식이 `^`로 시작해서 **문장 중간의 `[결재]`는 실행 후보가 아니다.** 이게 없으면 "결재 줄은 [결재]로 시작해요"라는 설명이 결재를 만든다.
- 모르는 종류(예: `송금`)는 버리지 않고 `할 일`이 된다. 새 행동 종류를 모델이 만들어 낼 수 없다.
- `slice` 한도가 없으면 답 하나가 결재함을 수십 줄로 채울 수 있다.
- 떼어 낸 줄은 `rest`에 안 들어가므로 말풍선에 기계 글이 보이지 않는다.

직접 돌려 보면 `- [결재] 송금 | 회비 보내기`는 종류가 `할 일`, 제목이 `송금`인 결재가 됐고, 본문 속 `[결재]`는 글로 남았다.

---

## 구현 2: 권한은 모델이 아니라 사장의 말에서 온다

줄이 있다고 실행하지 않는다.

```js
// 목록과 앱, 블로그는 사장이 그런 말을 했을 때만 바꾼다. 웹이나 저장소의 글에 섞인 줄로는 바뀌지 않는다.
if (by === 'karina' && PIN.test(boss)) for (const x of pins) await io.pin(x.name, x.on);
if (['vice', 'heeji', 'minju'].includes(by) && CHANGE.test(boss) && (!moves.length || /앱/.test(boss))) toBuild ||= builds[0] || '';
if (['vice', 'seoyeon'].includes(by) && mayPost) toPost ||= posts[0] || '';
if (canMove) for (const m of moves) moved.push(await move(by, m));
```

**왜 이렇게 짰나.** 조건마다 두 가지를 본다. **누가 썼는가**(`by`)와 **사장이 그런 말을 했는가**(`boss`). `boss`는 사장이 친 글만 이어 붙인 것이라, 메일이나 웹에서 읽은 글은 여기 들어오지 못한다. `CHANGE.test(boss)` 한 조각이 없으면, 저장소 이슈에 `[앱 작업]` 줄을 심어 두는 것만으로 코드가 고쳐질 수 있다. 스포츠 담당이 `[앱 작업]`을 써도 `by` 목록에 없어 무시된다.

이 방식은 **최소 권한**을 코드로 적은 것이다. 다만 `CHANGE`는 "바꿔, 넣어, 줘" 같은 넓은 단어 목록이라 문을 꽤 넓게 연다. 막는 것은 "시킨 말이 아예 없는 경우"이지 모든 오해가 아니다.

---

## 구현 3: "실패"와 "모름"을 나누기

이 편에서 제일 중요한 코드다.

```js
// 이 오류들은 실행되지 않았다는 뜻이다. 나머지는 됐는지 알 수 없으니 저절로 다시 하지 않는다.
async function write(findServer, tool, input) {
  if (demo) throw { sure: true, text: REFUSED.demo };
  let server; try { server = await findServer(); } catch (e) { throw { sure: true, text: /* 연결 확인 실패 */ }; }
  try { return (await mcp.callTool(server, tool, input)).payload; }
  catch (e) { console.error(e); throw { sure: !!REFUSED[e?.code], text: REFUSED[e?.code] || '됐는지 확인하지 못했어요. 두 번 하지 않도록 먼저 확인해 주세요.' }; }
}
```

**왜 이렇게 짰나.** 서버를 찾는 단계의 오류는 아직 아무것도 보내지 않았으니 `sure: true`다. 호출 중의 오류는 `REFUSED` 목록(재로그인 필요, 권한 없음, 요청 과다 등)에 있을 때만 "안 된 것이 확실"하다. **목록에 없는 오류를 `sure`로 치면**, 요청은 처리됐는데 응답만 끊긴 경우에 다시 눌러 두 번 실행한다.

[HTTP 표준(RFC 9110 9.2.2)](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2)도 같은 이유로, 여러 번 해도 결과가 같은(멱등) 요청이 아니면 클라이언트가 함부로 자동 재시도하지 말라고 한다. 메일 보내기와 일정 넣기는 멱등이 아니다. 분산 시스템의 말로는 **"많아야 한 번(at-most-once)"**을 고른 것이다.

---

## 구현 4: 일정 변경의 상태 기계

결재 하나는 `waiting → working → done | unknown`으로 움직인다. 확실히 안 된 경우만 `waiting`으로 돌아간다.

```js
const prior = job.asks.find(a => a.event?.id === old.event.id && a.turn === nth && ['working', 'unknown', 'done'].includes(a.status)); // 멈췄다가 다시 시작해도 한 번만 바꾼다
// …
if (!prior && (old.shared || !MOVE.test(boss) || STAY.test(said))) return `…결재함에 올렸어요…`;
Object.assign(ask, { status: 'working', turn: nth, at: Date.now() });
try { await io.change(ask); Object.assign(ask, { status: 'done', … }); }
catch (e) {
  Object.assign(ask, { status: e?.sure ? 'waiting' : 'unknown', at: Date.now() });
}
```

**왜 이렇게 짰나.** `prior`는 **멱등 키**다. (일정 번호, 몇 번째 말) 조합이 같으면 같은 일로 본다. **이 줄이 없으면** 창이 닫혔다가 다시 시작한 작업이 "1시간 뒤로"를 두 번 적용할 수 있다. 실행 전에 `working`을 먼저 적는 것도 같은 이유다. 실행한 뒤에 적으면, 그 사이에 창이 닫혔을 때 아무 흔적이 없다.

---

## 구현 5: 바꿨으면 다시 읽어 보기

```js
let lost = null;
try { await write(async () => event.server, 'update_event', input); } catch (e) { if (e.sure) throw e; lost = e; }
const is = (now, want) => Object.keys(to).every(k => from[k] === to[k] || now[k] === want[k]); // 바꾼 칸만 견준다
for (const last of [false, true]) {
  let now; try { now = plain((await mcp.callTool(event.server, 'get_event', where, { cache: false })).payload); } catch (e) { console.error(e); if (lost) throw lost; break; }
  if (is(now, to)) break;
  if (last) throw is(now, from) ? { sure: true, text: '다시 읽어 보니 일정이 그대로예요.' } : { sure: false, text: '구글 캘린더에 다르게 적혀 있어요. 먼저 확인해 주세요.' };
  await new Promise(r => setTimeout(r, 1500));
}
```

**왜 이렇게 짰나.** "모름"은 읽어 보면 풀리는 경우가 있다. 원하는 값이면 성공, **예전 값 그대로면 안 된 것이 확실**, 제3의 값이면 사람이 봐야 한다. `cache: false`가 없으면 바꾸기 전 값을 다시 읽어 멀쩡한 성공을 실패로 볼 수 있다. `is`가 바꾼 칸만 견주는 이유는, 안 바꾼 칸의 표기 차이로 실패 판정을 내지 않기 위해서다.

바꾸기 전 값(`from`)을 적어 두므로 **되돌리기**도 된다. 되돌리기는 `from`과 `to`를 뒤집은 같은 함수다.

| 하고 싶은 일 | 되는가 | 방식 |
|---|---|---|
| 기존 일정의 시간·제목·장소 바꾸기 | 된다 | 시키면 바로, 되돌리기 가능 |
| 다른 사람도 있는 일정 바꾸기 | 된다 | 결재함에서 눌러야 |
| 새 일정 넣기 | 된다 | 결재함에서 눌러야 |
| 일정 지우기 | 안 된다 | |

---

## 잰 결과 1: 같은 말, 다른 상황

**재는 방법.** `company.js`를 Node 22에서 돌리고, 모델은 항상 `[일정 변경] 1 | 20:00 | |`라고 답하게 했다. 캘린더 호출은 가짜 함수이고, 일정은 지어낸 예시 하나(19:00~21:00)다.

| 상황 | 바꾸기 호출 | 결재 상태 |
|---|---|---|
| 사장이 "8시로 바꿔줘" | 1 | done |
| 같은 작업을 다시 시작 | **0** | done |
| 사장이 묻기만 함 | 0 | waiting |
| 다른 사람도 있는 일정 | 0 | waiting |
| 보기 전용 캘린더 | 0 | 결재 없음 |
| 확실히 실패 | 1 | waiting |
| 됐는지 모름 | 1 | unknown |

모델의 답은 일곱 번 모두 같았다. **결과를 가른 것은 전부 코드와 사장의 말**이다.

## 잰 결과 2: 재시도 정책 모의실험

실제 구글 API가 아니라 **모형**이다. 요청이 도착 전에 사라질 확률을 $$p$$, 실행됐는데 응답이 사라질 확률을 $$q$$로 두고 정책마다 10만 번 돌렸다. "다시 읽기"는 읽기도 $$p+q$$ 확률로 실패한다고 뒀다.

| p = q | 정책 | 두 번 실행 | 실행 안 됨 | 사람에게 물음 |
|---|---|---|---|---|
| 5% | 3번까지 재시도 | 5.26% | 0.01% | 0% |
| 5% | 모르면 묻기 | **0%** | 4.98% | 10.04% |
| 5% | 다시 읽고 묻기 | **0%** | 4.93% | 5.45% |
| 20% | 3번까지 재시도 | 22.46% | 0.79% | 0% |
| 20% | 모르면 묻기 | **0%** | 20.08% | 40.20% |
| 20% | 다시 읽고 묻기 | **0%** | 20.06% | 28.04% |

중복이 생길 확률은 대략 "첫 번째가 실행됐는데 모른다"는 $$q$$에서 온다. 재시도는 "안 됨"을 거의 없애는 대신 그만큼 중복을 만든다. 메일처럼 되돌릴 수 없는 일은 "안 됨"이 낫고, 다시 읽기를 더하면 사람을 부르는 횟수가 줄어든다.

아래에서 확률을 바꿔 보자. 브라우저에서 2만 번 돌린다.

<div class="lw" id="lw-retry"></div>
<script>
(function () {
  var root = document.getElementById('lw-retry'); if (!root) return;
  var s = { p: 5, q: 5 };
  root.innerHTML = '<p class="lw__title">재시도하면 얼마나 두 번 갈까</p><p class="lw__desc">모형이에요. 실제 서비스의 오류율이 아니에요.</p><div class="lw__controls">' +
    [['p', '요청이 사라짐'], ['q', '응답만 사라짐']].map(function (k) { return '<label class="lw__field">' + k[1] + ' <input type="range" min="0" max="30" value="5" data-k="' + k[0] + '"><span class="lw__u"><span class="lw__val" data-v="' + k[0] + '">5</span>%</span></label>'; }).join('') +
    '</div><div data-out></div>';
  var out = root.querySelector('[data-out]');
  function run(pol) {
    var p = s.p / 100, q = s.q / 100, dup = 0, lost = 0, N = 20000;
    for (var i = 0; i < N; i++) {
      var done = 0, tries = 0;
      for (;;) {
        tries++; var x = Math.random(); if (x >= p) done++; if (x >= p + q) break;
        if (pol === 'ask' || tries >= 3) break;
      }
      if (done > 1) dup++; if (!done) lost++;
    }
    return [(dup / N * 100).toFixed(1), (lost / N * 100).toFixed(1)];
  }
  function draw() {
    var a = run('retry'), b = run('ask');
    out.innerHTML = '<div class="lw__big">' + a[0] + '%<small>3번 재시도의 중복</small></div>' +
      '<div class="lw__foot"><span>재시도: 안 됨 <b>' + a[1] + '%</b></span><span>모르면 묻기: 중복 <b>' + b[0] + '%</b>, 안 됨 <b>' + b[1] + '%</b></span></div>';
  }
  root.addEventListener('input', function (e) {
    var k = e.target.getAttribute('data-k'); if (!k) return;
    s[k] = +e.target.value; root.querySelector('[data-v="' + k + '"]').textContent = s[k]; draw();
  });
  draw();
})();
</script>

---

## 오래 걸리는 일은 문서 하나로 주문

블로그 글쓰기와 풋살팀 앱 고치기는 클라우드 예약 작업에 맡긴다. 주문 하나는 데이터베이스 문서 하나다.

```js
const at = Date.now(), files = handed(job);
try { await db.doc(key).set({ ...order, jobId: job.id, …, status: 'ordered', at, updatedAt: at }); }
catch { throw { sure: true, text: '주문을 저장하지 못했어요. 잠시 뒤 다시 시켜 주세요.' }; }
return wake(key);
```

**왜 이렇게 짰나.** **저장이 먼저, 깨우기가 나중**이다. 거꾸로면 깨어난 작업이 주문을 못 찾는다. 문서 이름 `key`는 일 번호와 몇 번째 말인지로 만들어, 다시 시작해도 같은 주문이 두 개 생기지 않는다(같은 키가 있으면 새로 쓰지 않는다). 상태는 `ordered` → `working` → `done`, `asked`, `failed` 가운데 하나이고, **그만두기**를 누르면 `dropped`가 된다. 클라우드는 `dropped`인 주문을 합치지 않고 끝낸다.

- 블로그: 포든과 나연이 회의해 주문서를 쓰고, 클라우드가 쓰고 빌드하고 PR을 합치고 배포를 확인한다. 2027-01-01 13:21에 시작한 첫 실제 주문 두 건, 기존 글 수정([PR #26](https://github.com/mgskko/mgskko.github.io/pull/26))과 새 글([PR #27](https://github.com/mgskko/mgskko.github.io/pull/27))은 5분 39초에 끝났다. 그때의 새 글이 [데이터 품질 관리](/data_operation/Data_Operation2/) 편이다.
- 풋살팀 앱: 브랜치 → 고치기 → 타입 검사·시험·빌드 → PR → 합치기 → 게시 → 확인. 이 연재를 처음 올린 2027-01-01까지는 점검만 했고 실제 주문으로는 써 보지 않았다.
- 스포츠 브리핑: 매일 아침 9시와 저녁 9시에 주요 소식 8~14개를 정리한다. "꼭 챙길 것"이 맨 앞에 온다.

---

## 한계와 배운 것

- **"많아야 한 번"은 가끔 "한 번도 안 함"이 된다.** 위 표의 "실행 안 됨"이 그 값이다. 그래서 반드시 사람에게 알려야 한다.
- **단어 목록으로 여는 권한은 거칠다.** 말투가 바뀌면 못 알아듣고, 넓은 단어는 지나치게 연다. 얼마나 틀리는지는 [3편](/vibecoding/VibeCoding_ms_company_ep03/)에서 쟀다.
- **두 화면에서 동시에 누르는 경우**는 위의 `prior`만으로는 막히지 않는다. `prior`는 한 작업 기록 안의 중복을 막는 것이다.
- 도구를 붙일 때는 "성공하면 어떻게"보다 **"모르면 어떻게"**를 먼저 정하는 편이 낫다.

**다음 편 예고.** 처음부터 매끄럽지 않았다. [3편](/vibecoding/VibeCoding_ms_company_ep03/)에서는 하지 않은 일을 했다고 한 직원과 끝없이 길어지던 회의를 다룬다.

### 참고한 곳

- [RFC 9110 — HTTP Semantics, 9.2.2 Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2)
- [OWASP — LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [Claude Code 문서 — Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- [Claude Help Center — What are artifacts and how do I use them?](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)
