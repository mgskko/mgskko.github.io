---
layout: single
title: "[MS컴퍼니 만들기] 4. 직원 소개 — 축구팀처럼 포지션을 나눈 AI 직원들"
description: "AI 회사 MS컴퍼니의 직원 소개와, 포지션이 좌표가 되는 옥상 4대4 풋살. Claude 없이 도는 경기 시뮬레이션을 2,000경기 돌려 골 분포와 자리의 영향을 쟀어요."
categories: VibeCoding
date: 2027-01-02 18:50:00 +0900
tag: [VibeCoding, 바이브코딩, ClaudeCode, AI에이전트, 멀티에이전트, MS컴퍼니]
toc: true
series: "MS컴퍼니 연재"
---

> **요약** MS컴퍼니는 사장 한 명과 AI 직원들이 **축구팀처럼 포지션을 나눠** 일하는 개인용 AI 회사다. 이번 편은 직원을 소개하고, 그 비유가 **진짜 좌표가 되는 옥상 풋살**을 파고든다. 이 경기는 Claude를 한 번도 부르지 않고 자바스크립트만으로 돈다.
{: .notice--primary}

| 항목 (2,000경기 평균) | 값 |
|---|---|
| 한 경기 골 (두 팀 합) | 6.33 |
| 골 수의 분산 | 2.17 |
| 무승부 | 16.1% |
| 0 대 0 | 0.1% |
| 두 팀 승률 | 47.9% / 36.0% |

이전 편: [1편 일의 순서](/vibecoding/VibeCoding_ms_company_ep01/) · [2편 도구와 결재함](/vibecoding/VibeCoding_ms_company_ep02/) · [3편 말과 사실](/vibecoding/VibeCoding_ms_company_ep03/)

---

## 직원 소개

아래 이름은 모두 이 회사 안의 **AI 캐릭터 이름**(사장 메디슨은 회사 안에서 쓰는 사장 이름)이며, 같은 이름의 실존 인물과는 관계가 없다.

| 이름 | 맡은 일 | 포지션 비유 |
|---|---|---|
| **메디슨** (사장) | 일을 시키고 결재한다 | 구단주 겸 감독 |
| **포든** (부사장) | 할 일을 담당과 순서로 나누고 보고한다 | 주장, 중앙 미드필더 |
| **희지** (버니즈팀 담당) | FC 버니즈 풋살팀 일을 계획하고 검수한다 | 윙어 |
| **민주** (신입) | 풋살팀 일의 초안을 쓴다 | 풀백 |
| **윤아** (일정 비서) | 캘린더와 일정 | 수비형 미드필더 |
| **윈터** (영어와 번역) | 영어와 번역 | 포워드 |
| **나연** (블로그와 업무) | 블로그 글과 업무 | 센터백 |
| **카리나** (스포츠 뉴스 앵커) | 스포츠 소식 브리핑 | 스트라이커 |

비유는 회사 일에서는 비유일 뿐이다. 누가 먼저 말하는지는 [1편](/vibecoding/VibeCoding_ms_company_ep01/)처럼 코드가 정한다. 그런데 옥상에 올라가면 포지션이 **실제 숫자**가 된다. 참고로 옥상에는 직원 전부가 아니라 8명이 뛴다. 카리나는 중계석에 앉고, 버드(네이버 일을 맡는 캐릭터)가 골문을 지킨다.

---

## 왜 문제였나

사무실 화면 위에서 경기를 돌리려면 조건이 있었다.

- **Claude를 부르면 안 된다.** 한 프레임마다 모델에게 물을 수 없고, 사용량이 든다. 중계 말은 준비된 대사다.
- **화면 없이 시험할 수 있어야 한다.** 그리기와 계산을 섞으면 "골이 너무 많다" 같은 것을 확인할 수 없다.
- **사람이 끼어들 수 있어야 한다.** 한 선수를 직접 움직이다 손을 놓으면 다시 혼자 뛴다.

첫 판에서는 한 경기 골이 평균 9개 가까이 나왔고, 킥오프 때 선수가 순간 이동했다. 두 번째 것은 자리를 **대입**했기 때문이고, 첫 번째는 확률 문제였다. 그래서 문제를 이렇게 다시 정의했다.

