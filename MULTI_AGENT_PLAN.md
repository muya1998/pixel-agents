# Multi-Agent Orchestration 구현 계획

> **v3 — 2차 검토 반영 최종본**

---

## 한 줄 결론

Claude Code가 Bash 툴로 Gemini/Codex를 1회성 서브에이전트로 호출하는 구조는
**충분히 실용적이며 Phase 0~3은 즉시 구현 가능**하다.
핵심은 raw CLI 직접 호출이 아닌 **wrapper script 기반 구조**다.

---

## 아키텍처

```
[사용자]
   ↓
[Claude Code - 오케스트레이터]
   ├─ Bash: agent-delegate gemini "서브태스크"
   ├─ Bash: agent-delegate gemini --stdin <<'EOF' ...긴 프롬프트... EOF
   ├─ Bash: agent-batch '[ {"provider":"gemini","task":"..."}, ... ]'
   └─ JSON 결과 수신 → 취합 → 최종 답변
          ↓
   [agent-delegate wrapper script]
      ├─ --stdin 모드 (긴 프롬프트 지원)
      ├─ timeout / macOS fallback 처리
      ├─ 실제 CLI 호출 (버전 차 흡수)
      ├─ run별 로그 파일 기록 (/tmp/pixel-agents/<run_id>.jsonl)
      └─ 결과를 통일된 JSON으로 정규화 (final_text 포함)

[Pixel Agents 확장]
   ├─ Claude 캐릭터 (오케스트레이터)
   ├─ Gemini 캐릭터 (agent-delegate gemini 감지 시 생성)
   └─ Codex 캐릭터  (agent-delegate codex 감지 시 생성)
```

---

## 현재 상태 분석

### 설치된 CLI
| CLI | 상태 | 비대화형 모드 |
|-----|------|--------------|
| Claude Code | ✅ 설치됨 | `claude -p "..."` |
| Gemini CLI | ✅ 설치됨 | `gemini -p "..." --output-format json` |
| Codex CLI | ❌ 미설치 | 설치 후 `codex --help`로 정확한 문법 확인 필요 |

### 중요 제약사항
| 항목 | 내용 |
|------|------|
| 세션 연속성 | ❌ 각 호출은 새 프로세스. 이전 대화 상태 이어지지 않음 |
| 병렬 실행 | ⚠️ Claude에게 기대하지 말 것. `agent-batch`로 처리 |
| 실시간 스트리밍 | ⚠️ tool_result 파싱만으로 한계. 별도 로그 파일 방식 필요 |
| Codex 문법 | ⚠️ 버전별 차이. wrapper 내부에서만 처리 |
| CLAUDE.md 지시 | ⚠️ 강제가 아닌 유도. 항상 보장되지 않음 |

### 안정적인 메모리 구조
```
Claude = 상위 메모리 / 상태 관리자
Gemini/Codex = stateless one-shot worker
이전 결과는 Claude가 다음 프롬프트에 직접 포함시켜서 넘겨줌
```

---

## 구현 우선순위

| 순위 | 작업 | 이유 |
|------|------|------|
| **0** | wrapper script 작성 | 이게 없으면 이후 모든 단계가 흔들림 |
| **1** | CLAUDE.md — wrapper 사용 강제 | Claude가 raw CLI 대신 wrapper 쓰게 유도 |
| **2** | externalAgentStart/Done 감지 | 핵심 시각화 |
| **3** | 색상/상태/실패 UI | 실전 디버깅에 필수 |
| **4** | 실시간 스트리밍 (로그 파일) | 별도 설계, 마지막에 |
| **5** | 설정 UI | 편의성, 가장 나중에 |

---

## Phase 0: wrapper script (최우선)

### 파일: `scripts/agent-delegate.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

provider="${1:?provider required (gemini|codex)}"
shift

# --stdin 모드: 긴 프롬프트 / 따옴표 포함 / 코드 블록 등 fragile 케이스 대응
if [[ "${1:-}" == "--stdin" ]]; then
  prompt="$(cat)"
else
  prompt="${1:?prompt required}"
fi

tmp_out="$(mktemp)"
tmp_err="$(mktemp)"
trap 'rm -f "$tmp_out" "$tmp_err"' EXIT

# run별 고유 로그 파일 (병렬 실행 시 로그 섞임 방지)
run_id="$(python3 -c 'import uuid; print(str(uuid.uuid4()))')"
log_dir="/tmp/pixel-agents"
mkdir -p "$log_dir"
log_file="$log_dir/$run_id.jsonl"
echo "{\"event\":\"start\",\"provider\":\"$provider\",\"run_id\":\"$run_id\"}" >> "$log_file"

