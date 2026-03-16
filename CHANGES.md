# Pixel Agents 수정 작업 로그

## 작업 일자
2026-03-16

---

## 작업 목표
[pixel-agents](https://github.com/pablodelucca/pixel-agents) VS Code 확장에서
**에이전트 이름을 사용자가 직접 변경할 수 있는 기능** 추가

---

## 작업 방식

### 전체 흐름
1. 레포 클론 후 코드 구조 분석
2. 에이전트 이름이 어디서 렌더링되는지 추적
3. `AgentLabels.tsx` 컴포넌트가 존재하나 실제로 `App.tsx`에 연결되지 않은 것 확인 (dead code)
4. 이름 변경 기능 설계 및 구현
5. 빌드 후 동작 확인

### 설계 결정
- 이름은 **VS Code workspace state**에 영구 저장 (재시작해도 유지)
- 웹뷰 ↔ 익스텐션 간 메시지 통신으로 저장/불러오기
- 더블클릭으로 인라인 편집 → Enter 저장, Esc 취소
- 서브에이전트(subtask)는 이름 변경 불가 (자동 생성 라벨 유지)

---

## 수정된 파일

### 1. `src/constants.ts`
**변경 내용:** 에이전트 이름 저장용 workspace state 키 추가

```typescript
// 추가된 줄
export const WORKSPACE_KEY_AGENT_NAMES = 'pixel-agents.agentNames';
```

---

### 2. `src/PixelAgentsViewProvider.ts`
**변경 내용:** 두 가지 추가

#### (1) import 추가
```typescript
WORKSPACE_KEY_AGENT_NAMES,
```

#### (2) `webviewReady` 핸들러 — 저장된 이름 웹뷰에 전송
```typescript
// Send persisted agent names to webview
const agentNames = this.context.workspaceState.get<Record<number, string>>(WORKSPACE_KEY_AGENT_NAMES, {});
this.webview?.postMessage({ type: 'agentNames', names: agentNames });
```

#### (3) `renameAgent` 메시지 핸들러 추가
```typescript
} else if (message.type === 'renameAgent') {
  const names = this.context.workspaceState.get<Record<number, string>>(WORKSPACE_KEY_AGENT_NAMES, {});
  if (message.name) {
    names[message.id as number] = message.name as string;
  } else {
    delete names[message.id as number];
  }
  this.context.workspaceState.update(WORKSPACE_KEY_AGENT_NAMES, names);
}
```

---

### 3. `webview-ui/src/hooks/useExtensionMessages.ts`
**변경 내용:** `agentNames` 상태와 `renameAgent` 함수 추가

#### import 변경
```typescript
// 변경 전
import { useEffect, useRef, useState } from 'react';
// 변경 후
import { useCallback, useEffect, useRef, useState } from 'react';
```

#### `ExtensionMessageState` 인터페이스에 필드 추가
```typescript
agentNames: Record<number, string>;
renameAgent: (id: number, name: string) => void;
```

#### 상태 추가
```typescript
const [agentNames, setAgentNames] = useState<Record<number, string>>({});
```

#### `agentNames` 메시지 핸들러 추가
```typescript
} else if (msg.type === 'agentNames') {
  setAgentNames(msg.names as Record<number, string>);
}
```

#### `renameAgent` 함수 추가 및 반환값에 포함
```typescript
const renameAgent = useCallback(
  (id: number, name: string) => {
    setAgentNames((prev) => {
      const next = { ...prev };
      if (name) {
        next[id] = name;
      } else {
        delete next[id];
      }
      return next;
    });
    vscode.postMessage({ type: 'renameAgent', id, name });
  },
  [],
);

return {
  ...
  agentNames,
  renameAgent,
  ...
};
```

---

### 4. `webview-ui/src/components/AgentLabels.tsx`
**변경 내용:** 기존 컴포넌트를 전면 재작성 — 더블클릭 인라인 편집 기능 추가

#### 추가된 props
```typescript
agentNames: Record<number, string>;
onRenameAgent: (id: number, name: string) => void;
```

#### 핵심 동작
- `editingId` 상태로 현재 편집 중인 에이전트 추적
- 라벨 더블클릭 → input으로 전환
- Enter / blur → `onRenameAgent()` 호출 후 저장
- Esc → 취소
- 라벨 표시 우선순위: `subLabelMap` > `agentNames[id]` > `Agent #${id}`
- 서브에이전트는 `pointerEvents: 'none'` 유지 (편집 불가)

---

### 5. `webview-ui/src/App.tsx`
**변경 내용:** `AgentLabels` 컴포넌트를 App에 연결

#### import 추가
```typescript
import { AgentLabels } from './components/AgentLabels.js';
```

#### `useExtensionMessages` 반환값에서 추가 구조분해
```typescript
agentNames,
renameAgent,
```

#### 렌더링에 `AgentLabels` 추가 (ToolOverlay 위에)
```tsx
{!isDebugMode && (
  <AgentLabels
    officeState={officeState}
    agents={agents}
    agentStatuses={agentStatuses}
    agentNames={agentNames}
    containerRef={containerRef}
    zoom={editor.zoom}
    panRef={editor.panRef}
    subagentCharacters={subagentCharacters}
    onRenameAgent={renameAgent}
  />
)}
```

---

## 메시지 통신 구조

```
[웹뷰] 더블클릭 → 이름 입력 → Enter
    ↓ postMessage({ type: 'renameAgent', id, name })
[익스텐션] workspaceState에 저장

[익스텐션] webviewReady 수신 시
    ↓ postMessage({ type: 'agentNames', names: {...} })
[웹뷰] agentNames 상태 업데이트 → 라벨 렌더링
```

---

## 사용 방법

| 동작 | 방법 |
|------|------|
| 이름 변경 | 캐릭터 머리 위 라벨 **더블클릭** |
| 저장 | **Enter** 또는 다른 곳 클릭 |
| 취소 | **Esc** |
| 이름 초기화 | 편집 후 빈 칸으로 저장 |

이름은 VS Code workspace state에 영구 저장되어 재시작 후에도 유지됩니다.

---

## 빌드 방법

```bash
cd /home/asung-pc-aisolutions/test/pixel_agent
npm install
cd webview-ui && npm install && cd ..
npm run build
```

빌드 후 VS Code에서 `F5` → Extension Development Host 창 → 하단 패널에서 Pixel Agents 열기