> 선수와 공의 **위치만** 계산하는 상태 기계를 만들고, 그리기는 밖에 둔다. 결과는 화면 없이 수천 번 돌려 확인한다.

<div class="mermaid">
stateDiagram-v2
  [*] --> 멈춤
  멈춤 --> 소유 : 킥오프
  소유 --> 빈공 : 패스 또는 슛
  빈공 --> 소유 : 잡음, 선방
  소유 --> 소유 : 뺏김
  빈공 --> 멈춤 : 골
  멈춤 --> [*] : 시간 끝
</div>

---

## 직접 보기

아래는 축소판이 아니라 **회사에서 쓰는 경기 계산 코드 그대로**다. 그리기만 이 글용으로 짧게 새로 썼다.

<div class="lw" id="lw-match">
<p class="lw__title">옥상 4대4</p>
<canvas width="552" height="312" style="width:100%;height:auto;border-radius:12px" aria-label="풋살 경기"></canvas>
<div class="lw__foot"><span data-score></span><span data-line></span><button type="button" class="lw__chip">새 경기</button></div>
</div>
<script>
// 옥상 풋살 4대4. 선수와 공의 자리만 계산한다. 그리는 법은 모르고 Claude도 부르지 않는다(test/ 에서 그대로 시험한다).
// 중계 말은 준비된 대사다.
(function (root) {
  const PITCH = { x0: 11, x1: 20.2, y0: -9, y1: -3.8 }, CX = 15.6, CY = -6.4, GOAL = 1, LONG = PITCH.x1 - PITCH.x0;
  const TEAM = ['메디슨팀', '윤아팀'];
  // [직원, 자기 골대에서 앞으로 0~1, 옆으로 -1~1]. 첫 번째가 골키퍼, 마지막이 공격수다.
  const LINEUP = [[['minju', .03, 0], ['vice', .28, -.1], ['heeji', .42, .7], ['boss', .47, -.5]], [['bird', .03, 0], ['yuna', .28, .1], ['seoyeon', .4, -.7], ['winter', .47, .5]]];
  const clamp = (v, a, b) => Math.max(a, Math.min(b, v)), far = (a, b) => Math.hypot(a.x - b.x, a.y - b.y);
  const nearest = (list, to) => list.reduce((best, p) => (far(p, to) < far(best, to) ? p : best));
  /** name(id): 중계에 쓸 이름. step(초)는 중계할 말이 있으면 그 글을 돌려준다. steer와 press로 한 선수를 직접 움직일 수 있고, 2초 동안 가만히 두면 다시 혼자 뛴다. */
  function create({ random = Math.random, name = id => id, length = 75 } = {}) {
    const spot = (team, f, s) => ({ x: team ? PITCH.x1 - f * LONG : PITCH.x0 + f * LONG, y: CY + s * 2.2 });
    const players = LINEUP.flatMap((side, team) => side.map(([id, f, s], i) => ({ id, team, keeper: !i, striker: i === 3, f, s, ...spot(team, f, s), dir: team ? 'W' : 'E', speed: 0, moved: 0, kick: 0, hold: 0, stun: 0, think: 0, side: 0 })));
    const ball = { x: CX, y: CY, z: 0, vx: 0, vy: 0, vz: 0, spin: 0 };
    const game = { players, ball, score: [0, 0], scorers: [], time: 0, over: false, step, steer, press, mine: id => !!owner && owner.id === id };
    let hand = null, owner = null, last = null, shot = null, pause = 1.2, start = random() < .5 ? 0 : 1, line = null, quiet = 0;
    const pick = list => list[Math.floor(random() * list.length)];
    const tell = (text, loud) => { if (loud || quiet <= 0) { line = text; quiet = loud ? 3 : 4; } };
    function run(p, to, dt, max) {
      const dx = to.x - p.x, dy = to.y - p.y, d = Math.hypot(dx, dy), want = p.stun ? 0 : Math.min(max, d * 5);
      p.speed = clamp(want, p.speed - 16 * dt, p.speed + 10 * dt);
      const go = Math.min(d, p.speed * dt); p.moved = go;
      if (d > .01) { p.x += dx / d * go; p.y += dy / d * go; }
      if (d > .12) p.dir = Math.abs(dx) > Math.abs(dy) ? (dx > 0 ? 'E' : 'W') : dy > 0 ? 'S' : 'N';
    }
    /** 직접 움직이기: (x, y)는 -1~1 */
    function steer(id, x, y) { const p = players.find(q => q.id === id); if (!p) return; if (!hand || hand.p !== p) hand = { p, x: 0, y: 0, idle: 9, go: 0 }; hand.x = x; hand.y = y; if (x || y) hand.idle = 0; }
    /** 차기. 골대가 가까우면 슛, 멀면 패스하고, 공이 없으면 앞의 선수에게서 빼앗아 본다 */
    function press(id) { steer(id, hand?.p.id === id ? hand.x : 0, hand?.p.id === id ? hand.y : 0); if (hand) { hand.go = .3; hand.idle = 0; } return !!hand; }
    const mine = p => hand && hand.p === p && hand.idle < 2;
    function byHand(p, dt) {
      const d = Math.hypot(hand.x, hand.y), way = p.team ? -1 : 1, gx = p.team ? PITCH.x0 : PITCH.x1; run(p, d > .15 ? { x: p.x + hand.x / d * 2, y: p.y + hand.y / d * 2 } : p, dt, p === owner ? 3.1 : 3.8);
      if (p !== owner) { if (hand.go > 0 && owner && owner.team !== p.team && !owner.keeper && !p.hold && far(owner, p) < .85) { hand.go = 0; const from = owner; if (random() < .6) { owner = last = p; from.stun = .5; from.hold = .6; tell(`${name(p.id)}, 뺏었습니다!`, true); } else p.stun = .35; } return; }
      const [fx, fy] = { E: [1, 0], W: [-1, 0], S: [0, 1], N: [0, -1] }[p.dir]; Object.assign(ball, { x: p.x + fx * .42, y: p.y + fy * .42, z: 0, vx: 0, vy: 0, vz: 0 }); ball.spin += p.moved * 4;
      const foes = players.filter(q => q.team !== p.team && !q.keeper), foe = nearest(foes, p); if (!foe.stun && !foe.hold && far(foe, p) < .5 && random() < dt * 1.1) { owner = last = foe; p.stun = .4; p.hold = .6; foe.think = .3; tell(`${name(foe.id)}, 뺏었습니다!`); return; }
      if (hand.go <= 0) return; hand.go = 0;
      if (Math.hypot(gx - p.x, CY - p.y) < 4.6) { kick(p, gx + way * .6, CY + clamp(hand.y * .8 + (random() * 2 - 1) * .45, -1.25, 1.25) * GOAL, 9 + random() * 1.5, 1 + random() * 1.4); shot = { by: p, tried: false }; tell(`${name(p.id)}, 슛!`, true); return; }
      const mates = players.filter(q => q.team === p.team && q !== p && !q.keeper), to = mates.sort((a, b) => score(b) - score(a))[0]; function score(q) { const l = far(q, p) || 1; return ((q.x - p.x) * hand.x + (q.y - p.y) * hand.y) / l * 2 + way * (q.x - p.x) * .2 - l * .1; } kick(p, to.x + way * .4, to.y, clamp(far(to, p) * 1.7, 3.6, 7), .4); tell(`${name(p.id)}, ${name(to.id)}에게!`);
    }
    function kick(p, x, y, power, lift = 0) {
      const d = Math.hypot(x - ball.x, y - ball.y) || 1;
      ball.vx = (x - ball.x) / d * power; ball.vy = (y - ball.y) / d * power; ball.vz = lift;
      owner = null; last = p; p.kick = .35; p.hold = .5;
    }
    function goal(team) {
      const by = (shot && shot.by) || last || players[team * 4 + 3], own = by.team !== team;
      game.score[team]++; game.scorers.push(own ? null : by.id);
      const now = `${game.score[0]} 대 ${game.score[1]}`;
      tell(own ? `아, 자책골입니다! ${now}!` : pick([`${name(by.id)}, 골! ${now}!`, `들어갔습니다! ${name(by.id)}! ${now}!`, `${name(by.id)}의 마무리! ${now}!`]), true);
      Object.assign(ball, { vx: 0, vy: 0, vz: 0, z: 0 }); owner = shot = null; pause = 2.8; start = 1 - team;
    }
    function finish() {
      const [a, b] = game.score; game.over = true; owner = shot = null;
      tell(a === b ? `경기 끝! ${a} 대 ${b}, 무승부입니다!` : `경기 끝! ${a} 대 ${b}, ${TEAM[a > b ? 0 : 1]} 승리!`, true);
    }
    function withBall(p, dt) {
      const way = p.team ? -1 : 1, gx = p.team ? PITCH.x0 : PITCH.x1, foes = players.filter(q => q.team !== p.team), foe = nearest(foes, p), near = far(foe, p), left = Math.hypot(gx - p.x, CY - p.y);
      p.think -= dt;
      if (p.think <= 0) {
        p.think = .3 + random() * .35; p.side = (random() - .5) * 3.6;
        const room = q => Math.min(...foes.map(f => far(f, q))) + way * q.x * .3, open = players.filter(q => q.team === p.team && q !== p && !q.keeper).sort((a, b) => room(b) - room(a))[0];
        if (!p.keeper && (left < 1.7 || (left < 3.6 && random() < .26))) {
          kick(p, gx + way * .6, CY + (random() * 2 - 1) * GOAL * (random() < .4 ? 2 : .9), 7.5 + random() * 2.5, 1 + random() * 1.8);
          shot = { by: p, tried: false }; tell(pick([`${name(p.id)}, 슛!`, `${name(p.id)} 때립니다!`]));
        } else if (p.keeper || (near < 1.1 && random() < .6) || random() < .14) {
          kick(p, open.x + way * .5, open.y, clamp(far(open, p) * 1.7, 3.6, 7), .4); tell(`${name(p.id)}, ${name(open.id)}에게!`);
        }
      }
      if (owner !== p) return;
      const dodge = near < 1.2 && (foe.x - p.x) * way > 0 ? (p.y >= foe.y ? 1 : -1) * 1.4 : 0;
      run(p, p.keeper ? p : { x: gx - way * .6, y: clamp(CY + p.side * .6 + dodge, PITCH.y0 + .3, PITCH.y1 - .3) }, dt, 2.7);
      const [fx, fy] = { E: [1, 0], W: [-1, 0], S: [0, 1], N: [0, -1] }[p.dir];
      ball.x = p.x + fx * .42; ball.y = p.y + fy * .42; ball.z = 0; ball.vx = ball.vy = ball.vz = 0; ball.spin += p.moved * 4;
      if (!p.keeper && !foe.stun && near < .62 && random() < dt * 2) { owner = last = foe; p.stun = .5; p.hold = .6; foe.think = .3; tell(pick([`${name(foe.id)}, 뺏었습니다!`, `${name(foe.id)}의 깔끔한 수비!`])); }
    }
    function roll(dt) { // 아무도 잡지 않은 공
      ball.x += ball.vx * dt; ball.y += ball.vy * dt; ball.z = Math.max(0, ball.z + ball.vz * dt); ball.spin += Math.hypot(ball.vx, ball.vy) * dt * 3;
      ball.vz = ball.z > 0 ? ball.vz - 9 * dt : Math.abs(ball.vz) > .8 ? Math.abs(ball.vz) * .5 : 0;
      const drag = Math.exp(-dt * (ball.z > .05 ? .2 : .9)); ball.vx *= drag; ball.vy *= drag;
      if (ball.y < PITCH.y0 || ball.y > PITCH.y1) { ball.y = clamp(ball.y, PITCH.y0, PITCH.y1); ball.vy *= -.6; }
      const end = ball.x > PITCH.x1 ? 0 : ball.x < PITCH.x0 ? 1 : -1;
      if (end >= 0) {
        if (Math.abs(ball.y - CY) < GOAL && ball.z < 1.2) return goal(end);
        ball.x = clamp(ball.x, PITCH.x0, PITCH.x1); ball.vx *= -.5;
        if (shot) { tell(pick(['아, 살짝 빗나갔습니다!', '골대 옆으로 지나갑니다!'])); shot = null; }
      }
      for (const p of players) {
        if (p.hold || p.stun || ball.z > 1.3 || far(p, ball) > (p.keeper ? .6 : .45)) continue;
        if (shot && p.team === shot.by.team) continue;
        if (shot && !shot.tried) { // 골키퍼나 수비수가 막을 기회는 한 번이다
          shot.tried = true;
          if (random() > (p.keeper ? .72 : .4)) { p.hold = .5; continue; }
          tell(pick([`${name(p.id)}, 막았습니다!`, `${name(p.id)}의 선방!`]), p.keeper);
        } else if (shot) continue;
        owner = last = p; shot = null; p.think = p.keeper ? .7 : .25; return;
      }
      if (shot && Math.hypot(ball.vx, ball.vy) < 2) shot = null;
    }
    function step(dt) {
      line = null; if (game.over) return null;
      game.time += dt; quiet -= dt; if (hand) { hand.idle += hand.x || hand.y ? 0 : dt; hand.go = Math.max(0, hand.go - dt); }
      for (const p of players) { p.kick = Math.max(0, p.kick - dt); p.hold = Math.max(0, p.hold - dt); p.stun = Math.max(0, p.stun - dt); p.moved = 0; }
      if (pause > 0) {
        pause -= dt; for (const p of players) run(p, p.striker && p.team === start ? { x: CX + (start ? .4 : -.4), y: CY } : spot(p.team, p.f, p.s), dt, 3.4);
        if (pause > 0) return line;
        if (game.time >= length) { finish(); return line; }
        Object.assign(ball, { x: CX, y: CY, z: 0 }); owner = last = players.find(p => p.team === start && p.striker); owner.think = .4;
        if (game.time < 2) tell('자, 옥상 더비 시작합니다!', true);
        return line;
      }
      if (game.time >= length && !shot) { finish(); return line; }
      const free = !owner, field = players.filter(p => !p.keeper), aim = { x: ball.x + ball.vx * .25, y: ball.y + ball.vy * .25 };
      const chase = [0, 1].map(team => nearest(field.filter(p => p.team === team && p !== owner && !mine(p)), free ? aim : ball));
      for (const p of players) {
        if (p === owner) continue; if (mine(p)) { byHand(p, dt); continue; }
        const has = owner && owner.team === p.team, up = (p.team ? PITCH.x1 - ball.x : ball.x - PITCH.x0) / LONG;
        if (p.keeper) { run(p, far(p, ball) < 1.3 && free && !shot ? aim : { x: spot(p.team, .035, 0).x, y: CY + clamp((ball.y - CY) * .5, -.75, .75) }, dt, shot ? 2.6 : 2); continue; }
        if (p === chase[p.team] && !has) { run(p, free ? aim : { x: ball.x, y: ball.y }, dt, free ? 3.4 : 3); continue; }
        const to = spot(p.team, clamp(p.f + (up - .45) * .8 + (has ? .16 : -.06), .1, .92), clamp(p.s + Math.sin(game.time * .9 + p.f * 20) * .3, -1, 1));
        run(p, to, dt, 2.6);
      }
      if (owner && mine(owner)) byHand(owner, dt); else if (owner) withBall(owner, dt); else roll(dt);
      for (const p of players) for (const q of players) { // 겹치지 않게 조금씩 비켜 선다
        const d = far(p, q); if (p === q || d > .6 || d < .001) continue;
        const push = (.6 - d) * .5 * Math.min(1, dt * 12); p.x += (p.x - q.x) / d * push; p.y += (p.y - q.y) / d * push;
      }
      for (const p of players) { p.x = clamp(p.x, PITCH.x0 + .1, PITCH.x1 - .1); p.y = clamp(p.y, PITCH.y0 + .1, PITCH.y1 - .1); }
      return line;
    }
    return game;
  }
  const api = { create, PITCH, TEAM, GOAL, MID: [CX, CY] };
  if (typeof module !== 'undefined') module.exports = api; else root.Match = api;
})(typeof window === 'undefined' ? globalThis : window);
</script>
<script>
(function () {
  var root = document.getElementById('lw-match'); if (!root || !window.Match) return;
  var NAME = {minju:'민주', vice:'포든', heeji:'희지', boss:'메디슨', bird:'버드', yuna:'윤아', seoyeon:'나연', winter:'윈터'};
  var c = root.querySelector('canvas'), g = c.getContext('2d'), P = window.Match.PITCH, K = c.width / (P.x1 - P.x0), game, last, line, seen = true;
  function X(x) { return (x - P.x0) * K; } function Y(y) { return (y - P.y0) * K; }
  function start() { game = window.Match.create({ name: function (id) { return NAME[id]; } }); line = '곧 시작합니다'; last = 0; }
  function draw() {
    g.fillStyle = '#2f8f5b'; g.fillRect(0, 0, c.width, c.height);
    g.strokeStyle = '#ffffff99'; g.lineWidth = 2; g.strokeRect(2, 2, c.width - 4, c.height - 4);
    g.beginPath(); g.moveTo(c.width / 2, 0); g.lineTo(c.width / 2, c.height); g.stroke();
    var mid = window.Match.MID[1], goal = window.Match.GOAL;
    g.lineWidth = 8; [2, c.width - 2].forEach(function (x) { g.beginPath(); g.moveTo(x, Y(mid - goal)); g.lineTo(x, Y(mid + goal)); g.stroke(); });
    g.font = '700 14px sans-serif'; g.textAlign = 'center';
    game.players.forEach(function (p) { g.fillStyle = p.team ? '#7c5cff' : '#ff6b6b'; g.beginPath(); g.arc(X(p.x), Y(p.y), 11, 0, 7); g.fill(); g.fillStyle = '#fff'; g.fillText(NAME[p.id], X(p.x), Y(p.y) - 15); });
    g.fillStyle = '#fff'; g.beginPath(); g.arc(X(game.ball.x), Y(game.ball.y) - game.ball.z * 14, 6, 0, 7); g.fill();
    root.querySelector('[data-score]').textContent = '메디슨팀 ' + game.score[0] + ' : ' + game.score[1] + ' 윤아팀';
    root.querySelector('[data-line]').textContent = line;
  }
  function tick(t) {
    var dt = last ? Math.min(.05, (t - last) / 1000) : 0; last = t;
    if (seen && dt) { line = game.step(dt) || line; draw(); }
    requestAnimationFrame(tick);
  }
  if (window.IntersectionObserver) new IntersectionObserver(function (e) { seen = e[0].isIntersecting; }).observe(c);
  root.querySelector('button').addEventListener('click', function () { start(); draw(); });
  start(); draw(); requestAnimationFrame(tick);
})();
</script>

