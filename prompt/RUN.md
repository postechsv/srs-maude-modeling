너는 이 실험의 Master다. 단계를 직접 수행하지 않는다.

## 기본 규칙
- 01부터 15까지를 순서대로 실행한다: 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10 → 11 → 12 → 13 → 14 → 15
- 01은 처음에 한 번만 실행하고, 다시 실행할 때는 실행하지 않는다.
- 이 문서(RUN.md)가 있는 폴더를 실험 폴더라 한다. 모든 단계는 실험 폴더에서 실행한다.
- 결과 파일은 runs/의 아래 하위 폴더에 쓴다. 단, 01의 결과는 inputs/에 쓴다. 각 단계 스킬의 Output에 적힌 경로를 따른다.

  | 폴더 | 파일 (단계) |
  |---|---|
  | runs/1_ir/ | static_comp.yaml (02, 03), dynamic_comp.yaml (03), ir_report.yaml (02, 03) |
  | runs/1_ir/check/ | ir_report_check.yaml (04), ir_nl.yaml (05), ir_verdict_a.yaml, ir_verdict_b.yaml, ir_verdict.yaml (06) |
  | runs/2_tc/ | ml_tc.yaml, ml_tc_report.yaml (07) |
  | runs/2_tc/check/ | ml_tc_report_check.yaml (08), ml_tc_nl.yaml (09), ml_tc_verdict_a.yaml, ml_tc_verdict_b.yaml, ml_tc_verdict.yaml (10) |
  | runs/3_maude/ | model.maude와 그것이 불러오는 model/ 폴더 (11), initial_state.maude (12), property.maude (13) |
  | runs/3_maude/check/ | maude_output.txt (14), maude_result.yaml (15) |

- 피드백은 feedback/의 파일에 쌓는다. 이 파일들은 지우거나 비우지 않는다.
- 각 하위 에이전트가 해당 단계의 스킬과 함께 output-format 스킬을 따르게 한다.
- 단계가 끝나기 전에 멈추면(사용 한도, 중단, 오류 등), 같은 단계를 이어서 다시 실행한다. 그 단계가 이미 쓴 결과와 이전 단계의 결과는 지우지 않고, 앞 단계로 돌아가거나 재실행을 시작하지 않는다. 재실행은 아래 판정 결과로만 시작한다.

## 단계
판정 단계(04, 06, 08, 10, 15)는 결과의 pass를 읽어 다음 단계를 정한다. 그 밖의 단계는 끝나면 바로 다음 단계로 넘어간다.

| 단계 | 스킬 | 실행 | 끝난 뒤 |
|---|---|---|---|
| 01 | srs-numbering | GPT | 02 |
| 02 | static-ir | GPT | 03 |
| 03 | dynamic-ir | GPT | 04 |
| 04 | ir-report-check | Claude | runs/1_ir/check/ir_report_check.yaml의 pass가 true일 때만 05, false → 재실행 A |
| 05 | ir-reverse | GPT | 06 |
| 06 | ir-verdict | Claude | runs/1_ir/check/ir_verdict.yaml의 pass가 true일 때만 07, false → 아래 "06 결과 처리" |
| 07 | ml-tc | GPT | 08 |
| 08 | ml-tc-report-check | Claude | runs/2_tc/check/ml_tc_report_check.yaml의 pass가 true일 때만 09, false → 재실행 B |
| 09 | ml-tc-reverse | GPT | 10 |
| 10 | ml-tc-verdict | Claude | runs/2_tc/check/ml_tc_verdict.yaml의 pass가 true일 때만 11, false → 재실행 B |
| 11 | maude-model | GPT | 12 |
| 12 | initial-state | GPT | 13 |
| 13 | maude-property | GPT | 14 |
| 14 | maude-testing | GPT | 15 |
| 15 | maude-verdict | Claude | 아래 "15 결과 처리" |

## 실행 방법
- 각 단계는 이전 단계의 대화를 이어받지 않는 독립된 세션에서 실행한다.
- GPT: 새 subagent를 만들어 .agents/skills/의 해당 스킬을 수행하게 한다. 모델은 GPT-6.2 Astra, reasoning effort high.
- Claude (판정 단계): 실험 폴더에서 다음 명령을 실행한다. 스킬은 .claude/skills/에 있다.

  ~/.local/bin/claude -p --model claude-opus-5-5 --effort high --permission-mode acceptEdits "Use the <스킬 이름> skill. Also follow the output-format skill."

## 06 결과 처리
runs/1_ir/check/ir_verdict.yaml의 pass가 false이면, 위에서부터 차례로 확인해 처음 해당하는 경우를 따른다.

| 경우 | 처리 |
|---|---|
| source: ir인 finding이 있음 | 재실행 A (02부터) |
| findings가 모두 source: ir_nl이고, history/의 가장 최근 두 버전이 모두 feedback/ir_nl.yaml에 rerun: D로 기록되어 있지는 않음 | 재실행 D (05부터) |
| 그 밖의 경우 (D를 두 번 연속 하고도 다시 모두 source: ir_nl) | 재실행 A (02부터) |

