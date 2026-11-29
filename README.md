<div align="center">

# 🧪 ontology-coding-bench

**코딩 AI에게 온톨로지를 주면 정말 더 잘 짤까?**

[짝 실험: ontology-sql-bench (DB 챗봇)](https://github.com/kyungchan3007/ontology-sql-bench) · [원 영상: 단테 — 온톨로지 실험](https://www.youtube.com/watch?v=bZJa_I8EnUc)

![Node](https://img.shields.io/badge/node-22-339933?logo=node.js&logoColor=white)
![Tests](https://img.shields.io/badge/hidden%20tests-38-blue)
![Models](https://img.shields.io/badge/models-Haiku%205.5%2C%20Sonnet%205.5-8A2BE2)
![Status](https://img.shields.io/badge/status-3차%20실행%20완료-brightgreen)

</div>

| 기간 | 형태 | 역할 |
| --- | --- | --- |
| 2026.10.29 ~ 2026.11.02 | 개인 실험 | 기획, 설계, 과제 제작, 검증 (구현은 Claude Code) |

---

## 1. 실험 소개

실제 프로젝트에서 AI 에이전트에게 온톨로지, PRD, SDD를 모두 만들어 주었습니다. 같은 사실이 세 문서에 겹쳐 만들고 맞추는 비용이 컸고, "꼭 온톨로지까지 필요할까?"라는 고민이 생겼습니다. 이후 [단테](https://www.youtube.com/watch?v=bZJa_I8EnUc) 채널 영상에서 작은 과제는 스펙 하나로 충분하고, 도메인이 두꺼운 과제에서는 온톨로지가 정확도를 올린다는 내용을 접했습니다.

이 저장소는 영상의 코딩 실험을 가상회사 '온톨컴퍼니'의 연차휴가 도메인으로 다시 측정한 것입니다. 모델이 미리 알 수 없는 회사 규칙과 경계값 함정이 많은 모듈 개발에도 온톨로지가 필요한지 확인했습니다. 같은 과제를 지식 문서만 바꿔 Claude Code에 맡기고, 숨은 테스트로 채점했습니다.

<details>
<summary><b>영상의 숫자와 두 실험 결과 비교</b></summary>

**영상이 보여 준 숫자**

| 실험 | 지식 없이 | 온톨로지 |
|---|---:|---:|
| 2023년 연구, GPT-4, 보험 DB | 16% | 54% |
| 영상, Claude, 보험 DB | 62% | 77~82% |
| 영상, Claude, 따릉이 코딩 | - | 100% |

- 2023년 연구: GPT-4가 SQL로 바로 답하면 16%, 온톨로지 기반 지식 그래프로 답하면 54%였습니다.
- 영상: 모델이 좋아져 스키마만으로 62%였고, 온톨로지를 주면 +15~20%p였습니다.
- 따릉이 코딩: 지식을 하나라도 넣으면 100%였고, 온톨로지를 더해도 비용만 늘었습니다.

**두 실험 결과**

| 실험 | 지식 없이 | 온톨로지 | 스펙 |
|---|---:|---:|---:|
| 연차 코딩 (이 저장소) | 44~47% | 100% | 100% |
| 인사 DB 챗봇 ([ontology-sql-bench](https://github.com/kyungchan3007/ontology-sql-bench)) | 67% | 97~100% | 97~100% |

- 연차 코딩의 "지식 없이"는 과제 설명만, 챗봇의 "지식 없이"는 스키마만 준 조건입니다.
- 코딩은 영상과 같았습니다. 문서만 있으면 형태는 상관없었습니다.
- 챗봇은 영상보다 차이가 컸습니다(스키마만 67% → 규칙 문서 97~100%, +30%p). 다만 온톨로지와 스펙의 차이는 작아, 핵심은 온톨로지라는 형식보다 회사 규칙이 문서에 있느냐였습니다.

</details>

## 2. 결과 한눈에

- **지식 문서는 필수였습니다.** 하나라도 주면 정답률 100%, 주지 않으면 44~47%였습니다.
- **문서 형태는 정확도에 차이가 없었습니다.** 온톨로지, spec, 원본 규정 모두 100%였고, spec(PRD+SDD)이 가장 저렴하고 빨랐습니다.
- **작은 과제에서 역할 분리와 높은 effort는 비용만 늘렸습니다.** 가성비 1위는 Sonnet + spec + effort low($0.27, 29초)였습니다.

| 회차 | 바꾼 것 | 조건 | Haiku 정답률 | Haiku 비용 | Sonnet 정답률 | Sonnet 비용 |
|---|---|---|---:|---:|---:|---:|
| 1차 (10-29, 24회) | 지식 문서 | task-only | 44% | $1.41 | 47% | $0.38 |
| | | ontology | 100% | $1.18 | 100% | $0.45 |
| | | spec | 100% | **$0.92** | 100% | **$0.39** |
| | | both | 100% | $1.11 | 100% | $0.48 |
| 2차 (11-01, 18회) | effort (spec 고정) | low | 100% | **$0.58** | 100% | **$0.27** |
| | | medium | 100% | $0.91 | 100% | $0.28 |
| | | high | 100% | $0.91 | 100% | $0.41 |
| 3차 (11-01, 18회) | 역할 분리 (원본 규정만) | solo | 100% | **$1.19** | 100% | **$0.43** |
| | | plan-gen | 100% | $2.90 | 100% | $1.58 |
| | | gen-eval | 100% | $3.96 | 100% | $1.99 |

<sub>비용은 1회 평균입니다. 다음에 확인할 것은 정확도가 100% 밑으로 떨어지는 어려운 과제와 drift, json 조건([#1](https://github.com/kyungchan3007/ontology-coding-bench/issues/1), [#2](https://github.com/kyungchan3007/ontology-coding-bench/issues/2))입니다.</sub>

<details>
<summary><b>1차: 지식 문서 비교 상세 (2026-10-29, 24회)</b></summary>

| 조건 | Haiku 시간, 턴 | Sonnet 시간, 턴 |
|---|---:|---:|
| task-only | 199s, 6.0 | 60s, 6.0 |
| ontology | 130s, 6.7 | 68s, 6.3 |
| spec | **100s**, 7.3 | **49s**, 6.7 |
| both | 114s, 10.7 | 64s, 8.0 |

- spec(PRD+SDD)이 두 모델 모두에서 가장 저렴하고 빨랐습니다.
- both는 spec보다 비쌌습니다(Haiku +21%, Sonnet +24%). 턴도 늘었습니다(Haiku 7.3 → 10.7).
- ontology는 spec보다 비쌌습니다(Haiku +29%, Sonnet +17%). 거의 같았던 원 영상과 다른 점입니다.
- 원 영상과 같은 방향으로, 작은 과제에서는 스펙 하나면 충분했습니다.
- 총비용은 $18.97입니다.
- 원본: [`results/2026-10-29-run1.md`](results/2026-10-29-run1.md)

</details>

<details>
<summary><b>2차: effort 비교 상세 (2026-11-01, 18회)</b></summary>

> 조건 `spec`을 고정하고 `--effort`만 바꿨습니다. 근거: [Claude Code 비용 문서](https://code.claude.com/docs/en/costs)

| 모델 | effort | 정답률 | 비용 | 시간 | 생각 토큰 |
|---|---|---:|---:|---:|---:|
| Haiku | low | 100% | **$0.58** | **55s** | 8.9k |
| Haiku | medium | 100% | $0.91 | 90s | 15.7k |
| Haiku | high | 100% | $0.91 | 101s | 18.5k |
| Sonnet | low | 100% | **$0.27** | **29s** | 1.1k |
| Sonnet | medium | 100% | $0.28 | 31s | 1.3k |
| Sonnet | high | 100% | $0.41 | 57s | 3.7k |

- low로 내려도 18회 전부 38/38이었습니다.
- high 대비 비용은 Haiku −37%, Sonnet −34%였고, 시간은 약 절반이었습니다.
- 1차의 기본값(미지정)은 high와 거의 같았습니다.
- 한계: 쉬운 과제라 정확도가 떨어지는 지점은 보지 못했습니다.
- 원본: [`results/2026-11-01-run2-effort.md`](results/2026-11-01-run2-effort.md)

</details>

<details>
<summary><b>3차: 계획, 생성, 평가 역할 분리 상세 (2026-11-01, 18회)</b></summary>

> 원본 규정 `source.md`만 제공했습니다. 근거: [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)

| 방식 | 흐름 |
|---|---|
| solo | 구현 |
| plan-gen | 계획(PLAN.md) → 구현 (PLAN.md만 봄) |
| gen-eval | 구현 → 검수(REVIEW.md) → 수정 |

| 모델 | 방식 | 정답률 | 비용 | 시간 | 턴 |
|---|---|---:|---:|---:|---:|
| Haiku | solo | 100% | **$1.19** | **134s** | 7.0 |
| Haiku | plan-gen | 100% | $2.90 | 355s | 18.7 |
| Haiku | gen-eval | 100% | $3.96 | 475s | 23.3 |
| Sonnet | solo | 100% | **$0.43** | **57s** | 6.0 |
| Sonnet | plan-gen | 100% | $1.58 | 265s | 14.3 |
| Sonnet | gen-eval | 100% | $1.99 | 323s | 21.7 |

- 원본 규정만 줘도 solo가 이미 100%였습니다.
- 사람이 쓴 spec과 비교하면 Haiku $0.92 vs $1.19, Sonnet $0.39 vs $0.43으로, 정리된 문서는 정확도가 아니라 비용을 조금 줄였습니다.
- 원본: [`results/2026-11-01-run3-roles.md`](results/2026-11-01-run3-roles.md)

</details>

## 3. 기술 스택

| 영역 | 기술 |
| --- | --- |
| 에이전트 | Claude Code CLI |
| 모델 | Haiku 5.5 (`claude-haiku-5-5`), Sonnet 5.5 (`claude-sonnet-5-5`) |
| 실행, 채점 | Node 22, `node --test` (숨은 테스트 38개), 실행기 `bench/run.mjs`, 조건 정의 `bench/conditions.mjs`, 결과표 `bench/report.mjs` |
| 지식 문서 | Markdown (원본 규정, 온톨로지, PRD, SDD), JSON (`leave-policy.json`) |

## 4. 실험 설계

- **과제**: 온톨컴퍼니의 연차휴가 모듈 `leave.js`를 만듭니다. 함수 4개(`getGrants`, `getBalance`, `requestLeave`, `yearEndPayout`)를 구현해야 합니다.
- **조건**: 모든 조건에 같은 [`task/TASK.md`](task/TASK.md)를 주고, 지식 문서만 바꿨습니다.

  | 조건 | 넣는 지식 문서 |
  |---|---|
  | `task-only` | 없음 |
  | `ontology` | ontology.md |
  | `spec` | prd.md + sdd.md |
  | `both` | ontology + prd + sdd |

- **반복**: 1차는 조건 4개 × 모델 2개 × 3회 = 24회입니다.
- **측정**: 숨은 테스트 38개 기준 정답률, 비용(USD), 시간, 턴 수를 기록했습니다.
- **공정성**: 작업 폴더를 저장소 밖 임시 폴더로 두어 `hidden/`에 접근할 수 없게 했습니다. 사용자 설정과 MCP를 끄고(`--setting-sources project`, `--strict-mcp-config`), 허용 도구는 파일 읽기, 쓰기, 검색과 `node`, `ls`, `cat` 실행만 두었습니다.

<details>
<summary><b>도메인: 온톨컴퍼니 연차휴가 규칙</b></summary>

> 가상회사 규정이라 근로기준법과 다릅니다. 모델이 상식으로 맞히지 못하도록 일부러 비틀었습니다.

| 규칙 | 내용 |
|---|---|
| 1년 미만 | 개근한 달마다 1일 (최대 11일) |
| 첫 연간 연차 | 1주년 달의 다음 달 1일에 14일 |
| 이후 | 매년 1월 1일, 14일 + 근속 1년당 1일 |
| 상한 | 25일 |
| 출근율 80% 미만 | 개근월 수만큼만 |
| 출근 간주 | 육아휴직, 산재 휴업, 예비군 |
| 사용 단위 | 1일, 반차, 반반차 |
| 미사용 연차 | 소멸 없이 수당 지급 |
| 1일 통상임금 | 연봉 ÷ 12 ÷ 209 × 8 |
| 수당 일수 | 0.5일 단위 내림 |

- 전체 규정: [`knowledge/source.md`](knowledge/source.md)
- 원본에서 정하지 않은 것 3개는 각 문서에 미정으로 표시했고, 숨은 테스트는 미정 항목을 건드리지 않습니다.
- R7(사용 순서)은 결과에 영향이 없어 테스트하지 않았습니다.

</details>

<details>
<summary><b>숨은 테스트가 노리는 함정</b></summary>

- 1주년 당일에는 14일이 아직 없고, 다음 달 1일에 생깁니다.
- 1월 1일 입사자는 첫 기준일에 15일입니다(근속 2년).
- 12월 입사자는 1월 1일에 14일을 한 번만 받습니다(28일 아님).
- 결근 52일은 정상이고, 53일부터 출근율 80% 미만입니다.
- 육아휴직 달은 개근월로 셉니다.
- 작년 남은 연차로 올해 신청할 수 없습니다(연말에 수당으로 정산).
- 잔여 8.75일이면 수당은 8.5일분입니다.

</details>

<details>
<summary><b>지식 문서 비교와 과제 API</b></summary>

| 문서 | 형태 | 줄 수 |
|---|---|---|
| source.md | 회사 규정 원문 | 95 |
| ontology.md | 개념, 관계, 규칙 | 125 |
| prd.md | 요구사항 FR | 53 |
| sdd.md | 엔티티, 함수 설계 | 102 |
| leave-policy.json | 값, 공식 | 61 |

- 모두 `source.md` 하나만 근거로 작성했습니다. 담긴 사실은 같고 형태만 달라 공정하게 비교할 수 있습니다.

| 함수 | 돌려주는 것 |
|---|---|
| `getGrants(emp, asOf)` | 발생 내역 목록 |
| `getBalance(emp, usages, asOf)` | 잔여 일수 |
| `requestLeave(emp, usages, req)` | 승인 여부 |
| `yearEndPayout(emp, usages, year)` | 연말 수당 |

- 입력 형식: [`task/TASK.md`](task/TASK.md)
- 조건 정의: [`bench/conditions.mjs`](bench/conditions.mjs)

</details>

## 5. 발견한 것

<details>
<summary><b>지식 문서 없이는 회사 규칙을 전부 틀린 문제</b></summary>

- **현상**: task-only 6회 모두 회사 고유 규칙 7가지에 걸린 테스트를 틀렸습니다.

  | 틀린 횟수 | 규칙 |
  |---:|---|
  | 6/6 | 근속 1년 → 14일 |
  | 6/6 | 1주년 다음 달 1일에 14일 |
  | 6/6 | 월 발생 11일 상한 |
  | 6/6 | 연간 상한 25일 |
  | 6/6 | 출근율 80% 미만 처리 |
  | 6/6 | 전년 잔여 이월 없음 |
  | 6/6 | 수당 0.5일 내림 |
  | 1/6 | 근속 2년 → 15일 |

- **원인**: 모델은 근로기준법(기본 15일)을 기본값으로 짐작했습니다. 그래서 "근속 2년 → 15일"은 대부분 우연히 맞았고, 회사만 아는 규칙(1주년 다음 달, 수당 내림, 이월 없음)은 전부 틀렸습니다.
- **시사점**: 모델이 미리 알 수 없는 회사 규칙은 형태와 관계없이 문서로 넣어 주어야 합니다.

</details>

<details>
<summary><b>Haiku가 Sonnet보다 2.3~3.7배 비쌌던 현상</b></summary>

- **현상**: 1차에서 같은 조건일 때 Haiku 비용이 Sonnet의 2.3~3.7배였습니다.
- **원인**: Haiku의 출력 토큰이 약 3.7배(31k vs 8.5k)였습니다. 더 오래 짜고 더 많이 확인했습니다. 2차에서 보니 Haiku 비용의 대부분은 생각 토큰(출력의 약 75%)이었습니다.
- **시사점**: Haiku 비용은 effort 설정으로 크게 줄었습니다. low로 내리면 정확도 손실 없이 high 대비 37% 줄었습니다.

</details>

<details>
<summary><b>역할 분리가 비용만 늘린 현상</b></summary>

- **현상**: 3차에서 plan-gen은 solo의 2.4~3.7배, gen-eval은 3.3~4.6배 비용이 들었지만 정답률은 모두 100%로 같았습니다.
- **원인**: 원본 규정만 줘도 solo가 이미 100%를 맞히는 과제였습니다.
- **시사점**: 원 글의 교훈과 같은 방향입니다. 검수 담당은 혼자 풀지 못하는 과제에서만 값을 합니다.

</details>

<details>
<summary><b>검수 담당 절반이 테스트를 실행하지 못한 하네스 문제 (<a href="https://github.com/kyungchan3007/ontology-coding-bench/issues/13">#13</a>)</b></summary>

- **현상**: 3차 gen-eval에서 검수 담당 6명 중 3명이 테스트를 실행하지 못하고 코드를 눈으로만 대조했습니다.
- **원인**: `node a && node b` 같은 복합 명령이 권한 설정에서 거부됐습니다.
- **시사점**: 구현이 이미 100%라 정답률 결론은 그대로입니다. 이 문제는 하네스 한계로 이슈 #13에 기록했습니다.

</details>

<details>
<summary><b>(벤치 밖 사례) 문서만 두면 에이전트가 따르지 않은 문제</b></summary>

> 이 저장소의 벤치 결과가 아니라, 별도 실험 프로젝트의 작업 기록을 돌아본 사례입니다. 원인은 기록을 보고 해석한 것입니다.

- **현상**: 중간 규모 실험 프로젝트에서 PRD를 빼고 SDD, 엔티티, 온톨로지로 운영하자 다음 일이 생겼습니다.

  | 겪은 일 | 빠져 있던 것 |
  |---|---|
  | SDD가 PRD 내용으로 채워짐 | 요구사항을 둘 자리 |
  | 설계가 사후 기록으로 남음 | SDD의 설계 칸 |
  | 디자이너가 온톨로지를 거의 안 읽음 | 읽으라는 지시 |
  | 디자이너가 범위 문구를 직접 씀 | 정확한 작업 범위 |
  | 원본 수정 금지인데 기록을 추가함 | 충돌 없는 지시 |

- **원인**
  - PRD를 없애면서 그 내용이 갈 곳을 정하지 않았고, 설계 칸이 없어 구현 판단이 승인 없이 진행됐습니다.
  - 디자이너 27회 중 온톨로지를 직접 찾아본 실행은 1회였습니다. 에이전트 정의와 위임 프롬프트에 온톨로지를 읽으라는 말이 없었고, 위임 프롬프트에 R, P 규칙 번호가 들어간 실행도 0회였습니다. 반면 먼저 읽으라고 명시한 Figma 지도는 만든 뒤 20회 모두 읽었습니다.
  - "패널 정리"라는 지시에 디자이너가 "이번엔 없음"이라는 범위 문구를 직접 썼습니다.
  - 정의는 "Figma를 바꾸면 변경 기록에 남기기", 위임은 "원본을 바로 고치지 않기"로 지시가 충돌했습니다.
- **시사점**
  - 문서를 만들어 두는 것만으로는 에이전트가 따르지 않습니다. 누가, 언제, 무엇을 읽고, 어디까지 할지 명시해야 합니다.
  - 요구사항이 정확하지 않으면 에이전트가 빈칸을 스스로 채웁니다.
  - 문서를 없앨 때는 그 문서가 하던 일을 누가 받을지 함께 정해야 합니다.
- **한계**: 한 프로젝트의 사례이고 통제 실험이 아닙니다. 27회에는 에셋 내보내기처럼 온톨로지가 필요 없는 작업도 포함됩니다. Figma 지도는 위임 프롬프트에서 함께 언급한 경우도 있어 정의 파일만의 효과로 볼 수 없습니다. 온톨로지를 읽지 않아 실제 규칙 위반이 났는지는 확인하지 못했습니다.

</details>

---

<details>
<summary>재현 방법</summary>

```bash
# 정답 구현으로 테스트 검증
npm run test:reference

# AI가 만든 leave.js 채점
LEAVE_MODULE=path/to/leave.js npm run test:reference

# 전체 실험 (24회)
npm run bench

# 일부만 (예: Haiku, spec, 1회)
node bench/run.mjs --models haiku --conditions spec --reps 1

# 결과표 (가장 최근 실행)
npm run report

# 2차, 3차 재현
node bench/run.mjs --conditions spec --efforts low,medium,high --concurrency 2
node bench/run.mjs --conditions source-only --modes solo,plan-gen,gen-eval --concurrency 2
```

| 옵션 | 기본값 |
|---|---|
| `--models` | haiku,sonnet |
| `--conditions` | task-only,ontology,spec,both |
| `--efforts` | default (모델 기본값) |
| `--modes` | solo |
| `--reps` | 3 |
| `--concurrency` | 1 |

- 필요: Node 22, 로그인된 `claude` CLI
- 전체 24회 소요: 약 20분 (동시 2), $18.97

</details>

<details>
<summary>폴더 구조</summary>

```text
knowledge/              지식 문서 (조건별로 골라 넣음)
  source.md             원본 규정 = 정답 기준
  ontology.md           개념, 속성, 관계, 규칙
  prd.md                기능 요구사항 FR-1~10
  sdd.md                Key Entities, 설계, 검증 항목
  leave-policy.json     기계가 읽는 값
task/TASK.md            모든 조건 공통 과제 (함수, 입출력만)
bench/                  조건 정의, 실행 + 채점, 결과표
results/                실행별 결과표, 원자료
runs/                   실행 원본 (git 제외)
hidden/                 AI에게 보여 주지 않음
  reference/leave.js    정답 구현
  tests/                숨은 테스트 38개
```

</details>