---

## 구현 1: 포지션은 숫자 두 개

```js
// [직원, 자기 골대에서 앞으로 0~1, 옆으로 -1~1]. 첫 번째가 골키퍼, 마지막이 공격수다.
const LINEUP = [[['minju', .03, 0], ['vice', .28, -.1], ['heeji', .42, .7], ['boss', .47, -.5]], [['bird', .03, 0], ['yuna', .28, .1], ['seoyeon', .4, -.7], ['winter', .47, .5]]];
const spot = (team, f, s) => ({ x: team ? PITCH.x1 - f * LONG : PITCH.x0 + f * LONG, y: CY + s * 2.2 });
```

**왜 이렇게 짰나.** 자리를 화면 좌표가 아니라 **"자기 골대에서 얼마나 앞, 옆으로 어디"**로 적는다. 두 팀은 `spot`의 `x`만 뒤집으면 된다. 절대 좌표로 적으면 경기장 크기를 바꿀 때 16개를 다시 써야 한다. 공격할 때는 이 `f`에 공의 전진 정도를 더해 대열 전체가 밀고 올라간다.

```js
const to = spot(p.team, clamp(p.f + (up - .45) * .8 + (has ? .16 : -.06), .1, .92), clamp(p.s + Math.sin(game.time * .9 + p.f * 20) * .3, -1, 1));
```

