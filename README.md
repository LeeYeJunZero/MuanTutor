# 무안 화상과외 (MuanTutor) — 전남 무안·남악 1:1 화상과외 지역 사이트 (목업)

> 포트폴리오용 목업 사이트입니다. 실제 운영하지 않으며, 상담 신청·개인정보 수집 기능은 없습니다.
> 모든 페이지 맨 위에 "PORTFOLIO" 안내 띠가 표시됩니다. 선생님 소개는 이름을 가린 예시입니다.

- 주소: https://muantutor.kr (GitHub Pages 정적 사이트)
- 메인 1장, 과목 15장, 지역(읍·면) 9장, 학교 39장, 과목별 선생님 소개 페이지를 템플릿 하나로 만듭니다. 학교 페이지에서는 **이번 주 급식표와 이번 달 학사일정을 나이스(NEIS)에서 실시간으로** 불러옵니다.

![첫 화면](docs/images/home.png)

> 스크린샷은 저장소 폴더를 로컬에서 띄우고 헤드리스 Chrome(1280×800, 모바일 390×844)으로 찍었습니다. 학교 페이지의 급식은 찍은 날(2026-12-09) 나이스에서 받아 온 실제 값입니다.

## 사이트 기능

| 페이지 | 주소 | 내용 |
|---|---|---|
| 메인 | `/` | 과목 15개 상담 타일, 숫자 안내 띠, **과목별 커리큘럼 보기**, 지역·학교 링크, 자주 묻는 질문 |
| 과목 | `/math/`, `/english/` … 15개 | 초·중·고 학년별 카드(핵심 내용·목표), **자세한 수업 안내 팝업**, 수업 흐름, 공부법, FAQ |
| 학교 | `/school/<학교명>/` 39곳 | NEIS 기본 정보(개교일·학급 수·주소 등), **급식표(주간)·학사일정(월간) 실시간 조회**, 같은 읍·면 학교 |
| 지역 | `/area/<읍·면>/` 9곳 | 무안 3읍 6면, 법정리 목록, 그 지역 학교 |
| 선생님 | `/teachers/<과목>/` | 과목별 선생님 20명 소개 카드(예시), 아래쪽에 고정된 매칭 버튼 |
| 상담 팝업 | 모든 페이지 | 과목 고르기 → 상담 신청 2단계. 목업이라 신청 폼 대신 안내만 보여 줍니다 |

| 메인 — 과목별 커리큘럼 (수학 선택) | 학교 — 급식표 실시간 조회 |
|---|---|
| ![커리큘럼](docs/images/curriculum.png) | ![급식표](docs/images/school.png) |

| 과목 페이지 — 학년별 카드 | 자세한 수업 안내 팝업 |
|---|---|
| ![과목](docs/images/subject.png) | ![수업 안내 팝업](docs/images/guide.png) |

| 상담 팝업 1단계 — 과목 고르기 | 상담 팝업 2단계 (목업 안내) |
|---|---|
| ![1단계](docs/images/lead-step1.png) | ![2단계](docs/images/lead-step2.png) |

| 선생님 소개 (예시) | 지역 페이지 |
|---|---|
| ![선생님](docs/images/teachers.png) | ![지역](docs/images/area.png) |

| 모바일 첫 화면 | 모바일 — 아래에서 올라오는 시트 |
|---|---|
| <img src="docs/images/mobile.png" width="260" alt="모바일"> | <img src="docs/images/mobile-guide.png" width="260" alt="모바일 시트"> |

## 구현 상세

프레임워크 없이 만들었습니다. 구성은 다음과 같습니다.

- [build.mjs](build.mjs)(397줄): [template.html](template.html)(539줄, CSS와 화면 스크립트를 함께 담은 틀)에 값을 채워 모든 페이지를 만듭니다.
- 데이터: [data/](data/) 폴더의 JSON
- 학교 페이지 전용 스크립트: [school.js](school.js)(96줄)

**만든 결과물(HTML)도 저장소에 함께 커밋합니다.** GitHub Pages가 별도 빌드 없이 그대로 보여 줍니다.

아래 코드는 저장소에 있는 실제 코드에서 뽑았습니다(일부 줄임).

### 1. 템플릿 하나로 모든 페이지 만들기

