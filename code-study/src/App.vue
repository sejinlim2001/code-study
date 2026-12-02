<script setup>
import { ref, computed, watch } from 'vue'
import { marked } from 'marked'
import hljs from 'highlight.js'
import 'highlight.js/styles/vs2015.css' // VS Code 다크 모드 테마

const STORAGE_KEY = 'code-analyzer-snippets'

const getToday = () => {
  const offset = new Date().getTimezoneOffset() * 60000
  return new Date(Date.now() - offset).toISOString().slice(0, 10)
}

const loadSnippets = () => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    return saved ? JSON.parse(saved) : []
  } catch {
    return []
  }
}

// 기본 상태
const snippets = ref(loadSnippets())
const selectedId = ref(snippets.value[0]?.id ?? null)
const isAdding = ref(false)

// 새 코드 입력 폼 상태
const form = ref({
  date: getToday(),
  title: '',
  code: ''
})

// 2단계 추가: 선택된 줄 범위 및 메모 입력 상태
const selectionStart = ref(null)
const selectionEnd = ref(null)
const noteInput = ref('')

// localStorage 자동 저장
watch(
  snippets,
  (newVal) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newVal))
  },
  { deep: true }
)

// 날짜별 그룹화
const groupedSnippets = computed(() => {
  const groups = {}
  for (const item of snippets.value) {
    if (!groups[item.date]) groups[item.date] = []
    groups[item.date].push(item)
  }
  return Object.keys(groups)
    .sort((a, b) => b.localeCompare(a))
    .map((date) => ({ date, items: groups[date] }))
})

const selectedSnippet = computed(() =>
  snippets.value.find((item) => item.id === selectedId.value)
)

// 선택된 코드를 줄 단위 배열로 분리
const codeLines = computed(() => {
  if (!selectedSnippet.value) return []
  return selectedSnippet.value.code.split('\n')
})

// 줄별 문법 강조 HTML 생성
const highlightedLines = computed(() => {
  if (!selectedSnippet.value) return []
  const rawCode = selectedSnippet.value.code
  const detectedLang = hljs.highlightAuto(rawCode).language

  return rawCode.split('\n').map((line) => {
    if (!line) return ' '
    try {
      return detectedLang
        ? hljs.highlight(line, { language: detectedLang }).value
        : hljs.highlightAuto(line).value
    } catch {
      return line
    }
  })
})

// AI 피드백 마크다운 -> HTML 변환
const renderedAiFeedback = computed(() => {
  if (!currentAiFeedback.value) return ''
  return marked.parse(currentAiFeedback.value)
})

// 현재 선택된 줄 범위 키 (예: "5" 또는 "5-12")
const selectedRangeKey = computed(() => {
  if (selectionStart.value === null) return null
  const start = Math.min(selectionStart.value, selectionEnd.value)
  const end = Math.max(selectionStart.value, selectionEnd.value)
  return start === end ? `${start}` : `${start}-${end}`
})

// 선택된 범위의 코드 미리보기
const selectedCodeText = computed(() => {
  if (selectionStart.value === null) return ''
  const start = Math.min(selectionStart.value, selectionEnd.value)
  const end = Math.max(selectionStart.value, selectionEnd.value)
  return codeLines.value.slice(start - 1, end).join('\n')
})

// 현재 코드에 저장된 메모 목록 (줄 번호 순 정렬)
const savedNotesList = computed(() => {
  const notes = selectedSnippet.value?.notes || {}
  return Object.entries(notes)
    .map(([key, text]) => ({
      key,
      start: Number(key.split('-')[0]),
      text
    }))
    .sort((a, b) => a.start - b.start)
})

// 특정 줄이 현재 선택 범위에 포함되는지 확인
const isLineSelected = (lineNum) => {
  if (selectionStart.value === null) return false
  const start = Math.min(selectionStart.value, selectionEnd.value)
  const end = Math.max(selectionStart.value, selectionEnd.value)
  return lineNum >= start && lineNum <= end
}

// 특정 줄에 저장된 메모가 있는지 확인 (하이라이트 표시용)
const hasNoteOnLine = (lineNum) => {
  const notes = selectedSnippet.value?.notes || {}
  return Object.keys(notes).some((key) => {
    const [start, end] = key.split('-').map(Number)
    return lineNum >= start && lineNum <= (end ?? start)
  })
}