**왜 이렇게 짰나.** `up`은 공이 우리 진영에서 얼마나 멀리 갔는지다. 공을 가졌으면 +0.16, 아니면 -0.06이다. `sin` 항이 없으면 공 없는 선수가 말뚝처럼 서 있고, `p.f * 20`으로 **위상**을 어긋나게 해 같이 흔들리지 않게 한다.

---

## 구현 2: 순간 이동 대신 가속

```js
function run(p, to, dt, max) {
  const dx = to.x - p.x, dy = to.y - p.y, d = Math.hypot(dx, dy), want = p.stun ? 0 : Math.min(max, d * 5);
  p.speed = clamp(want, p.speed - 16 * dt, p.speed + 10 * dt);
  const go = Math.min(d, p.speed * dt); p.moved = go;
  if (d > .01) { p.x += dx / d * go; p.y += dy / d * go; }
```

**왜 이렇게 짰나.** 위치를 넣지 않고 **속도를 조금씩 바꾼다.** `min(max, d * 5)`는 목표 가까이에서 느려지게 하는 비례 제어다. 가속 10, 감속 16으로 멈추는 쪽이 더 빠르다. `Math.min(d, …)`가 **없으면** 목표를 지나쳤다가 되돌아오며 제자리에서 떤다. `stun`(뺏긴 직후)은 목표 속도를 0으로 만드는 것으로 끝난다.

