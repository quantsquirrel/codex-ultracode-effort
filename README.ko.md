# codex-ultracode-effort

한국어판 README입니다. 영문 README는 [README.md](README.md)를 참고하세요.

공개 저장소: https://github.com/quantsquirrel/codex-ultracode-effort

`codex-ultracode-effort`는 Codex에서 "ultracode처럼" 일하는 운영 방식을 플러그인과 로컬 런타임 스크립트로 근사한 실험적 구현입니다.

이 저장소는 Claude Code 내부 `ultracode` 런타임을 복제한다고 주장하지 않습니다. 대신 관찰 가능한 운영 패턴을 Codex에서 표현합니다.

- 작업을 안전한 병렬 lane으로 나눕니다.
- 구현 전에 outcome, context, acceptance criteria를 먼저 고정합니다.
- 같은 wave에서 여러 worker가 같은 파일을 동시에 수정하지 않게 합니다.
- 공식 문서나 외부 의존성이 중요한 경우 researcher/evidence lane을 둡니다.
- 구현 lane과 별도로 adversarial verification lane을 둡니다.
- 마지막에 changed files, command evidence, unresolved risks, merge order, done/not-done verdict를 요구합니다.

짧게 말해, 이 플러그인은 "에이전트를 많이 띄우는 모드"가 아니라 **안전한 병렬 작업 구조를 만드는 모드**입니다.

## 왜 필요한가

여러 에이전트를 무작정 많이 띄우면 보통 세 가지 문제가 생깁니다.

1. 서로 같은 파일을 동시에 고칩니다.
2. 각 worker가 자신의 결과를 과신합니다.
3. 최종 통합자가 어떤 결과를 믿어야 하는지 판단하기 어렵습니다.

`codex-ultracode-effort`는 이 문제를 프롬프트와 실행 규약으로 줄입니다. 핵심은 agent 개수가 아니라 다음 순서입니다.

```text
outcome 재진술
-> context snapshot
-> acceptance criteria
-> lane ownership
-> dependency waves
-> implementation/research/review lanes
-> evidence-backed synthesis
-> done/not-done verdict
```

## 제공하는 것

이 저장소는 Codex marketplace와 호환되는 플러그인 구조로 구성되어 있습니다.

```text
.
├── .agents/plugins/marketplace.json
└── plugins/codex-ultracode-effort/
    ├── .codex-plugin/plugin.json
    ├── skills/ultracode/SKILL.md
    └── scripts/
        ├── ultracode-run
        └── ultracode-doctor
```

구성 요소는 두 가지입니다.

1. **Codex skill: `$ultracode`**
   - Codex 안에서 ultracode식 워크플로를 선택하고 실행하는 절차를 안내합니다.
   - 작은 작업은 직접 처리하고, 넓은 작업은 native subagent lane으로 나누며, durable worker가 필요하면 OMX team으로 승격하는 기준을 제공합니다.

2. **로컬 런타임 스크립트**
   - `ultracode-run`: `plan`, `execute`, `omx`, `review`, `native` 모드의 프롬프트 또는 `omx team` 명령을 생성합니다.
   - `ultracode-doctor`: 플러그인 파일과 로컬 `codex`, `omx`, `tmux`, `git` 상태를 확인합니다.

## 설치

Codex CLI가 Git marketplace source를 지원해야 합니다.

```bash
codex plugin marketplace add quantsquirrel/codex-ultracode-effort --ref main
codex plugin add codex-ultracode-effort@codex-ultracode-effort
```

설치 상태는 다음 명령으로 확인할 수 있습니다.

```bash
codex plugin list | rg 'codex-ultracode-effort'
```

새 스레드에서는 다음처럼 사용할 수 있습니다.

```text
$ultracode 이 작업을 safe parallel lanes로 계획해줘.
```

자연어로도 트리거할 수 있습니다.

```text
ultracode mode로 이 리팩터링을 병렬 lane으로 나눠서 실행해줘.
```

## 로컬에서 바로 사용하기

클론한 저장소에서는 다음 명령을 실행할 수 있습니다.

```bash
plugins/codex-ultracode-effort/scripts/ultracode-doctor
plugins/codex-ultracode-effort/scripts/ultracode-run --mode plan --task "Refactor auth module"
plugins/codex-ultracode-effort/scripts/ultracode-run --mode execute --task "Refactor auth module"
plugins/codex-ultracode-effort/scripts/ultracode-run --mode review --task "Review reports/ultracode-reproduction/REPORT.md"
```

`--mode native`는 `omx team` 명령을 만들지 않고, Codex native subagents를 쓰는 운영 프롬프트만 출력합니다.

```bash
plugins/codex-ultracode-effort/scripts/ultracode-run --mode native --task "Plan a repo-wide migration"
```

## 실행 모드

### Direct mode

작업이 작거나 순차적으로 처리하는 편이 나은 경우입니다. 이때는 많은 agent를 띄우지 않습니다.

예:

- 한 파일의 작은 버그 수정
- 명확한 CLI 옵션 하나 추가
- 단일 문서 정리

### Native ultracode mode

Codex 세션 안에서 subagent를 병렬로 쓰는 방식입니다.

권장 lane 구성:

- planner lane: outcome, constraints, acceptance criteria, lane plan 작성
- researcher/evidence lane: 공식 문서나 외부 의존성 확인
- worker lanes: 충돌 없는 파일/모듈 단위 작업
- adversarial verifier lane: worker 주장 검증, 누락 테스트 확인, 충돌 확인