`template.html` 안의 `{{TITLE}}`, `{{MAIN}}` 같은 자리를 값으로 바꿉니다.

- **빠진 값이 있으면 빌드를 멈춥니다**(`assert`). 그래서 빈 칸이 남은 페이지는 만들어지지 않습니다.
- 페이지 깊이에 맞춰 `<base href="../../">`를 넣습니다. 그래서 모든 페이지에서 같은 상대 링크를 쓸 수 있습니다.

```js
// build.mjs
function page(path, v) {
  const depth = path.split('/').filter(Boolean).length;
  const all = { BASE: depth ? `<base href="${'../'.repeat(depth)}">\n` : '', FOOT: foot, URL: SITE + encodeURI(path), JSONLD: orgLd(), ...v };
  const html = tpl.replace(/\{\{(\w+)\}\}/g, (m, k) => { assert.ok(k in all, `빠진 값: ${k} (${path})`); return all[k]; });
  if (path) fs.mkdirSync(path, { recursive: true });
  fs.writeFileSync(path + 'index.html', html);
  pages.push(path);                              // → sitemap.xml
}
```

| 데이터 | 내용 |
|---|---|
| `build.mjs` 안의 `SUBJECTS` | 15과목의 학년별 수업 내용, 고등 과목명(2022 개정 교육과정·2028 수능 기준) |
| `build.mjs` 안의 `REGIONS` | 무안 3읍 6면과 법정리 (위키백과 확인, 2026-11) |
| [data/schools.json](data/schools.json) | NEIS 학교 기본 정보 + 학년별 학급 수 |
| [data/course-highlights.json](data/course-highlights.json), [course-details.json](data/course-details.json) | 학년별 카드의 핵심 내용과 자세한 안내 |
| [data/subject-guide.json](data/subject-guide.json) | 과목별 수업 흐름·공부법 |
| [data/teachers.json](data/teachers.json) | 과목별 선생님 소개 예시 (이름 가림) |

**구조화 데이터**: 모든 페이지에 schema.org 단체 정보를 넣고, FAQ가 있는 페이지에는 `FAQPage`도 넣습니다(검색 결과에 질문·답이 펼쳐지도록).

### 2. 학교 정보 — 빌드할 때 받기, 급식·일정은 볼 때 받기

**기본 정보**: [fetch-schools.mjs](fetch-schools.mjs)를 한 번 실행해 `data/schools.json`에 저장합니다. NEIS `schoolInfo`와 학년별 `classInfo`를 씁니다. 학교 정보가 바뀔 때만 다시 실행합니다.

NEIS는 인증키 없이 부르면 쪽 번호와 상관없이 처음 5건만 줍니다. 그래서 학급 수는 행 대신 `list_total_count`로 셉니다.

```js
// fetch-schools.mjs
// 키 없이 호출하면 쪽 번호와 상관없이 처음 5건만 줌 → 행은 5건까지만 믿고, 개수는 list_total_count 로 셈
async function neis(service, params) {
  const j = await (await fetch(`https://open.neis.go.kr/hub/${service}?` + new URLSearchParams({ Type: 'json', pIndex: 1, pSize: 5, ...params }))).json();
  if (j.RESULT?.CODE === 'INFO-200') return { total: 0, rows: [] };   // 자료 없음
  return { total: j[service][0].head[0].list_total_count, rows: j[service][1].row };
}
```

**급식·학사일정**: 날마다 바뀌므로 방문자 브라우저에서 바로 NEIS를 부릅니다([school.js](school.js)). 서버는 없습니다.

- 같은 이유로 한 번에 5건까지만 오므로 **하루씩 나눠** 부릅니다. 하루 급식은 조·중·석식 최대 3건입니다.
- NEIS에 부담을 주지 않도록 **7일씩 묶어** 동시에 보냅니다.
- "다음 주"를 빠르게 여러 번 누르면 응답이 늦게 도착할 수 있습니다. 요청 번호(`req`)를 비교해 **마지막 요청의 결과만** 그립니다.
- 오늘 날짜 카드는 테두리로 강조합니다. 학사일정의 휴업일에는 표시를 붙이고, "토요휴업일"은 뺍니다.
- 학교 데이터는 `textContent`로만 넣습니다. NEIS 응답에 HTML이 섞여 있어도 실행되지 않습니다.

```js
// school.js — 7개씩 끊어서 동시에 요청 (NEIS 과부하 방지)
const byDays = async (days, fn) => {
  const out = [];
  for (let i = 0; i < days.length; i += 7) out.push(...await Promise.all(days.slice(i, i + 7).map(fn)));
  return out;
};
// '혼합곡밥 (5)<br/>수제비국 (5.6.9.)' → ['혼합곡밥', '수제비국']  (알레르기 번호 제거)
const dishes = (s) => String(s || '').split(/<br\s*\/?>/i).map((x) => x.replace(/\s*\([\d.\s]+\)\s*$/, '').trim()).filter(Boolean);

