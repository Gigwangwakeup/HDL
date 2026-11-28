# RV32I 멀티사이클 CPU, AI 검증 정리 (공부용)

이 문서는 Claude(AI)가 2026-11-28에 이 폴더의 로그, RTL, 리포트를 다시 읽고 정리한 것입니다.
FIX-1~8 수정과 Verilator 시뮬레이션은 AI가 검증하면서 한 일이고, 팀 최종본(`team_final.srcs/`)은 4인 팀이 만든 코드입니다.
숫자는 모두 아래 "근거 파일"에서 확인한 값입니다. 파일로 확인하지 못한 값은 **미확인**이라고 적었습니다.

## 1. 한눈에 보기

| 항목 | 팀 최종본 | AI 수정본 (FIX-1~8) | 근거 |
|---|---|---|---|
| 100MHz WNS | +0.171ns | +1.676ns | 수정본: `reports/timing_summary.rpt:193`. 팀 최종본: 리포트 파일 없음, 사용자 기억값 (README 고찰의 "slack margin 1.7%"가 0.171/10과 맞음) |
| 엣지 케이스 시스템 시뮬레이션 | 8 PASS, 10 FAIL | 18 PASS, 0 FAIL | `sim_session3_before.log:31`, `sim_session3_after.log:31` |
| 유닛 회귀 (ALU, JALR, APB) | 기록 없음 | 12 PASS, 0 FAIL | `sim_session3_unit_regression.log:16` |
| 느린 슬레이브 (E10) | 3 PASS | 3 PASS | 두 로그 32~36줄 |
| 엣지 케이스 E1~E15 | | 14 / 15 통과 (E4 미검증, 코드상 미구현) | 아래 3절 |
| 평가 에이전트 점수 | 세션 1: 50 | 세션 2: 58, 세션 3: 81 (재실행 76) | 웹 Claude 평가 프로젝트 대화 |
| 명령어별 사이클 | 3 / store 6 / load 7 | 같음 | 두 로그 8~11줄 |

근거 파일 위치: `ai_verified.srcs/reports/`

## 2. 검증을 어떻게 했나

- **평가 에이전트**: RV32I, APB 명세와 설계 문서를 지식으로 넣고, 채점 기준을 고정했습니다.
  - C1 모듈화 20, C2 RV32I 명세 25, C3 FSM과 사이클 20, C4 APB 20, C5 타이밍과 엣지 케이스 15
  - 세션 1은 RTL 구조 리뷰, 세션 2는 엣지 케이스와 시뮬레이션, 세션 3은 수정본과 타이밍 리포트로 재평가했습니다.
- **시뮬레이션**: Verilator 5.020으로 두 가지를 돌렸습니다.
  - `rv32i_top` 전체에 엣지 케이스 프로그램을 올린 시스템 시뮬레이션
  - ALU, datapath의 JALR, APB 요청기만 떼어 낸 유닛 회귀 시험
- **같은 시험을 수정 전후에 모두 돌림**: `before.log`는 팀 최종본, `after.log`는 FIX-1~8 적용본입니다.

## 3. 엣지 케이스 15개 결과

| 번호 | 케이스 | 수정 전 | 수정 후 | 관련 수정 |
|---|---|---|---|---|
| E1 | rd = x0에 쓰기 | PASS | PASS | |
| E2 | LB, LH 음수 부호 확장 | **FAIL** (3줄) | PASS | FIX-6 |
| E3 | LBU, LHU 0 확장 | **FAIL** (3줄) | PASS | FIX-6 |
| E4 | SB, SH로 일부 바이트만 쓰기 | 시험 안 함 | **시험 안 함** | 미해결 (5절) |
| E5 | JALR 목표 주소가 홀수 | 기록 없음 | PASS (유닛) | FIX-2 |
| E6 | 뒤로 가는 분기 | PASS | PASS | |
| E7 | SLT, SLTU 음수 비교 | 기록 없음 | PASS (유닛) | |
| E8 | SRA 음수 시프트 | 기록 없음 | PASS (유닛) | FIX-1 |
| E9 | 시프트 양 32 이상 | 기록 없음 | PASS (유닛) | FIX-1 |
| E10 | ACCESS에서 PREADY=0 유지 | PASS | PASS | FIX-3b |
| E11 | 미할당 주소 접근 | **FAIL** (2줄) | PASS | FIX-4, FIX-8 |
| E12 | 미구현 opcode | PASS | PASS | |
| E13 | 동작 중 리셋 | **FAIL** (재실행 1줄) | PASS | E11 때문에 멈춰서 실패 |
| E14 | ADD 오버플로 | 기록 없음 | PASS (유닛) | |
| E15 | LUI + 음수 ADDI | PASS | PASS | |