start_ms=$(python3 -c 'import time; print(int(time.time()*1000))')

# timeout: macOS는 gtimeout(coreutils), Linux는 timeout
run_with_timeout() {
  local secs="$1"
  shift
  if command -v timeout >/dev/null 2>&1; then
    timeout "$secs" "$@"
  elif command -v gtimeout >/dev/null 2>&1; then
    gtimeout "$secs" "$@"
  else
    "$@"  # fallback: timeout 없이 실행
  fi
}

run_agent() {
  case "$provider" in
    gemini)
      # -y 제거: 기본은 보수적으로. 필요 시 --yolo 플래그를 별도로 받을 것
      run_with_timeout 300 gemini -p "$prompt" --output-format json \
        >"$tmp_out" 2>"$tmp_err"
      ;;
    codex)
      # codex 설치 후 이 부분만 수정. 외부에서는 항상 동일한 인터페이스
      run_with_timeout 300 codex exec "$prompt" \
        >"$tmp_out" 2>"$tmp_err"
      ;;
    *)
      echo "unknown provider: $provider" >&2
      return 2
      ;;
  esac
}

if run_agent; then
  exit_code=0
else
  exit_code=$?
fi

end_ms=$(python3 -c 'import time; print(int(time.time()*1000))')
elapsed_ms=$((end_ms - start_ms))

# Python으로 JSON 정규화 (exit_code를 인자로 전달해 ok 계산 — 쉘 bool 버그 방지)
python3 - "$provider" "$exit_code" "$tmp_out" "$tmp_err" "$elapsed_ms" "$run_id" "$log_file" <<'PY'
import json, pathlib, sys

provider   = sys.argv[1]
exit_code  = int(sys.argv[2])
tmp_out    = sys.argv[3]
tmp_err    = sys.argv[4]
elapsed_ms = int(sys.argv[5])
run_id     = sys.argv[6]
log_file   = sys.argv[7]

raw_stdout = pathlib.Path(tmp_out).read_text(errors="replace")
raw_stderr = pathlib.Path(tmp_err).read_text(errors="replace")

# exit_code 124 = GNU timeout 기준 timeout
if exit_code == 124:
    status = "timeout"
elif exit_code != 0:
    status = "failed"
else:
    status = "success"

# final_text 정규화: Gemini JSON 출력이면 unwrap, 아니면 raw_stdout
final_text = raw_stdout
try:
    parsed = json.loads(raw_stdout)
    if isinstance(parsed, dict) and "response" in parsed:
        final_text = parsed["response"]
    elif isinstance(parsed, list):
        # stream-json 형태
        texts = [b.get("text","") for b in parsed if isinstance(b,dict) and b.get("type")=="content"]
        if texts:
            final_text = "\n".join(texts)
except Exception:
    pass  # JSON이 아니면 raw_stdout 그대로

result = {
    "provider":   provider,
    "ok":         exit_code == 0,
    "status":     status,
    "exit_code":  exit_code,
    "final_text": final_text,
    "raw_stdout": raw_stdout,
    "raw_stderr": raw_stderr,
    "elapsed_ms": elapsed_ms,
    "run_id":     run_id,
}

# 로그 파일에 완료 이벤트 기록 (Phase 4 실시간 모니터링용)
with open(log_file, "a") as f:
    f.write(json.dumps({"event": "done", **result}, ensure_ascii=False) + "\n")

print(json.dumps(result, ensure_ascii=False))
PY
```

### 정규화된 출력 JSON
```json
{
  "provider":   "gemini",
  "ok":         true,
  "status":     "success",
  "exit_code":  0,
  "final_text": "...Claude/UI가 바로 쓰는 정규화된 응답...",
  "raw_stdout": "...원본 출력...",
  "raw_stderr": "",
  "elapsed_ms": 12840,
  "run_id":     "a1b2c3..."
}
```

### status 값 정의
| status | 조건 |
|--------|------|
| `success` | exit_code == 0 |
| `failed` | exit_code != 0, != 124 |
| `timeout` | exit_code == 124 (GNU timeout 기준) |

> **주의:** `ok="true"` 같은 쉘 변수를 Python 코드에 직접 삽입하면 Python에서 `true`는 문법 오류.
> 반드시 `exit_code`를 인자로 넘겨 Python 내부에서 `exit_code == 0`으로 계산할 것.

### 사용 예시
```bash
# 짧은 프롬프트
agent-delegate gemini "GPT-4o와 Gemini 1.5 Pro의 차이점을 요약해줘"