const showMeals = async () => {
  const req = ++mealReq;
  rows = await byDays(days, (d) => neis('mealServiceDietInfo', { MLSV_YMD: ymd(d) }));
  if (req !== mealReq) return;            // 그사이 다른 주를 눌렀으면 버림
  // … 월~금 카드 그리기, 오늘이면 'today' 클래스
};
```

주말에 들어오면 처음부터 다음 주 급식을 보여 줍니다(`week = 토·일 ? 1 : 0`).

### 3. 메인 "수업 커리큘럼 알아볼까요?" — 다시 누르면 닫히는 탭

15과목의 패널을 **모두 HTML에 넣어 두고**(검색에 노출되도록) 하나만 보이게 합니다.

- 이미 선택된 과목을 다시 누르면 닫힙니다.
- 아무것도 고르지 않았을 때는 "과목을 고르면 이런 내용을 보여 드려요"라는 미리보기 안내가 나옵니다.

```js
// template.html
document.querySelectorAll('[data-cur]').forEach((b) => b.addEventListener('click', () => {
  const cur = b.getAttribute('aria-selected') === 'true' ? '' : b.dataset.cur;   // 같은 버튼 → 닫기
  document.querySelectorAll('[data-cur]').forEach((x) => x.setAttribute('aria-selected', x.dataset.cur === cur));
  document.querySelectorAll('[data-panel]').forEach((p) => { p.hidden = p.dataset.panel !== cur; });
  document.querySelector('[data-cur-hint]').hidden = !!cur;
}));
```

### 4. 팝업 두 가지 — `<dialog>` + 열림·닫힘 연출

브라우저 기본 `<dialog>`와 `showModal()`을 썼습니다. 그래서 다음은 브라우저가 알아서 처리합니다.

- 팝업 밖으로 초점이 나가지 않게 막기
- Esc 키로 닫기
- 뒤 화면 가리기(`::backdrop`)

팝업이 열려 있는 동안은 `body.lock`으로 뒤 화면 스크롤을 막습니다.

**상담 팝업(`#lead`) — 2단계**

`data-at` 값 하나로 다음 두 가지를 함께 바꿉니다.

- 보이는 단계
- 위쪽 진행 막대 (1단계: 한 칸, 2단계: 두 칸 채움)

과목 페이지에서 열면 그 과목을 고른 상태로 바로 2단계부터 시작합니다.

```css
.dlg [data-step]{display:none}
.dlg[data-at="1"] [data-step="1"],.dlg[data-at="2"] [data-step="2"]{display:block}
.dlg[data-at="1"] .prog span:nth-child(1),.dlg[data-at="2"] .prog span:nth-child(-n+2){background:var(--pri)}
```

**자세한 수업 안내 팝업(`#guide`)**

- 학년별 카드 안의 `<details>` 내용은 검색에 노출되도록 그대로 둡니다.
- 사용자가 "자세한 수업 안내"를 누르면 그 내용을 **복사해서** 팝업에 보여 줍니다.
- 팝업 아래쪽 신청 버튼에는 "초등 수학 30분 무료수업 신청"처럼 학년과 과목을 채워 넣습니다.

```js
const showGuide = (card) => {
  const lv = card.querySelector('h3').firstChild.textContent.trim();
  const det = card.querySelector('.level-detail').cloneNode(true);
  det.querySelector('summary').remove();
  gd.querySelector('[data-g-title]').textContent = `${lv} ${preset}과외 수업 안내`;
  gd.querySelector('[data-g-body]').innerHTML = `<h3>핵심 내용</h3>${pick('.level-points')}${pick('.level-goal')}<h3>자세한 안내</h3><div class="g-detail">${det.innerHTML}</div>`;
  gd.showModal(); document.body.classList.add('lock');
};
```

