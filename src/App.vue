<script setup>
import { ref } from 'vue'

const selectedCell = ref(null)
const memoMode = ref(false)

const board = ref(
  Array.from({ length: 81 }, () => ({
    value: null,
    memos: []
  }))
)

function selectCell(index) {
  selectedCell.value = index
}

function inputNumber(num) {
  if (selectedCell.value === null) return

  const cell = board.value[selectedCell.value]

  if (memoMode.value) {
    if (cell.value) return

    const index = cell.memos.indexOf(num)

    if (index >= 0) {
      cell.memos.splice(index, 1)
    } else {
      cell.memos.push(num)
      cell.memos.sort()
    }
  } else {
    cell.value = num
    cell.memos = []
  }
}

function erase() {
  if (selectedCell.value === null) return

  board.value[selectedCell.value] = {
    value: null,
    memos: []
  }
}

function toggleMemo() {
  memoMode.value = !memoMode.value
}
</script>

<template>
  <div class="min-h-screen bg-slate-100 flex flex-col items-center py-6">

    <h1 class="text-3xl font-bold mb-6">
      数独
    </h1>

    <!-- 盤面 -->
    <div
      class="grid grid-cols-9 bg-black gap-[1px]"
    >
      <div
        v-for="(cell,index) in board"
        :key="index"
        @click="selectCell(index)"
        class="relative bg-white w-10 h-10 md:w-14 md:h-14 cursor-pointer"
        :class="{
          'bg-blue-100': selectedCell === index
        }"
      >
        <!-- 本数字 -->
        <div
          v-if="cell.value"
          class="absolute inset-0 flex items-center justify-center text-2xl font-bold"
        >
          {{ cell.value }}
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
        class="px-4 py-2 rounded bg-slate-600 text-white"
      >
        ↩ Undo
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
        :class="memoMode
          ? 'bg-blue-600'
          : 'bg-slate-500'"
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