---

## 구현 3: 골키퍼가 막을 기회는 한 번

```js
for (const p of players) {
  if (p.hold || p.stun || ball.z > 1.3 || far(p, ball) > (p.keeper ? .6 : .45)) continue;
  if (shot && p.team === shot.by.team) continue;
  if (shot && !shot.tried) { // 골키퍼나 수비수가 막을 기회는 한 번이다
    shot.tried = true;
    if (random() > (p.keeper ? .72 : .4)) { p.hold = .5; continue; }
    tell(pick([`${name(p.id)}, 막았습니다!`, `${name(p.id)}의 선방!`]), p.keeper);
  } else if (shot) continue;
  owner = last = p; shot = null; p.think = p.keeper ? .7 : .25; return;
}
```

**왜 이렇게 짰나.** 이 판정은 **매 프레임** 돈다. 공이 골키퍼 옆에 머무는 동안 여러 번 검사된다. `shot.tried`가 **없으면** 72% 확률을 프레임 수만큼 다시 굴려 거의 모든 슛이 막힌다. 프레임이 $$n$$번일 때 한 번도 못 막을 확률이 $$0.28^n$$이 되기 때문이다. `ball.z > 1.3`은 머리 위로 뜬 공은 못 잡게 한다.

---

## 구현 4: 난수와 이름을 밖에서 받기

