<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const selectedCell = ref(null)
const memoMode = ref(false)
const hoveredCell = ref(null)
const appRoot = ref(null)

const board = ref(
  Array.from({ length: 81 }, () => ({
    value: null,
    memos: [],
    given: false
  }))
)

// Undo/Redo 用履歴
const past = ref([])
const future = ref([])

function snapshot() {
  return board.value.map(c => ({ value: c.value, memos: [...c.memos], given: !!c.given }))
}
function restore(snap) {
  board.value = snap.map(c => ({ value: c.value, memos: [...c.memos], given: !!c.given }))
}

function pushHistory() {
  past.value.push(snapshot())
  // 履歴の深さ制限（任意）
  if (past.value.length > 200) past.value.shift()
  future.value = []
}

function selectCell(index) {
  selectedCell.value = index
}

function inputNumber(num, memoOverride) {
  if (selectedCell.value === null) return

  const cell = board.value[selectedCell.value]

  if (cell.given) return // 与えられた数字は編集不可

  const effectiveMemo = typeof memoOverride === 'boolean' ? memoOverride : memoMode.value

  if (effectiveMemo) {
    if (cell.value) return

    const idx = cell.memos.indexOf(num)
    // 履歴を保存
    pushHistory()

    if (idx >= 0) {
      cell.memos.splice(idx, 1)
    } else {
      cell.memos.push(num)
      cell.memos.sort()
    }
  } else {
    if (cell.value === num) return
    pushHistory()
    cell.value = num
    cell.memos = []
    cell.given = false
  }
}

function erase() {
  if (selectedCell.value === null) return

  const cell = board.value[selectedCell.value]
  if (cell.value === null && cell.memos.length === 0) return
  if (cell.given) return // 与えられた数字は消せない

  pushHistory()

  board.value[selectedCell.value] = {
    value: null,
    memos: [],
    given: false
  }
}

function toggleMemo() {
  memoMode.value = !memoMode.value
}

function undo() {
  if (past.value.length === 0) return
  const prev = past.value.pop()
  future.value.push(snapshot())
  restore(prev)
}

function redo() {
  if (future.value.length === 0) return
  const next = future.value.pop()
  past.value.push(snapshot())
  restore(next)
}

// 3x3 ボックスの太い線用クラスを返す
function cellClass(index) {
  const classes = [
    'relative bg-white w-10 h-10 md:w-14 md:h-14 cursor-pointer',
    'border border-gray-500 box-border'
  ]
  const col = index % 9
  const row = Math.floor(index / 9)

  if (col % 3 === 0) classes.push('border-l-2')
  if (col % 3 === 2) classes.push('border-r-2')
  if (row % 3 === 0) classes.push('border-t-2')
  if (row % 3 === 2) classes.push('border-b-2')

  // 選択セルとの行/列/ボックス一致で薄いハイライトを追加
  const sel = selectedCell.value
  if (sel !== null) {
    const selCol = sel % 9
    const selRow = Math.floor(sel / 9)
    const sameRow = selRow === row
    const sameCol = selCol === col
    const sameBox = Math.floor(selRow / 3) === Math.floor(row / 3) && Math.floor(selCol / 3) === Math.floor(col / 3)

    // 選択セル自身は個別スタイルで扱う
    if (sel === index) {
      classes.push('bg-blue-100', 'ring-2', 'ring-blue-500', 'z-10', 'transition-colors')
    } else if (sameRow || sameCol || sameBox) {
      classes.push('bg-yellow-50')
    }
  }

  return classes.join(' ')
}

// 初期問題を public/questions/test.json から読み込む
async function loadInitial() {
  try {
    const res = await fetch('/questions/test.json')
    if (!res.ok) throw new Error('Failed to load questions')
    const data = await res.json()
    if (data && Array.isArray(data.board)) {
      board.value = data.board.flat().map(n => ({ value: n === 0 ? null : n, memos: [], given: n !== 0 }))
      past.value = []
      future.value = []
      selectedCell.value = null
    }
  } catch (e) {
    console.error('loadInitial error:', e)
  }
}