이 모드는 빠르고 가볍지만, 장기 실행 상태나 tmux/worktree 수명 주기 관리는 제한적입니다.

### OMX team mode

실제 durable worker, tmux pane, worktree, mailbox, status/shutdown 수명 주기가 필요할 때 사용합니다.

`ultracode-run --mode execute`의 기본 출력은 `omx team` 명령입니다.

```bash
plugins/codex-ultracode-effort/scripts/ultracode-run --mode execute --task "Migrate API client"
```

출력 예:

```bash
omx team '5:executor' 'ULTRACODE-style Codex/OMX workflow...'
```

기본 동작은 **실행하지 않고 명령만 출력**하는 것입니다. 여러 worker를 실제로 띄우려면 명시적으로 `--run`을 붙여야 합니다.

```bash
plugins/codex-ultracode-effort/scripts/ultracode-run --mode execute --run --task "Migrate API client"
```

## 핵심 프롬프트 원리

이 플러그인의 executor 프롬프트는 다음 규칙을 강제합니다.

### 1. Maximize safe parallelism

목표는 "agent 개수 최대화"가 아닙니다. 병렬로 진행해도 안전한 일만 병렬화합니다.

안전한 병렬 작업의 조건:

- 파일/모듈 소유권이 분리되어 있음
- worker 간 결과가 서로를 덮어쓰지 않음
- 공유 파일은 이후 wave로 직렬화 가능
- 각 lane이 자기 검증 명령을 제시할 수 있음

### 2. Intake gate before editing

수정 전에 다음을 먼저 고정합니다.

- task outcome
- constraints
- unknowns
- likely touchpoints
- external docs/dependencies
- acceptance criteria
- done/fail conditions

이 과정을 생략하면 worker들이 서로 다른 목표를 향해 달릴 가능성이 커집니다.

### 3. File/module ownership

각 lane은 시작 전에 자신의 경계를 명시해야 합니다.

좋은 예:

```text
Lane A: scripts/ultracode-run option parsing and output generation only
Lane B: skills/ultracode/SKILL.md documentation only
Lane C: validation and security review only
```

나쁜 예:

```text
Worker 1: fix stuff
Worker 2: improve everything
Worker 3: review and edit whatever is needed
```

### 4. Dependency waves

같은 파일을 여러 worker가 건드려야 한다면 같은 wave에서 병렬로 처리하지 않습니다.

```text
Wave 1: independent module edits
Wave 2: shared config update
Wave 3: integration verification
```

### 5. Evidence lanes

프레임워크 버전, 공식 문서, 외부 API 동작이 정확성에 영향을 주면 researcher/evidence lane을 둡니다.

이 lane은 구현하지 않고 근거를 제공합니다.

### 6. Adversarial verification

각 worker의 자체 보고만 믿지 않습니다.

verification lane은 다음을 확인합니다.

- 변경 파일이 lane boundary 안에 있는가
- tests/diagnostics가 실제 요구사항을 증명하는가
- 근거 없는 주장이 있는가
- 같은 wave에서 공유 파일 충돌이 있었는가
- 최종 결과가 done인지 not-done인지

## 안전 참고 사항

`ultracode-run`은 기본적으로 명령을 실행하지 않고 출력만 합니다.

```bash
plugins/codex-ultracode-effort/scripts/ultracode-run --mode execute --task "..."
```

실제 실행은 `--run`을 붙였을 때만 일어납니다.

```bash
plugins/codex-ultracode-effort/scripts/ultracode-run --mode execute --run --task "..."
```

보안상 다음 방어를 넣었습니다.

- `--agents`는 1에서 20 사이 숫자로 제한합니다.
- `--role`은 영문자, 숫자, 밑줄, 점, 하이픈만 허용합니다.
- 출력되는 `omx team` 명령은 대상과 프롬프트를 모두 안전하게 셸 인용합니다.
- `--run`은 셸 `eval`이 아니라 argv로 `omx team "$TARGET" "$PROMPT"`를 실행합니다.

## 검증

로컬에서 다음을 실행할 수 있습니다.

```bash
python3 /path/to/plugin-creator/scripts/validate_plugin.py plugins/codex-ultracode-effort
python3 /path/to/skill-creator/scripts/quick_validate.py plugins/codex-ultracode-effort/skills/ultracode
sh -n plugins/codex-ultracode-effort/scripts/ultracode-run
sh -n plugins/codex-ultracode-effort/scripts/ultracode-doctor
plugins/codex-ultracode-effort/scripts/ultracode-doctor
```

간단한 injection regression:

```bash
plugins/codex-ultracode-effort/scripts/ultracode-run --agents '5; printf PWNED' --task smoke
plugins/codex-ultracode-effort/scripts/ultracode-run --role 'executor; printf PWNED' --task smoke
```

둘 다 exit 2로 실패해야 합니다.

## 범위 밖

이 저장소는 아직 다음을 구현하지 않습니다.

- Claude Code 내부 ultracode runtime 복제
- 실제 worker 결과를 자동 merge하는 full orchestrator
- `.omx/state/team` artifacts를 수집하는 benchmark harness
- mixed Codex/Claude team map 자동화

이 기능들은 후속 버전에서 `ultracode-run` 하위 명령으로 확장할 수 있습니다.

## License

MIT