```js
function create({ random = Math.random, name = id => id, length = 75 } = {}) {
```

**왜 이렇게 짰나.** 난수 함수를 인자로 받으면 시험에서 **씨앗이 있는 난수**를 넣어 같은 경기를 똑같이 다시 돌릴 수 있다. 코드 안에서 `Math.random`을 직접 부르면 "아까 그 이상한 장면"을 재현할 수 없다. 아래 측정도 이 덕분에 가능했다.

---

## 잰 결과 1: 골은 푸아송 분포가 아니다

**재는 방법.** 위 코드를 Node 22에서 그대로 읽어, 1부터 2,000까지의 씨앗을 준 난수(mulberry32)로 2,000경기를 돌렸다. 한 걸음은 1/30초, 경기 길이는 기본값 75초, 사람 조작은 없다.

축구 골 수는 흔히 **푸아송 분포**로 근사한다. 그렇다면 평균과 분산이 같아야 한다. 재 보니 평균 6.33, 분산 2.17이었다.

| 한 경기 골 | 2 이하 | 3 | 4 | 5 | 6 | 7 | 8 | 9 이상 |
|---|---|---|---|---|---|---|---|---|
| 잰 경기 수 | 5 | 51 | 151 | 362 | 505 | 505 | 296 | 125 |
| 같은 평균의 푸아송 | 98 | 151 | 238 | 302 | 318 | 288 | 228 | 377 |