function handleKeydown(e) {
  // 入力中のフォームがある場合は無視
  const active = document.activeElement
  if (active && (active.tagName === 'INPUT' || active.tagName === 'TEXTAREA' || active.isContentEditable)) return

  const k = e.key

  // 無効な修飾キーが押されている場合は無視（Ctrl/Cmd/Alt を優先して扱わない）
  if (e.ctrlKey || e.metaKey || e.altKey) return

  // 矢印キーでセル移動
  if (k === 'ArrowLeft' || k === 'ArrowRight' || k === 'ArrowUp' || k === 'ArrowDown') {
    let idx = selectedCell.value === null ? 0 : selectedCell.value
    const row = Math.floor(idx / 9)
    const col = idx % 9

    if (k === 'ArrowLeft' && col > 0) idx = idx - 1
    if (k === 'ArrowRight' && col < 8) idx = idx + 1
    if (k === 'ArrowUp' && row > 0) idx = idx - 9
    if (k === 'ArrowDown' && row < 8) idx = idx + 9

    if (idx !== selectedCell.value) selectedCell.value = idx
    e.preventDefault()
    return
  }

  // 数字キー判定: Shift 押下で e.key は '!' 等になるため e.code を優先して解析
  let digit = null
  if (/^Digit[1-9]$/.test(e.code)) {
    digit = Number(e.code.slice(5))
  } else if (/^Numpad[1-9]$/.test(e.code)) {
    digit = Number(e.code.slice(6))
  } else if (k >= '1' && k <= '9') {
    digit = Number(k)
  }

  if (digit !== null) {
    if (selectedCell.value === null) return
    const isShift = e.shiftKey === true
    inputNumber(digit, isShift)
    e.preventDefault()
    return
  }

  if (k === 'Backspace' || k === 'Delete' || k === '0') {
    if (selectedCell.value === null) return
    erase()
    e.preventDefault()
    return
  }
}

onMounted(() => {
  loadInitial()
  // ルート要素にフォーカスを当て、キーボード入力を確実に受け取る
  if (appRoot.value && typeof appRoot.value.focus === 'function') {
    appRoot.value.setAttribute('tabindex', '0')
    appRoot.value.focus()
    appRoot.value.addEventListener('keydown', handleKeydown)
  } else {
    // フォーカス可能でなければグローバルにリッスン
    window.addEventListener('keydown', handleKeydown)
  }
})

onUnmounted(() => {
  if (appRoot.value && typeof appRoot.value.removeEventListener === 'function') {
    appRoot.value.removeEventListener('keydown', handleKeydown)
  } else {
    window.removeEventListener('keydown', handleKeydown)
  }
})

</script>

<template>
  <header class="w-full bg-slate-800 text-white py-3 sticky top-0 z-50 shadow">
    <div class="max-w-3xl mx-auto px-4 text-center text-3xl font-bold">よろしく！数独！</div>
  </header>

  <div ref="appRoot" @click="appRoot && appRoot.focus()" class="min-h-screen bg-slate-100 flex flex-col items-center pt-20 py-6">

    <!-- 盤面 -->
    <div
      class="grid grid-cols-9 gap-0"
    >
      <div
        v-for="(cell,index) in board"
        :key="index"
        @click="selectCell(index)"
        @mouseenter="() => (hoveredCell.value = index)"
        @mouseleave="() => (hoveredCell.value = null)"
        :class="cellClass(index)"
        >
        <!-- 本数字 -->
        <div
          v-if="cell.value"
          :class="['absolute inset-0 flex items-center justify-center text-2xl font-bold pointer-events-none', cell.given ? 'text-slate-900' : 'text-blue-600']"
        >
          {{ cell.value }}

          <!-- 与えられたセルのツールチップ -->
          <div
            v-if="cell.given && hoveredCell === index"
            class="absolute top-0 right-0 mt-1 mr-1 bg-gray-800 text-white text-xs px-2 py-1 rounded shadow"
            role="tooltip"
          >
            初期の数字
          </div>
        </div>

        <!-- メモ -->
        <div
          v-else
          class="grid grid-cols-3 grid-rows-3 w-full h-full text-[8px] md:text-[10px]"
        >
          <div
            v-for="n in 9"
            :key="n"
            class="flex items-center justify-center"
          >
            {{ cell.memos.includes(n) ? n : '' }}
          </div>
        </div>
      </div>
    </div>

    <!-- 操作ボタン -->
    <div class="flex gap-3 mt-6">

      <button
        @click="undo"
        :disabled="past.length === 0"
        class="px-4 py-2 rounded bg-slate-600 text-white disabled:opacity-50"
      >
        ↩ Undo
      </button>

      <button
        @click="redo"
        :disabled="future.length === 0"
        class="px-4 py-2 rounded bg-gray-600 text-white disabled:opacity-50"
      >
        ↪ Redo
      </button>

      <button
        @click="erase"
        class="px-4 py-2 rounded bg-red-500 text-white"
      >
        ⌫ 消す
      </button>

      <button
        @click="toggleMemo"
        class="px-4 py-2 rounded text-white"
        :class="memoMode ? 'bg-blue-600' : 'bg-slate-500'"
      >
        ✎ メモ
      </button>

    </div>

    <!-- 数字パッド -->
    <div
      class="grid grid-cols-9 gap-2 mt-6 w-full max-w-xl px-4"
    >
      <button
        v-for="n in 9"
        :key="n"
        @click="inputNumber(n)"
        class="h-12 rounded bg-white shadow font-bold text-xl hover:bg-slate-100"
      >
        {{ n }}
      </button>
    </div>

  </div>
</template>