// 줄 클릭 핸들러 (일반 클릭: 1줄 / Shift+클릭: 범위 선택)
const handleLineClick = (lineNum, event) => {
  if (event.shiftKey && selectionStart.value !== null) {
    selectionEnd.value = lineNum
  } else {
    selectionStart.value = lineNum
    selectionEnd.value = lineNum
  }
  // 해당 범위에 기존 메모가 있으면 불러오기
  const notes = selectedSnippet.value?.notes || {}
  noteInput.value = notes[selectedRangeKey.value] ?? ''
}

// 우측 목록에서 기존 메모 클릭 시 해당 범위로 이동
const focusNote = (key) => {
  const [start, end] = key.split('-').map(Number)
  selectionStart.value = start
  selectionEnd.value = end ?? start
  noteInput.value = selectedSnippet.value.notes[key] ?? ''
}

// 메모 저장
const saveNote = () => {
  if (!selectedSnippet.value || !selectedRangeKey.value) return
  if (!selectedSnippet.value.notes) selectedSnippet.value.notes = {}

  const trimmed = noteInput.value.trim()
  if (trimmed) {
    selectedSnippet.value.notes[selectedRangeKey.value] = trimmed
  } else {
    delete selectedSnippet.value.notes[selectedRangeKey.value]
  }
}

// 메모 삭제
const deleteNote = (key) => {
  if (!selectedSnippet.value?.notes) return
  delete selectedSnippet.value.notes[key]
  if (selectedRangeKey.value === key) {
    noteInput.value = ''
  }
}

// 코드 추가/선택/삭제
const startAdd = () => {
  form.value = { date: getToday(), title: '', code: '' }
  isAdding.value = true
}

const saveSnippet = () => {
  if (!form.value.title.trim() || !form.value.code.trim()) {
    alert('제목과 코드를 모두 입력해 주세요.')
    return
  }
  const newSnippet = {
    id: Date.now(),
    date: form.value.date,
    title: form.value.title.trim(),
    code: form.value.code,
    notes: {}
  }
  snippets.value.unshift(newSnippet)
  selectSnippet(newSnippet.id)
}

const selectSnippet = (id) => {
  selectedId.value = id
  isAdding.value = false
  selectionStart.value = null
  selectionEnd.value = null
  noteInput.value = ''
}

const deleteSnippet = (id) => {
  if (!confirm('이 코드를 삭제할까요?')) return
  snippets.value = snippets.value.filter((item) => item.id !== id)
  if (selectedId.value === id) {
    selectSnippet(snippets.value[0]?.id ?? null)
  }
}

// 로컬 개발 환경 여부 (npm run dev일 때만 true)
const isDev = import.meta.env.DEV

// AI 설정 상태 (Groq 기본, 로컬에서만 Ollama 선택 가능)
const aiProvider = ref('groq')
const groqApiKey = ref(localStorage.getItem('groq-api-key') || '')
const groqModel = ref('openai/gpt-oss-120b')
const ollamaModel = ref('qwen2.5-coder:7b')
const isVerifying = ref(false)
const aiError = ref('')

watch(groqApiKey, (newKey) => {
  localStorage.setItem('groq-api-key', newKey)
})

const currentAiFeedback = computed(() => {
  if (!selectedSnippet.value || !selectedRangeKey.value) return ''
  return selectedSnippet.value.aiFeedbacks?.[selectedRangeKey.value] ?? ''
})