# 긴 프롬프트 / 코드 포함 / 따옴표 있는 경우 → --stdin 사용
agent-delegate gemini --stdin <<'EOF'
다음 코드를 리뷰하고 개선점을 알려줘:

def foo(x):
    return x * 2
EOF
```

---

## Phase 1: CLAUDE.md 프롬프트

### 파일: `CLAUDE.md` (프로젝트 루트)

```markdown
## External Agent Delegation

You are the orchestrator. For subtasks, delegate to external agents via wrapper only.

### Usage
```bash
# 짧은 작업
agent-delegate gemini "task description"
agent-delegate codex "task description"

# 긴 작업 / 따옴표 포함 / 코드 블록 → 반드시 --stdin 사용
agent-delegate gemini --stdin <<'EOF'
...long prompt...
EOF

# 독립적인 작업 여러 개를 동시에 처리할 때
agent-batch '[{"provider":"gemini","task":"..."},{"provider":"codex","task":"..."}]'
```

### When to delegate
- **Gemini**: research, summarization, creative ideation, broad knowledge
- **Codex**: code-focused generation, refactoring (when installed)

### Rules
- Use `agent-delegate` or `agent-batch` ONLY — do NOT call gemini/codex directly
- One-shot calls only: no session continuity between calls
- Prefer delegating clearly separable subtasks
- Read JSON result: `ok`, `final_text`, `status`, `exit_code`
- If `ok` is false: handle gracefully, log the error, continue safely
- For independent tasks where latency matters: prefer `agent-batch`
- Otherwise: call `agent-delegate` sequentially and synthesize results
```

---

## Phase 2: Bash 명령어에서 외부 CLI 감지

### 수정 파일: `src/transcriptParser.ts`

#### 감지 regex (개선됨)

```typescript
// 초안 (❌ 너무 엄격 — cd && agent-delegate ... 못 잡음)
cmd.match(/^agent-delegate\s+(gemini|codex)\s+/)

