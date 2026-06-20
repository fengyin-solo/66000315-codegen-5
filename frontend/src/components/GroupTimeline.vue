<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <h3 class="text-sm font-bold text-slate-400 mb-3">分组捕获时间线</h3>

    <div v-if="!store.matchResult || !store.matchResult.matched" class="text-slate-500 text-sm">
      {{ store.error ? '解析错误' : '等待匹配...' }}
    </div>

    <div v-else-if="timelineGroups.length === 0" class="text-slate-500 text-sm">
      无捕获分组
    </div>

    <div v-else class="space-y-4">
      <div class="relative bg-slate-900 rounded-lg p-3 overflow-x-auto">
        <div class="relative" :style="{ width: timelineWidth + 'px', minWidth: '100%' }">
          <div class="absolute top-0 bottom-0 w-px bg-cyan-500 z-10 transition-all duration-200"
               :style="{ left: currentIndicatorLeft + 'px' }">
            <div class="absolute -top-1 -left-1.5 w-3 h-3 bg-cyan-500 rounded-full"></div>
            <div class="absolute -bottom-1 -left-1.5 w-3 h-3 bg-cyan-500 rounded-full"></div>
          </div>

          <div class="space-y-2 py-2">
            <div v-for="group in timelineGroups" :key="group.groupIndex" class="h-6 relative">
              <div class="absolute left-0 top-1/2 -translate-y-1/2 text-xs text-slate-500 w-16 truncate">
                G{{ group.groupIndex }}
              </div>
              <div class="ml-16 h-full relative bg-slate-800 rounded">
                <div v-if="group.startPos >= 0"
                     class="absolute top-0 bottom-0 rounded transition-all duration-200"
                     :style="{
                       left: getGroupLeft(group) + 'px',
                       width: getGroupWidth(group) + 'px',
                       backgroundColor: store.groupColors[(group.groupIndex - 1) % store.groupColors.length] + '40',
                       borderLeft: '2px solid ' + store.groupColors[(group.groupIndex - 1) % store.groupColors.length],
                       borderRight: '2px solid ' + store.groupColors[(group.groupIndex - 1) % store.groupColors.length]
                     }">
                  <div v-if="currentGroupState(group)?.isActive"
                       class="absolute top-0 bottom-0 right-0 bg-green-400 opacity-60 rounded-r"
                       :style="{ width: getActiveProgress(group) + '%' }">
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="flex justify-between text-xs text-slate-600 mt-1 ml-16">
            <span>0</span>
            <span>{{ maxCharIndex }}</span>
          </div>
        </div>
      </div>

      <div class="space-y-2">
        <h4 class="text-xs font-bold text-slate-500">当前步骤分组状态</h4>
        <div class="space-y-1">
          <div v-for="group in timelineGroups" :key="group.groupIndex"
               class="flex items-center gap-2 text-sm p-2 rounded bg-slate-900">
            <span class="inline-block w-3 h-3 rounded flex-shrink-0"
                  :style="{ backgroundColor: store.groupColors[(group.groupIndex - 1) % store.groupColors.length] }"></span>
            <span class="text-slate-400 w-16 flex-shrink-0">Group {{ group.groupIndex }}</span>
            <span class="flex-shrink-0 text-xs px-2 py-0.5 rounded"
                  :class="getGroupStatusClass(group)">
              {{ getGroupStatusText(group) }}
            </span>
            <span class="text-slate-200 font-mono bg-slate-800 px-2 py-0.5 rounded truncate flex-1 min-w-0">
              {{ currentGroupState(group)?.value || '∅' }}
            </span>
          </div>
        </div>
      </div>

      <div class="text-xs text-slate-500">
        步骤 {{ store.currentStep }} / {{ store.matchResult.steps.length - 1 }} · 
        字符索引 {{ currentCharIndex }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRegexStore } from '../store/regex'
import type { GroupCapture } from '../types'

const store = useRegexStore()

const currentTimelineStep = computed(() => {
  if (!store.matchResult || !store.matchResult.groupTimeline.length) return null
  const idx = Math.min(store.currentStep, store.matchResult.groupTimeline.length - 1)
  return store.matchResult.groupTimeline[idx] || null
})

const timelineGroups = computed(() => {
  if (!store.matchResult || !store.matchResult.groupTimeline.length) return []
  const firstStep = store.matchResult.groupTimeline[0]
  return firstStep ? firstStep.groups.map(g => ({
    groupIndex: g.groupIndex,
    startPos: g.startPos,
    endPos: g.endPos
  })) : []
})

const maxCharIndex = computed(() => {
  if (!store.matchResult) return 0
  const maxFromGroups = timelineGroups.value.reduce((max, g) => Math.max(max, g.endPos), 0)
  const maxFromSteps = store.matchResult.steps.reduce((max, s) => Math.max(max, s.charIndex), 0)
  return Math.max(maxFromGroups, maxFromSteps, 1)
})

const timelineWidth = computed(() => {
  return Math.max(300, maxCharIndex.value * 8)
})

const currentCharIndex = computed(() => {
  return currentTimelineStep.value?.charIndex ?? 0
})

const currentIndicatorLeft = computed(() => {
  const baseLeft = 64
  const ratio = currentCharIndex.value / maxCharIndex.value
  return baseLeft + ratio * (timelineWidth.value - baseLeft - 16)
})

function getGroupLeft(group: { startPos: number; endPos: number }) {
  const baseLeft = 0
  const ratio = group.startPos / maxCharIndex.value
  return baseLeft + ratio * (timelineWidth.value - 16)
}

function getGroupWidth(group: { startPos: number; endPos: number }) {
  if (group.endPos < 0) return 0
  const startRatio = group.startPos / maxCharIndex.value
  const endRatio = group.endPos / maxCharIndex.value
  return (endRatio - startRatio) * (timelineWidth.value - 16)
}

function currentGroupState(group: { groupIndex: number }): GroupCapture | null {
  if (!currentTimelineStep.value) return null
  return currentTimelineStep.value.groups.find(g => g.groupIndex === group.groupIndex) || null
}

function getGroupStatusClass(group: { groupIndex: number; startPos: number; endPos: number }) {
  const state = currentGroupState(group)
  if (!state || state.startPos < 0) return 'bg-slate-700 text-slate-400'
  const currentIdx = currentCharIndex.value
  if (currentIdx < group.startPos) return 'bg-slate-700 text-slate-400'
  if (currentIdx >= group.endPos) return 'bg-blue-900 text-blue-300'
  if (state.isActive) return 'bg-green-900 text-green-300'
  return 'bg-slate-700 text-slate-400'
}

function getGroupStatusText(group: { groupIndex: number; startPos: number; endPos: number }) {
  const state = currentGroupState(group)
  if (!state || state.startPos < 0) return '未开始'
  const currentIdx = currentCharIndex.value
  if (currentIdx < group.startPos) return '未开始'
  if (currentIdx >= group.endPos) return '已完成'
  if (state.isActive) return '捕获中'
  return '未开始'
}

function getActiveProgress(group: { groupIndex; startPos: number; endPos: number }) {
  const state = currentGroupState(group)
  if (!state || !state.isActive) return 0
  if (group.endPos <= group.startPos) return 100
  const current = currentCharIndex.value + 1
  const total = group.endPos - group.startPos
  const progress = ((current - group.startPos) / total) * 100
  return Math.min(100, Math.max(0, progress))
}
</script>