수정 전 로그에서 마지막 무한루프 주소가 0x68이 아니라 0x50에서 멈춘 것은, E11의 미할당 주소 접근에서 CPU가 MEMORY 상태를 빠져나오지 못했기 때문입니다. E13 재실행 FAIL도 같은 원인입니다.

## 4. FIX-1~8 (무엇이 틀렸고 어떻게 고쳤나)

경로는 모두 `ai_verified.srcs/sources_1/imports/rv32i_apb/` 아래입니다.

| FIX | 파일:줄 | 증상과 원인 | 수정 | 명세 근거 |
|---|---|---|---|---|
| 1 | `data_path.sv:203-219` | SRAI는 즉치 bit10(instr[30])이 1이라, 즉치 전체를 시프트 양으로 쓰면 1024 이상이 되어 결과가 항상 틀림 | 시프트 양을 `rs2[4:0]`만 쓰도록 `wShamt` 추가 | RV32I: shamt는 하위 5비트 |
| 2 | `data_path.sv:57-59` | JALR 목표 주소의 최하위 비트를 지우지 않음 | `{wPcSum[31:1], 1'b0}` | RV32I: JALR target = (rs1+imm) & ~1 |
| 3a | `apb_requester.sv:258-260` | `apb_mux`의 always_comb에 기본값이 없어 래치가 생길 수 있음 | case 앞에서 `bus_rdata`, `ready` 기본값 대입 | 조합 논리 코딩 규칙 |
| 3b | `apb_requester.sv:69-71` | IDLE, SETUP 단계에서도 슬레이브 PREADY가 CPU로 전달됨 | `ready = PENABLE & wSelReady` | APB: PREADY는 ACCESS(PENABLE=1)에서만 의미 |
| 4 | `apb_requester.sv:175-189, 291-296` | 디코더에 없는 주소면 PREADY를 주는 슬레이브가 없어 CPU가 영원히 대기 | 기본 응답 슬레이브(sel 3'b111): 즉시 ready=1, 읽기 값 0 | E11 "시스템이 멈추지 않음" |
| 5 | `data_path.sv:259-260` | B-type 즉치 부호 확장이 20비트라 합계 33비트, 폭 경고 | 19비트로 고쳐 32비트로 맞춤 | B-type 즉치 형식 |
| 6 | `data_path.sv:137-152, 270-299` | 로드 데이터를 확장 없이 32비트 그대로 씀. LB, LBU 등이 모두 워드 전체를 돌려줌 (before.log 16~21줄) | `load_extend` 모듈 추가: funct3와 주소 하위 2비트로 바이트/하프워드 선택 후 부호 또는 0 확장 | RV32I 로드 명령, 리틀 엔디언 |
| 7 | `data_path.sv:112-123`, `control_unit.sv:99` | EX→MEM 레지스터가 매 클럭 갱신되어 MEMORY 상태에서 주소가 rs1+rs2로 바뀜. APB 요청기가 IDLE에서 먼저 래치해 준 덕에 우연히 동작 | `exmem_en`을 EXECUTE에서만 1로 두어 주소와 쓰기 데이터를 유지 | 멀티사이클 단계 간 값 유지 |
| 8 | `rv32i_cpu.sv:111-119` | PSEL4~6(FND, UART 예약) 슬롯에 슬레이브가 없어 PREADY4~6이 구동되지 않음 → 0x2000_03xx~05xx 접근 시 멈춤 | 빈 슬롯은 `PSEL & PENABLE`로 바로 응답, 읽기 값 0 | E11 "빈 슬롯" |

공부할 때 볼 점:
- FIX-7은 시험이 통과하는데도 틀린 코드였습니다. 다른 모듈이 우연히 가려 주던 버그라, 파형에서 MEMORY 상태의 `bus_addr`를 직접 봐야 보입니다.
- FIX-4와 FIX-8은 같은 문제(응답하는 슬레이브가 없으면 멈춤)를 다른 두 곳에서 막은 것입니다.

## 5. 남은 문제 (미해결)

1. **E4: SB, SH가 메모리에 아무것도 쓰지 않음**
   - `apb_ram.sv:24-27`은 `itype == 3'b010`(SW)일 때만 씁니다. SB(000), SH(001)는 `default`로 빠져 쓰기가 없습니다.
   - 시험을 돌렸다면 FAIL입니다. 그래서 14/15입니다.
   - 고치는 방향: APB의 `PSTRB`(바이트 단위 쓰기 신호)를 CPU에서 만들어 RAM이 해당 바이트만 쓰게 합니다. 평가 에이전트도 "itype을 PSTRB로 교체"를 제안했습니다.
2. **apb_ram 쓰기 조건에 PSEL이 없음**
   - `apb_ram.sv:23`이 `if (PWRITE && PENABLE)`입니다. 다른 슬레이브(GPO, GPIO)에 쓸 때도 RAM에 같이 써질 수 있습니다.
   - 예상: 0x2000_0100에 쓰면 PADDR 상위 4비트가 0으로 잘려 `rDmem[0x40]`도 바뀝니다. **추정, 시험 안 함.**
   - 담당 팀원에게 전달하라는 권고가 있었습니다.
3. **평가 에이전트가 제안한 개선 (구현 안 함)**
   - MEMORY 단계 1클럭 단축 (store 6→5, load 7→6)
   - misaligned 접근과 불법 명령어 처리 방식 명시
   - IR(명령어 레지스터) 추가
4. **타이밍이 +0.171ns에서 +1.676ns로 좋아진 이유: 미확인**
   - 어떤 FIX가 critical path를 바꿨는지 기록이 없습니다. 팀 최종본 타이밍 리포트도 이 폴더에 없습니다.

## 6. 수정본의 critical path (timing_summary.rpt:193-202)

- 출발: `u_datapath/rPc_reg[5]` → 도착: `u_reg_file/rRegisterFile_reg...` (레지스터 파일 쓰기)
- 요구 10.000ns, 데이터 경로 8.022ns (로직 2.264ns, 배선 5.758ns), 로직 10단 (CARRY4 4, LUT3 2, LUT6 4)
- PC → ROM → 디코드 → ALU → 레지스터 파일로 한 클럭에 이어지는 경로입니다. 배선이 72%라 배치 영향이 큽니다.

## 7. 스스로 확인해 볼 질문

1. 팀 최종본 타이밍 리포트를 다시 뽑아 critical path 출발점과 도착점이 수정본과 같은지 비교하기
2. FIX-7 전후로 MEMORY 상태의 `bus_addr` 파형을 직접 보고 "우연히 동작"이 무슨 뜻인지 확인하기
3. E4 시험을 만들어 실제로 FAIL이 나는지 보고, PSTRB로 고친 뒤 PASS 확인하기
4. 5절 2번(PSEL 누락)이 실제로 RAM을 덮어쓰는지 GPO 쓰기 후 `rDmem[0x40]`을 읽어 확인하기
5. MEMORY 단계를 1클럭 줄이면 WNS가 얼마나 남는지 보기