// 수정 (✅ cd &&, ./ 경로, .sh 확장자 포함 대응)
const delegateMatch = cmd.match(
  /(?:^|&&|\|\||;)\s*(?:\S+\/)?agent-delegate(?:\.sh)?\s+(gemini|codex)\b/
);
```

> **CLAUDE.md에서 추가 유도**: `"항상 agent-delegate를 단독 명령으로만 실행"` 명시
> → regex 오탐 가능성을 줄이는 양방향 접근

#### 시작 이벤트 발송
```typescript
case 'Bash': {
  const cmd = (input.command as string) || '';
  const delegateMatch = cmd.match(
    /(?:^|&&|\|\||;)\s*(?:\S+\/)?agent-delegate(?:\.sh)?\s+(gemini|codex)\b/
  );
  if (delegateMatch && block.id) {
    const provider = delegateMatch[1] as 'gemini' | 'codex';
    webview?.postMessage({
      type: 'externalAgentStart',
      parentAgentId: agentId,
      toolId: block.id,
      provider,
      status: `${provider === 'gemini' ? 'Gemini' : 'Codex'}: 처리 중...`,
    });
    return `${provider === 'gemini' ? 'Gemini' : 'Codex'}: 처리 중...`;
  }
  return `Running: ${cmd.slice(0, 30)}...`;
}
```

#### 완료 이벤트 발송 — 위치 및 로직 명시

`tool_result` 파싱 시 (`record.type === 'user'`, `block.type === 'tool_result'`):

```typescript
// 해당 toolId가 externalAgent였는지 확인
const toolName = agent.activeToolNames.get(completedToolId);
if (toolName === 'Bash') {
  // stdout을 wrapper JSON으로 파싱 시도
  const rawOutput = block.content?.[0]?.text ?? '';
  try {
    const parsed = JSON.parse(rawOutput);
    if (parsed.provider && parsed.status) {
      webview?.postMessage({
        type: 'externalAgentDone',
        toolId: completedToolId,
        provider: parsed.provider,
        ok: parsed.ok,
        status: parsed.status === 'timeout' ? 'timeout'
              : parsed.ok ? 'success' : 'failed',
        exitCode: parsed.exit_code,
        elapsedMs: parsed.elapsed_ms,
        runId: parsed.run_id,
      });
    }
  } catch {
    // wrapper JSON이 아닌 일반 Bash 결과 — 무시
  }
}
```

### 새로운 타입: `src/types.ts`

```typescript
export interface ExternalAgentCharacter {
  id: number;
  parentAgentId: number;
  parentToolId: string;
  provider: 'gemini' | 'codex';
  label: string;
  status: 'running' | 'success' | 'failed' | 'timeout' | 'parse_error';
  elapsedMs?: number;
  exitCode?: number;
  runId?: string;        // Phase 4 로그 파일 watch용
}
```

> `parse_error`: wrapper는 성공했으나 JSON 파싱 실패 케이스 (설치 문제, 인증 오류 등 구분용)

### 수정 파일: `webview-ui/src/hooks/useExtensionMessages.ts`

```typescript
} else if (msg.type === 'externalAgentStart') {
  setExternalAgentCharacters((prev) => [...prev, {
    id: nextExternalId++,
    parentAgentId: msg.parentAgentId as number,
    parentToolId: msg.toolId as string,
    provider: msg.provider as 'gemini' | 'codex',
    label: msg.status as string,
    status: 'running',
  }]);
} else if (msg.type === 'externalAgentDone') {
  setExternalAgentCharacters((prev) =>
    prev.map((c) =>
      c.parentToolId === (msg.toolId as string)
        ? {
            ...c,
            status: msg.status as ExternalAgentCharacter['status'],
            elapsedMs: msg.elapsedMs as number,
            exitCode: msg.exitCode as number,
            runId: msg.runId as string | undefined,
          }
        : c
    )
  );
}
```

---

## Phase 3: 시각적 차별화

### 캐릭터 색상
| Provider | 색상 |
|----------|------|
| Claude (오케스트레이터) | 기본 팔레트 |
| Gemini | 파란색 계열 |
| Codex | 초록색 계열 |

### 라벨 표시 (status + elapsed + exitCode 포함)

```
[G] Gemini · 12.4s          ← success
[G] Gemini · failed (1)     ← failed (exit code)
[G] Gemini · timeout        ← timeout (exit 124)
[G] Gemini · parse_error    ← wrapper JSON 파싱 실패
[C] Codex · 8.1s            ← success
Agent #0                    ← Claude 오케스트레이터 (더블클릭으로 이름 변경 가능)
```

### 수정 파일: `webview-ui/src/components/AgentLabels.tsx`

```typescript
const getExternalLabel = (char: ExternalAgentCharacter): string => {
  const badge = char.provider === 'gemini' ? '[G]' : '[C]';
  const name  = char.provider === 'gemini' ? 'Gemini' : 'Codex';

  switch (char.status) {
    case 'running':     return `${badge} ${name}`;
    case 'timeout':     return `${badge} ${name} · timeout`;
    case 'parse_error': return `${badge} ${name} · parse_error`;
    case 'failed':      return `${badge} ${name} · failed (${char.exitCode ?? '?'})`;
    case 'success': {
      const sec = ((char.elapsedMs ?? 0) / 1000).toFixed(1);
      return `${badge} ${name} · ${sec}s`;
    }
  }
};
```

---

## Phase 4: 실시간 스트리밍 (로그 파일 방식)

### 초안의 한계
`tool_result` 파싱만으로는 실시간 불가 — Claude Code가 Bash 완료 후 stdout을 한 번에 넘김.

### 구현 방식: run별 로그 파일 watch

wrapper가 `/tmp/pixel-agents/<run_id>.jsonl`에 상태 이벤트 기록:
```jsonl
{"event":"start","provider":"gemini","run_id":"abc123"}
{"event":"done","provider":"gemini","ok":true,"status":"success","elapsed_ms":12840}
```

Pixel Agents 확장이 `externalAgentStart` 수신 시 `runId` + `logPath`를 받아 파일 watch:
```typescript
// logPath = `/tmp/pixel-agents/${runId}.jsonl`
fs.watch(logPath, () => { /* 상태 업데이트 */ });
```

> **주의:** `fs.watch`는 플랫폼별 신뢰성 차이 있음.
> 기존 `fileWatcher.ts` 패턴 (fs.watch + fs.watchFile + polling) 그대로 재사용 권장.

> **run별 파일 분리 필수:** 공유 파일 1개에 쓰면 병렬 실행 시 로그 섞임.

---

## Phase 5: 병렬 실행 (agent-batch)

### 파일: `scripts/agent-batch.sh`

```bash
#!/usr/bin/env bash
# 입력: JSON array '[{"provider":"gemini","task":"..."},...]'
# 출력: JSON array of results

tasks_json="${1:?tasks JSON array required}"

# background job으로 병렬 실행
tmp_dir="$(mktemp -d)"
trap 'rm -rf "$tmp_dir"' EXIT