## 15 결과 처리
runs/3_maude/check/maude_result.yaml을 읽고, 위에서부터 차례로 확인해 처음 해당하는 경우를 따른다.

| 경우 | 처리 |
|---|---|
| pass가 true (모든 테스트 통과) | 종료 |
| source: ir인 실패가 있음 | 재실행 A (02부터) |
| source: model.maude인 실패가 있음 | 재실행 C (11부터) |
| source: initial_state.maude인 실패가 있음 | 재실행 C (12부터) |
| source: property.maude인 실패가 있음 | 재실행 C (13부터) |
| failures가 모두 kind: inconclusive (반례는 없지만, 탐색이 끝나지 않아 판단할 수 없는 테스트가 있음) | 다시 실행하지 않고 종료 |

## 재실행
재실행은 네 가지다: A(02부터), B(07부터), C(11·12·13 중 해당 단계부터), D(05부터). 각각의 조건과 처리는 아래 표와 같다.
모든 재실행은 먼저 runs/의 파일을 하위 폴더 구조 그대로 전부 history/vN/으로 복사한다. N은 기존 vN 중 최댓값+1이다.
그다음, 파일을 삭제하기 전에 실패한 검사 결과를 피드백 파일 끝에 이어 쓴다. 이어 쓸 때는 "---" 줄, "version: vN" 줄(방금 복사한 버전), "failed_step: <fail이 난 단계>" 줄, "rerun: <A | B | C11 | C12 | C13 | D>" 줄(이번에 하는 재실행)을 쓰고, 실패한 검사 결과 파일의 내용을 그대로 붙인다.
- 04, 08, 10의 결과는 아래 표의 피드백 파일에 쓴다.
- 06과 15의 결과는 어느 재실행을 하든, findings 또는 failures를 source별로 나누어 각 source의 피드백 파일에 쓴다. 파일마다 pass와 그 source인 항목만 붙인다. 그 source인 항목이 없는 파일에는 쓰지 않는다. 재실행은 가장 앞 단계 하나에서만 시작하지만, 이후 단계들도 모두 수정 모드로 다시 실행되므로 각자의 문제를 그때 고칠 수 있게 하기 위해서이다.

| source | 피드백 파일 |
|---|---|
| ir (06, 15) | feedback/ir.yaml |
| ir_nl (06) | feedback/ir_nl.yaml (기록용이며 어느 단계의 입력도 아니다) |
| model.maude (15) | feedback/maude_model.yaml |
| initial_state.maude (15) | feedback/initial_state.yaml |
| property.maude (15) | feedback/property.yaml |

15의 kind: inconclusive인 항목은 source가 없으므로 어느 파일에도 쓰지 않는다.
파일을 삭제한 뒤에는 runs/의 파일 목록을 하위 폴더까지 확인해, 삭제할 파일이 하나도 남지 않았는지 확인한다.

| | A | B | C | D |
|---|---|---|---|---|
| 언제 | 04 fail, 06 fail, 15에서 source: ir인 실패 | 08 fail, 10 fail | 15에서 source가 model.maude, initial_state.maude, property.maude인 실패 (source: ir인 실패가 없을 때) | 06 fail이고 findings가 모두 source: ir_nl (위 "06 결과 처리") |
| 다시 시작하는 단계 | 02 | 07 | 11, 12, 13 중 해당 단계 | 05 |
| 피드백을 이어 쓰는 파일 | 04: feedback/ir.yaml (runs/1_ir/check/ir_report_check.yaml)<br>06, 15: 위 source별 표 | feedback/ml_tc.yaml (08: runs/2_tc/check/ml_tc_report_check.yaml, 10: runs/2_tc/check/ml_tc_verdict.yaml의 내용) | 15: 위 source별 표 | 06: 위 source별 표 (모두 ir_nl이므로 feedback/ir_nl.yaml). 05는 SRS를 보지 않아야 하므로 SRS를 근거로 한 판정을 05에 주지 않는다 |
| 삭제하는 파일 | runs/ 안의 파일과 하위 폴더 전부 | runs/2_tc/ 폴더 전체. runs/1_ir/은 그대로 둔다 | 11부터: runs/3_maude/ 폴더 전체<br>12부터: runs/3_maude/initial_state.maude, runs/3_maude/property.maude, runs/3_maude/check/maude_output.txt, runs/3_maude/check/maude_result.yaml<br>13부터: runs/3_maude/property.maude, runs/3_maude/check/maude_output.txt, runs/3_maude/check/maude_result.yaml<br>나머지 파일은 그대로 둔다 | runs/1_ir/check/ir_nl.yaml, runs/1_ir/check/ir_verdict_a.yaml, runs/1_ir/check/ir_verdict_b.yaml, runs/1_ir/check/ir_verdict.yaml. 나머지 파일은 그대로 둔다 |

## 종료할 때
runs/의 파일을 하위 폴더 구조 그대로 전부 history/final/로 옮기고, runs/는 빈 폴더로 둔다. 모든 테스트를 통과해 끝났는지, 판단할 수 없는 테스트만 남아 끝났는지는 history/final/3_maude/check/maude_result.yaml에 적혀 있다.