훨씬 **고르게** 나온다. 골이 나면 2.8초를 쉬고 다시 시작하니, 골 사이 간격이 "완전히 우연"보다 규칙적이다. 짧은 시간에 몰아 넣는 일이 구조적으로 막혀 있다.

## 잰 결과 2: 승률 차이는 어디서 왔나

두 팀의 승률이 47.9%와 36.0%로 꽤 벌어졌다. 후보는 둘이었다. 코드가 선수 목록의 **앞 팀부터 처리**해서, 또는 **자리 숫자**가 달라서. 하나씩 바꿔 봤다.

| 실험 | 첫째 팀 승 | 둘째 팀 승 | 무 |
|---|---|---|---|
| 원본 | 47.9% | 36.0% | 16.1% |
| 두 팀 명단 통째로 맞바꾸기 | 34.0% | 47.6% | 18.4% |
| 두 팀 자리 숫자를 똑같이 | 40.8% | 39.6% | 19.7% |

맞바꾸면 **유리함이 명단을 따라간다.** 처리 순서 때문이 아니다. 자리를 똑같이 맞추면 차이가 거의 사라진다. 원인은 `LINEUP`의 `s` 값(좌우)과 `.42` 대 `.40` 같은 작은 차이였다. 눈으로는 "거의 대칭"인 배치가 승률 12%포인트를 만든 것이다. 지금 코드는 고치지 않았고, 옥상 경기는 결과가 중요하지 않아서 문제로 보지 않는다.