// Groq & Ollama 통합 검증 함수
const verifyWithAI = async () => {
  if (!selectedSnippet.value || !selectedRangeKey.value) return
  if (!noteInput.value.trim()) {
    alert('먼저 내 분석 메모를 작성해 주세요.')
    return
  }

  const useOllama = isDev && aiProvider.value === 'ollama'
  if (!useOllama && !groqApiKey.value.trim()) {
    alert('Groq API 키를 입력해 주세요.')
    return
  }

  saveNote()
  isVerifying.value = true
  aiError.value = ''

  const prompt = `당신은 시니어 소프트웨어 엔지니어입니다.
아래 [전체 코드]의 맥락을 참고하여, 사용자가 [선택한 코드]에 대해 작성한 [사용자 분석]이 정확한지 검증해 주세요.

[전체 코드]
${selectedSnippet.value.code}

[선택한 코드 (${selectedRangeKey.value}번 줄)]
${selectedCodeText.value}

[사용자 분석]
${noteInput.value}

다음 규칙을 반드시 지켜 한국어로 간결하게 답변하세요:
- 사용자의 분석이 이미 정확하고 충분하다면 억지로 단점이나 보완점을 지어내지 마세요.
- 1. 정확성: 맞음 / 부분적으로 맞음 / 틀림 중 하나로 평가하고 이유를 설명
- 2. 놓친 포인트: 정말 중요한 오류나 예외(타임존, 엣지 케이스 등)가 있을 때만 작성 (없으면 "없음")
- 3. 보완 제안: 실무적으로 꼭 알아두면 좋은 팁이 있을 때만 작성 (없으면 "없음")`

  try {
    let resultText = ''

    if (useOllama) {
      // 1) 로컬 Ollama 호출 (개발 환경 전용)
      const res = await fetch('/api/ollama/api/generate', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          model: ollamaModel.value,
          prompt,
          stream: false
        })
      })
      if (!res.ok) throw new Error(`Ollama 오류 (상태 코드: ${res.status})`)
      const data = await res.json()
      resultText = data.response
    } else {
      // 2) Groq API 호출
      const res = await fetch('https://api.groq.com/openai/v1/chat/completions', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${groqApiKey.value.trim()}`
        },
        signal: AbortSignal.timeout(15000),
        body: JSON.stringify({
          model: groqModel.value,
          messages: [{ role: 'user', content: prompt }],
          temperature: 0.3,
          max_tokens: 800 // 1,000 미만으로 제한하여 OTPM 에러 방지
        })
      })
      if (!res.ok) {
        const errData = await res.json().catch(() => ({}))
        throw new Error(errData.error?.message || `Groq 오류 (${res.status})`)
      }
      const data = await res.json()
      resultText = data.choices?.[0]?.message?.content || '응답이 비어 있습니다.'
    }

    if (!selectedSnippet.value.aiFeedbacks) {
      selectedSnippet.value.aiFeedbacks = {}
    }
    const providerTag = useOllama
      ? `[Ollama: ${ollamaModel.value}]`
      : `[Groq: ${groqModel.value}]`
    selectedSnippet.value.aiFeedbacks[selectedRangeKey.value] = `${providerTag}\n\n${resultText}`
  } catch (err) {
    if (err.name === 'TimeoutError') {
      aiError.value = '연결 시간 초과(15초): 잠시 후 다시 시도해 주세요.'
    } else {
      aiError.value = `연결 실패: ${err.message}`
    }
  } finally {
    isVerifying.value = false
  }
}


</script>

<template>
  <div class="app-container">
    <!-- 1. 좌측 사이드바 -->
    <aside class="sidebar">
      <div class="sidebar-header">
        <h2>Code Study</h2>
        <button class="btn-primary" @click="startAdd">+ 새 코드</button>
      </div>

      <div class="snippet-list">
        <p v-if="groupedSnippets.length === 0" class="empty-msg">
          저장된 코드가 없습니다.
        </p>

        <div v-for="group in groupedSnippets" :key="group.date" class="date-group">
          <div class="date-label">{{ group.date }}</div>
          <div
            v-for="item in group.items"
            :key="item.id"
            class="snippet-item"
            :class="{ active: !isAdding && selectedId === item.id }"
            @click="selectSnippet(item.id)"
          >
            <span class="snippet-title">{{ item.title }}</span>
            <button
              class="btn-delete"
              title="삭제"
              @click.stop="deleteSnippet(item.id)"
            >
              ×
            </button>
          </div>
        </div>
      </div>
    </aside>

    <!-- 2. 중앙 메인 영역 -->
    <main class="main-content">
      <!-- 새 코드 작성 폼 -->
      <div v-if="isAdding" class="editor-form">
        <h2>새 코드 추가</h2>
        <div class="form-row">
          <input v-model="form.date" type="date" class="input-date" />
          <input
            v-model="form.title"
            type="text"
            placeholder="코드 제목 (예: 퀵 정렬 구현)"
            class="input-title"
          />
        </div>
        <textarea
          v-model="form.code"
          placeholder="여기에 분석할 코드를 붙여넣으세요..."
          class="input-code"
          spellcheck="false"
        ></textarea>
        <div class="form-actions">
          <button class="btn-secondary" @click="isAdding = false">취소</button>
          <button class="btn-primary" @click="saveSnippet">저장</button>
        </div>
      </div>

      <!-- 줄 단위 코드 뷰어 -->
      <div v-else-if="selectedSnippet" class="code-viewer">
        <div class="viewer-header">
          <span class="badge-date">{{ selectedSnippet.date }}</span>
          <h1>{{ selectedSnippet.title }}</h1>
          <p class="guide-text">
            줄을 클릭해 메모를 남기세요. (<strong>Shift + 클릭</strong>으로 여러 줄 범위 선택)
          </p>
        </div>

        <div class="code-lines-box">
          <div
            v-for="(line, idx) in highlightedLines"
            :key="idx"
            class="code-line"
            :class="{
              selected: isLineSelected(idx + 1),
              'has-note': hasNoteOnLine(idx + 1)
            }"
            @click="handleLineClick(idx + 1, $event)"
          >
            <span class="line-num">{{ idx + 1 }}</span>
            <span class="line-text" v-html="line"></span>
          </div>
        </div>
      </div>

      <div v-else class="empty-main">
        <p>좌측에서 코드를 선택하거나 <strong>+ 새 코드</strong> 버튼을 눌러 시작하세요.</p>
      </div>
    </main>

    <!-- 3. 우측 분석 메모 패널 -->
    <aside v-if="!isAdding && selectedSnippet" class="note-panel">
      <div class="panel-section">
        <h3>분석 메모</h3>

        <div v-if="selectedRangeKey" class="note-editor">
          <div class="selected-badge">{{ selectedRangeKey }}번 줄</div>
          <pre class="mini-code"><code>{{ selectedCodeText }}</code></pre>
          <textarea
            v-model="noteInput"
            placeholder="이 코드가 어떤 역할을 하는지 내 언어로 정리해 보세요..."
            class="note-textarea"
          ></textarea>
          <div class="note-actions">
            <button
              v-if="selectedSnippet.notes?.[selectedRangeKey]"
              class="btn-danger"
              @click="deleteNote(selectedRangeKey)"
            >
              삭제
            </button>
            <button class="btn-primary" @click="saveNote">메모 저장</button>
          </div>
          <div class="ai-section">
            <div class="ai-provider-row">
              <!-- 로컬 개발 환경에서만 Groq / Ollama 토글 표시 -->
              <div v-if="isDev" class="provider-toggle">
                <button
                  type="button"
                  class="toggle-btn"
                  :class="{ active: aiProvider === 'groq' }"
                  @click="aiProvider = 'groq'"
                >
                  Groq
                </button>
                <button
                  type="button"
                  class="toggle-btn"
                  :class="{ active: aiProvider === 'ollama' }"
                  @click="aiProvider = 'ollama'"
                >
                  Ollama
                </button>
              </div>
              <span v-else class="provider-label">Groq AI 검증</span>

              <button
                class="btn-ai"
                :disabled="isVerifying"
                @click="verifyWithAI"
              >
                {{ isVerifying ? '검증 중...' : 'AI 검증' }}
              </button>
            </div>

            <div class="ai-controls">
              <input
                v-if="isDev && aiProvider === 'ollama'"
                v-model="ollamaModel"
                type="text"
                class="input-model"
                placeholder="Ollama 모델명 (예: qwen2.5-coder:7b)"
              />
              <input
                v-else
                v-model="groqApiKey"
                type="password"
                class="input-model"
                placeholder="Groq API 키 입력 (자동 저장됨)"
              />
            </div>

            <p v-if="aiError" class="ai-error">{{ aiError }}</p>

            <div v-if="currentAiFeedback" class="ai-feedback-box">
              <div class="ai-feedback-title">AI 피드백</div>
              <div class="ai-feedback-content markdown-body" v-html="renderedAiFeedback"></div>
            </div>
          </div>
        </div>
        <p v-else class="empty-msg">
          중앙 코드에서 분석할 줄을 클릭하세요.
        </p>
      </div>

      <div class="panel-section saved-notes">
        <h3>작성된 분석 ({{ savedNotesList.length }})</h3>
        <div v-if="savedNotesList.length === 0" class="empty-msg">
          아직 작성된 메모가 없습니다.
        </div>
        <div
          v-for="note in savedNotesList"
          :key="note.key"
          class="saved-note-card"
          :class="{ active: selectedRangeKey === note.key }"
          @click="focusNote(note.key)"
        >
          <div class="card-header">
            <span class="card-line">{{ note.key }}번 줄</span>
            <button class="btn-delete" @click.stop="deleteNote(note.key)">×</button>
          </div>
          <p class="card-text">{{ note.text }}</p>
        </div>
      </div>
    </aside>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #1e1e1e;
  color: #e0e0e0;
}
</style>

<style scoped>
.app-container {
  display: flex;
  height: 100vh;
}

/* 좌측 사이드바 */
.sidebar {
  width: 240px;
  background-color: #252526;
  border-right: 1px solid #333;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
}
.sidebar-header {
  padding: 16px;
  border-bottom: 1px solid #333;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.sidebar-header h2 {
  font-size: 1.05rem;
  color: #fff;
}
.snippet-list {
  flex: 1;
  overflow-y: auto;
  padding: 12px;
}
.date-group {
  margin-bottom: 16px;
}
.date-label {
  font-size: 0.78rem;
  color: #888;
  margin-bottom: 6px;
  padding-left: 6px;
  font-weight: 600;
}
.snippet-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 10px;
  border-radius: 6px;
  cursor: pointer;
  margin-bottom: 4px;
  font-size: 0.88rem;
}
.snippet-item:hover {
  background-color: #2d2d30;
}
.snippet-item.active {
  background-color: #094771;
  color: #fff;
}
.snippet-title {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* 중앙 메인 영역 */
.main-content {
  flex: 1;
  padding: 20px 24px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  min-width: 0;
}
.viewer-header {
  margin-bottom: 14px;
  padding-bottom: 12px;
  border-bottom: 1px solid #333;
}
.badge-date {
  font-size: 0.8rem;
  color: #4fc3f7;
}
.viewer-header h1 {
  font-size: 1.35rem;
  color: #fff;
  margin: 4px 0;
}
.guide-text {
  font-size: 0.82rem;
  color: #999;
}

/* 줄 단위 코드 박스 */
.code-lines-box {
  background-color: #161616;
  border: 1px solid #333;
  border-radius: 8px;
  padding: 10px 0;
  overflow-x: auto;
  font-family: 'Consolas', 'Courier New', monospace;
  font-size: 0.9rem;
  user-select: none;
}
.code-line {
  display: flex;
  padding: 2px 12px;
  cursor: pointer;
  border-left: 3px solid transparent;
  line-height: 1.55;
}
.code-line:hover {
  background-color: #242426;
}
.code-line.has-note {
  border-left-color: #4fc3f7;
  background-color: rgba(79, 195, 247, 0.08);
}
.code-line.selected {
  background-color: rgba(14, 99, 156, 0.45);
}
.line-num {
  width: 38px;
  color: #666;
  text-align: right;
  padding-right: 14px;
  flex-shrink: 0;
}
.line-text {
  white-space: pre;
  color: #dcdcdc;
}

/* 우측 메모 패널 */
.note-panel {
  width: 340px;
  background-color: #252526;
  border-left: 1px solid #333;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  overflow-y: auto;
}
.panel-section {
  padding: 16px;
  border-bottom: 1px solid #333;
}
.panel-section h3 {
  font-size: 0.95rem;
  color: #fff;
  margin-bottom: 12px;
}
.selected-badge {
  display: inline-block;
  background-color: #0e639c;
  color: #fff;
  font-size: 0.78rem;
  padding: 3px 8px;
  border-radius: 4px;
  margin-bottom: 8px;
}
.mini-code {
  background-color: #161616;
  border: 1px solid #333;
  border-radius: 6px;
  padding: 8px 10px;
  font-size: 0.8rem;
  font-family: 'Consolas', 'Courier New', monospace;
  max-height: 110px;
  overflow: auto;
  margin-bottom: 10px;
  color: #bbb;
}
.note-textarea {
  width: 100%;
  height: 110px;
  background-color: #1e1e1e;
  border: 1px solid #444;
  border-radius: 6px;
  color: #e0e0e0;
  padding: 10px;
  font-size: 0.88rem;
  resize: vertical;
  margin-bottom: 8px;
  line-height: 1.45;
}
.note-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

/* 저장된 메모 카드 */
.saved-notes {
  flex: 1;
  border-bottom: none;
}
.saved-note-card {
  background-color: #1e1e1e;
  border: 1px solid #333;
  border-radius: 6px;
  padding: 10px;
  margin-bottom: 8px;
  cursor: pointer;
}
.saved-note-card:hover {
  border-color: #555;
}
.saved-note-card.active {
  border-color: #4fc3f7;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4px;
}
.card-line {
  font-size: 0.78rem;
  color: #4fc3f7;
  font-weight: 600;
}
.card-text {
  font-size: 0.85rem;
  color: #d4d4d4;
  white-space: pre-wrap;
  line-height: 1.4;
}

/* 폼 및 버튼 공통 */
.editor-form {
  display: flex;
  flex-direction: column;
  height: 100%;
  gap: 12px;
}
.form-row {
  display: flex;
  gap: 10px;
}
.input-date,
.input-title,
.input-code {
  background-color: #2d2d30;
  border: 1px solid #444;
  color: #e0e0e0;
  border-radius: 6px;
  padding: 10px 12px;
  font-size: 0.95rem;
}
.input-title {
  flex: 1;
}
.input-code {
  flex: 1;
  resize: none;
  font-family: 'Consolas', 'Courier New', monospace;
  line-height: 1.5;
}
.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.btn-primary {
  background-color: #0e639c;
  color: #fff;
  border: none;
  padding: 7px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
}
.btn-primary:hover {
  background-color: #1177bb;
}
.btn-secondary {
  background-color: #3c3c3c;
  color: #e0e0e0;
  border: none;
  padding: 7px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
}
.btn-danger {
  background-color: #8f2d2d;
  color: #fff;
  border: none;
  padding: 7px 12px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
}
.btn-delete {
  background: none;
  border: none;
  color: #888;
  font-size: 1.05rem;
  cursor: pointer;
  padding: 0 4px;
}
.btn-delete:hover {
  color: #ff6b6b;
}
.empty-msg {
  color: #777;
  font-size: 0.85rem;
  text-align: center;
  margin-top: 16px;
}
.empty-main {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #888;
}
.ai-section {
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px solid #383838;
}
.ai-controls {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
}
.input-model {
  flex: 1;
  background-color: #1e1e1e;
  border: 1px solid #444;
  border-radius: 6px;
  color: #ccc;
  padding: 6px 8px;
  font-size: 0.8rem;
}
.btn-ai {
  background-color: #6a3ab2;
  color: #fff;
  border: none;
  padding: 7px 12px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.82rem;
  font-weight: 600;
}
.btn-ai:hover:not(:disabled) {
  background-color: #7d48cc;
}
.btn-ai:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.ai-error {
  color: #ff6b6b;
  font-size: 0.8rem;
  margin-bottom: 8px;
  line-height: 1.4;
}
.ai-feedback-box {
  background-color: #1b222c;
  border: 1px solid #2f435e;
  border-radius: 6px;
  padding: 10px;
}
.ai-feedback-title {
  font-size: 0.78rem;
  color: #82b1ff;
  font-weight: 600;
  margin-bottom: 6px;
}
.ai-feedback-content {
  font-size: 0.84rem;
  color: #e0e0e0;
  white-space: pre-wrap;
  overflow-wrap: anywhere; /* 긴 코드나 URL이 패널 밖으로 넘치지 않게 줄바꿈 */
  word-break: break-word;
  max-height: 360px;       /* 답변이 아주 길어질 때 내부 스크롤 생성 */
  overflow-y: auto;
  line-height: 1.55;
}

.ai-provider-row {
  display: flex;
  gap: 8px;
  margin-bottom: 8px;
  align-items: center;
}

.provider-toggle {
  display: flex;
  flex: 1;
  background-color: #181818;
  border: 1px solid #3c3c3c;
  border-radius: 6px;
  padding: 2px;
}

.toggle-btn {
  flex: 1;
  background: transparent;
  border: none;
  color: #888;
  font-size: 0.8rem;
  font-weight: 600;
  padding: 6px 0;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.15s, color 0.15s;
}

.toggle-btn:hover {
  color: #ccc;
}

.toggle-btn.active {
  background-color: #2d2d30;
  color: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
}

.markdown-body :deep(p) {
  margin-bottom: 8px;
}
.markdown-body :deep(ul),
.markdown-body :deep(ol) {
  padding-left: 18px;
  margin-bottom: 8px;
}
.markdown-body :deep(li) {
  margin-bottom: 4px;
}
.markdown-body :deep(code) {
  background-color: #2d2d30;
  padding: 2px 5px;
  border-radius: 4px;
  font-family: 'Consolas', monospace;
  font-size: 0.8rem;
}
.markdown-body :deep(pre) {
  background-color: #141414;
  padding: 10px;
  border-radius: 6px;
  overflow-x: auto;
  margin: 8px 0;
}
.markdown-body :deep(pre code) {
  background: none;
  padding: 0;
}

.provider-label {
  flex: 1;
  font-size: 0.85rem;
  font-weight: 600;
  color: #ccc;
}
</style>