**열림·닫힘 연출**

- `<dialog>`는 닫힐 때 바로 사라집니다. 그래서 `closing` 클래스를 먼저 붙여 0.18초 동안 사라지는 애니메이션을 보여 준 뒤 `close()`를 부릅니다.
- 같은 팝업을 빠르게 여러 번 닫으려 해도 한 번만 처리합니다.

```js
const shut = (d) => { if (!d.open || d.classList.contains('closing')) return; d.classList.add('closing'); setTimeout(() => { d.classList.remove('closing'); d.close(); }, 180); };
```

## 화면(UI) 효과

| 효과 | 어디서 | 구현 |
|---|---|---|
| 팝업 튀어나옴 | 상담·수업 안내 팝업 | `popIn` 0.32초: 아래에서 올라오며 0.95→1배. 살짝 튕기도록 `cubic-bezier(.2,.9,.3,1.15)` |
| 팝업 사라짐 | 닫을 때 | `popOut` 0.18초 + 배경 `fadeOut` |
| 배경 흐림 | 팝업 뒤 | `::backdrop{background:rgba(8,18,44,.6);backdrop-filter:blur(3px)}` |
| 단계 넘김 | 상담 팝업 1→2단계 | 새 단계가 오른쪽에서 밀려 들어옴 (`stepIn`) |
| 내용 차례로 등장 | 수업 안내 팝업 본문 | 문단마다 0.04초씩 늦게 `stepIn` |
| 모바일 시트 | 560px 이하 수업 안내 | 화면 아래에 붙어 위로 올라오는 시트(`sheetIn`), 위쪽 모서리만 둥글게 |
| 카드 들어 올림 | 과목 페이지 학년별 카드 | 마우스를 올리면 8px 떠오르며 1.025배, 파란 테두리와 그림자 (`transition: transform .22s`) |
| 유리 같은 상단 메뉴 | 스크롤할 때 | `backdrop-filter: saturate(180%) blur(12px)` |
| 첫 화면 배경 | 메인 | 남색 바탕에 파랑·주황 원형 그라데이션 두 개와 옅은 격자 |
| 커리큘럼 패널 | 과목을 고를 때 | `curIn`: 살짝 아래에서 올라오며 나타남 |
| 고정 매칭 버튼 | 선생님 페이지 | 화면 아래쪽에 떠 있는 "수학 선생님 매칭 · 30분 무료수업" |

```css
@keyframes popIn{from{opacity:0;transform:translateY(24px) scale(.95)}to{opacity:1;transform:none}}
@keyframes popOut{to{opacity:0;transform:translateY(12px) scale(.97)}}
@keyframes stepIn{from{opacity:0;transform:translateX(16px)}to{opacity:1;transform:none}}
.dlg[open],.guide[open]{animation:popIn .32s cubic-bezier(.2,.9,.3,1.15)}
.dlg.closing,.guide.closing{animation:popOut .18s ease forwards}
.g-body>*{animation:stepIn .35s ease both}.g-body>:nth-child(2){animation-delay:.04s}.g-body>:nth-child(3){animation-delay:.08s}
@media (max-width:560px){.guide{margin:auto 0 0;border-radius:22px 22px 0 0}.guide[open]{animation:sheetIn .34s cubic-bezier(.2,.8,.2,1)}}
@media (prefers-reduced-motion:reduce){.dlg[open],.guide[open],.dlg.closing,.guide.closing,.dlg [data-step],.g-body>*{animation:none!important}}
```

기기에서 **동작 줄이기**를 켠 방문자에게는 팝업 연출과 전환 효과를 모두 끕니다.

## 빌드·배포

```bash
node fetch-schools.mjs   # (학교 정보가 바뀌었을 때만) NEIS → data/schools.json
node build.mjs           # 모든 index.html 과 sitemap.xml 다시 만들기
```

만든 파일을 커밋해 `main`에 push하면 GitHub Pages가 그대로 보여 줍니다(`CNAME` = muantutor.kr, `.nojekyll`).