count=$(python3 -c "import json,sys; print(len(json.loads(sys.argv[1])))" "$tasks_json")

for i in $(seq 0 $((count-1))); do
  provider=$(python3 -c "import json,sys; t=json.loads(sys.argv[1]); print(t[$i]['provider'])" "$tasks_json")
  task=$(python3 -c "import json,sys; t=json.loads(sys.argv[1]); print(t[$i]['task'])" "$tasks_json")
  agent-delegate "$provider" "$task" > "$tmp_dir/result_$i.json" 2>&1 &
done

wait  # 모든 job 완료 대기

python3 - "$tmp_dir" "$count" <<'PY'
import json, pathlib, sys
tmp_dir = sys.argv[1]
count   = int(sys.argv[2])
results = []
for i in range(count):
    try:
        results.append(json.loads(pathlib.Path(f"{tmp_dir}/result_{i}.json").read_text()))
    except Exception as e:
        results.append({"ok": False, "status": "parse_error", "error": str(e)})
print(json.dumps(results, ensure_ascii=False))
PY
```

---

## Phase 6: 설정 UI

```
[ ] Gemini CLI 활성화   실행파일: [gemini  ]
[ ] Codex CLI 활성화    실행파일: [codex   ]

위임 규칙:
  리서치/요약    → [Gemini  ▼]
  코드 작업      → [Codex   ▼]
  창작           → [Gemini  ▼]
```

설정 저장 시 `CLAUDE.md` 자동 생성/갱신.

---

## 파일 수정 요약 (최종)

| 파일 | Phase | 변경 내용 |
|------|-------|-----------|
| `scripts/agent-delegate.sh` (신규) | 0 | wrapper — stdin 모드, timeout fallback, run별 로그, JSON 정규화 |
| `scripts/agent-batch.sh` (신규) | 5 | 병렬 실행 wrapper |
| `CLAUDE.md` (신규) | 1 | 오케스트레이터 지시 (wrapper 강제, agent-batch 명시) |
| `src/transcriptParser.ts` | 2 | `agent-delegate` 감지 regex, externalAgentStart/Done 발송 |
| `src/types.ts` | 2 | `ExternalAgentCharacter` 타입 (parse_error 포함) |
| `webview-ui/src/hooks/useExtensionMessages.ts` | 2 | externalAgent 메시지 처리 |
| `webview-ui/src/office/engine/officeState.ts` | 3 | `addExternalAgent()` 추가 |
| `webview-ui/src/components/AgentLabels.tsx` | 3 | provider 배지 + status/elapsed/exitCode 표시 |
| `webview-ui/src/components/SettingsModal.tsx` | 6 | CLI 설정 UI |

---

## 구현 전 체크리스트

- [ ] Claude Code에서 Bash 툴 사용 가능 확인
- [ ] Gemini CLI 설치 + 인증 완료
- [ ] `gemini -p "test" --output-format json` 동작 확인
- [ ] Codex CLI 설치 후 `codex --help`로 non-interactive 정확한 문법 확인
- [ ] `agent-delegate.sh` PATH 등록 (`chmod +x` + `/usr/local/bin` 또는 프로젝트 내)
- [ ] wrapper 직접 실행해서 JSON 출력 확인
- [ ] `agent-delegate gemini --stdin` 모드 테스트

---

## 주요 버그 / 함정 요약

| 항목 | 문제 | 해결 |
|------|------|------|
| Python bool | `ok="true"` → Python에서 문법 오류 | `exit_code`를 인자로 넘겨 `exit_code == 0`으로 계산 |
| 긴 프롬프트 | shell quoting 깨짐 | `--stdin` 모드 추가 |
| macOS timeout | `timeout` 명령 없음 | `gtimeout` fallback 추가 |
| 공유 로그 파일 | 병렬 실행 시 로그 섞임 | run별 `/tmp/pixel-agents/<run_id>.jsonl` 분리 |
| Gemini -y | 자동 승인으로 도구 사용 위험 | 기본값에서 제거 |
| Codex 문법 | 버전별 차이 | wrapper 내부에서만 처리 |
| externalAgentDone | 파싱 위치 불명확 | `tool_result` 시점에 stdout JSON 파싱 |

---

## 참고

- [Claude Code 공식 문서 — 개요](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Code 공식 문서 — 메모리(CLAUDE.md)](https://docs.anthropic.com/en/docs/claude-code/memory)
- [Gemini CLI GitHub](https://github.com/google-gemini/gemini-cli)
- [Codex CLI GitHub](https://github.com/openai/codex)