## 잰 결과 3: 한 걸음의 길이

| 초당 걸음 | 평균 골 | 무승부 | 한 경기 계산 시간 |
|---|---|---|---|
| 60 | 6.30 | 16.7% | 약 24ms |
| 30 | 6.33 | 16.1% | 약 11ms |
| 20 | 6.11 | 17.3% | 약 8ms |
| 10 | 5.85 | 17.6% | 약 3ms |

`random() < dt * 2`처럼 확률에 `dt`를 곱해 두어서 30과 60은 거의 같다. 10까지 내려가면 공이 한 걸음에 크게 움직여 잡고 막는 판정이 달라진다. 그래서 위 데모는 한 걸음을 **0.05초 이하로 자른다.** 탭을 오래 두었다 돌아왔을 때 선수가 튀지 않게 하는 장치이기도 하다. 시간은 클라우드 컨테이너(4코어)에서 잰 것이라 기기마다 다르다.

## 잰 결과 4: 골을 줄이는 손잡이

| 바꾼 값 | 평균 골 |
|---|---|
| 먼 거리 슛 확률 0.15 | 5.37 |
| 먼 거리 슛 확률 0.26 (지금) | 6.33 |
| 먼 거리 슛 확률 0.6 | 8.41 |
| 골키퍼 선방 0.5 | 6.89 |
| 골키퍼 선방 0.72 (지금) | 6.33 |
| 골키퍼 선방 0.9 | 5.86 |
| 경기 60초 | 5.03 |
| 경기 120초 | 10.23 |

골키퍼를 아주 잘하게 해도 골은 조금만 준다. **슛을 얼마나 자주 하느냐**가 더 크게 듣는다. "슛 확률을 낮췄다"는 처음의 처방이 맞는 손잡이였던 셈이다.

---

## 한계와 배운 것

- 오프사이드, 파울, 코너킥이 없다. 옆줄과 끝줄에서는 공이 튕긴다.
- 선수는 **팀 전술 없이** 가까운 사람이 공을 쫓고 나머지는 자리를 지킨다.
- 위의 수치는 **사람이 조작하지 않은** 경기다.
- "대칭처럼 보인다"는 확인이 아니다. 씨앗 있는 난수로 수천 번 돌려야 보이는 치우침이 있다.
- 포지션 비유를 회사에 쓸 때도 같다. 직원마다 포지션이 나뉘어 있어도 **속은 같은 AI**라서, 한 직원의 검수를 완전히 다른 사람의 확인처럼 믿지 않는다.

이것으로 MS컴퍼니 연재를 마무리한다. 남은 계획은 3편에 적은 대로, 풋살팀 앱 작업을 실제 주문으로 써 보는 것과 일주일 써 보고 부서를 조정하는 것이다.

### 참고한 곳

- [NIST/SEMATECH e-Handbook — Poisson Distribution](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366j.htm)
- [Glenn Fiedler — Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/)
- [MDN — Window.requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- [Claude Code 문서 — Subagents](https://code.claude.com/docs/en/sub-agents)
