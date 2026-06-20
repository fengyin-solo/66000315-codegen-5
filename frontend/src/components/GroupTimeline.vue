<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <h3 class="text-sm font-bold text-slate-400 mb-3">分组捕获时间线</h3>

    <div v-if="!store.matchResult" class="text-slate-500 text-sm">
      {{ store.error ? '解析错误' : '等待匹配...' }}
    </div>

    <div v-else-if="!store.matchResult.matched" class="text-slate-500 text-sm">
      未匹配到结果
    </div>

    <div v-else-if="allGroups.length === 0" class="text-slate-500 text-sm">
      无捕获分组
    </div>

    <div v-else class="space-y-4">
      <div class="relative bg-slate-900 rounded-lg p-3 overflow-x-auto">
        <div class="relative" :style="{ width: timelineWidth + 'px', minWidth: '100%' }">
          <div class="absolute top-0 bottom-0 w-px bg-cyan-500 z-10 transition-all duration-150"
               :style="{ left: currentIndicatorLeft + 'px' }">
            <div class="absolute -top-1 -left-1.5 w-3 h-3 bg-cyan-500 rounded-full"></div>
            <div class="absolute -bottom-1 -left-1.5 w-3 h-3 bg-cyan-500 rounded-full"></div>
          </div>

          <div class="space-y-2 py-2">
            <div v-for="group in allGroups" :key="group.groupIndex" class="h-6 relative">
              <div class="absolute left-0 top-1/2 -translate-y-1/2 text-xs text-slate-500 w-16 truncate">
                G{{ group.groupIndex }}
              </div>
              <div class="ml-16 h-full relative bg-slate-800 rounded">
                <div v-if="group.startPos >= 0"
                     class="absolute top-0 bottom-0 rounded transition-all duration-150"
                     :style="{
                       left: getGroupLeft(group) + 'px',
                       width: Math.max(2, getGroupWidth(group)) + 'px',
                       backgroundColor: store.groupColors[(group.groupIndex - 1) % store.groupColors.length] + '40',
                       borderLeft: '2px solid ' + store.groupColors[(group.groupIndex - 1) % store.groupColors.length],
                       borderRight: '2px solid ' + store.groupColors[(group.groupIndex - 1) % store.groupColors.length]
                     }">
                  <div v-if="getGroupStatus(group) === 'active'"
                       class="absolute top-0 bottom-0 left-0 bg-green-400 opacity-50 rounded-l"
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
          <div v-for="group in allGroups" :key="group.groupIndex"
               class="flex items-center gap-2 text-sm p-2 rounded bg-slate-900">
            <span class="inline-block w-3 h-3 rounded flex-shrink-0"
                  :style="{ backgroundColor: store.groupColors[(group.groupIndex - 1) % store.groupColors.length] }"></span>
            <span class="text-slate-400 w-16 flex-shrink-0">Group {{ group.groupIndex }}</span>
            <span class="flex-shrink-0 text-xs px-2 py-0.5 rounded"
                  :class="getStatusClass(group)">
              {{ getStatusText(group) }}
            </span>
            <span class="text-slate-200 font-mono bg-slate-800 px-2 py-0.5 rounded truncate flex-1 min-w-0">
              {{ getGroupValue(group) || '∅' }}
            </span>
          </div>
        </div>
      </div>

      <div class="flex items-center justify-between text-xs text-slate-500">
        <span>步骤 {{ store.currentStep }} / {{ Math.max(0, store.matchResult.steps.length - 1) }}</span>
        <span>字符索引 {{ currentCharIndex }} / {{ maxCharIndex }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRegexStore } from '../store/regex'
import type { GroupCapture } from '../types'

const store = useRegexStore()

interface GroupInfo {
  groupIndex: number
  startPos: number
  endPos: number
  finalValue: string
}

const currentStep = computed(() => store.currentStep)

const allGroups = computed((): GroupInfo[] => {
  if (!store.matchResult) return []

  if (store.matchResult.groupTimeline && store.matchResult.groupTimeline.length > 0) {
    const firstStep = store.matchResult.groupTimeline[0]
    if (firstStep && firstStep.groups && firstStep.groups.length > 0) {
      return firstStep.groups.map(g => ({
        groupIndex: g.groupIndex,
        startPos: g.startPos,
        endPos: g.endPos,
        finalValue: g.value
      }))
    }
  }

  if (store.matchResult.groups && store.matchResult.groups.length > 0) {
    return store.matchResult.groups.map((val, idx) => ({
      groupIndex: idx + 1,
      startPos: 0,
      endPos: store.matchResult?.matchText ? store.matchResult.matchText.length : 1,
      finalValue: val
    }))
  }

  return []
})

const maxCharIndex = computed(() => {
  if (!store.matchResult) return 0
  const maxFromGroups = allGroups.value.reduce((max, g) => Math.max(max, g.endPos), 0)
  const maxFromSteps = store.matchResult.steps.reduce((max, s) => Math.max(max, s.charIndex), 0)
  return Math.max(maxFromGroups, maxFromSteps, 1)
})

const timelineWidth = computed(() => {
  return Math.max(300, maxCharIndex.value * 10)
})

const currentCharIndex = computed(() => {
  if (!store.matchResult || store.matchResult.steps.length === 0) return 0
  const idx = Math.min(currentStep.value, store.matchResult.steps.length - 1)
  return store.matchResult.steps[idx]?.charIndex ?? 0
})

const currentGroupCaptures = computed((): GroupCapture[] => {
  if (!store.matchResult || !store.matchResult.groupTimeline || store.matchResult.groupTimeline.length === 0) {
    return []
  }
  const idx = Math.min(currentStep.value, store.matchResult.groupTimeline.length - 1)
  return store.matchResult.groupTimeline[idx]?.groups ?? []
})

const currentIndicatorLeft = computed(() => {
  const baseLeft = 64
  const rightPad = 16
  const ratio = maxCharIndex.value > 0 ? currentCharIndex.value / maxCharIndex.value : 0
  return baseLeft + ratio * (timelineWidth.value - baseLeft - rightPad)
})

function getGroupLeft(group: GroupInfo) {
  const rightPad = 16
  const ratio = maxCharIndex.value > 0 ? group.startPos / maxCharIndex.value : 0
  return ratio * (timelineWidth.value - rightPad)
}

function getGroupWidth(group: GroupInfo) {
  if (group.endPos < 0 || group.startPos < 0) return 0
  const rightPad = 16
  const startRatio = maxCharIndex.value > 0 ? group.startPos / maxCharIndex.value : 0
  const endRatio = maxCharIndex.value > 0 ? group.endPos / maxCharIndex.value : 0
  return Math.max(2, (endRatio - startRatio) * (timelineWidth.value - rightPad))
}

function findGroupCapture(groupIndex: number): GroupCapture | null {
  return currentGroupCaptures.value.find(g => g.groupIndex === groupIndex) || null
}

function getGroupValue(group: GroupInfo): string {
  const capture = findGroupCapture(group.groupIndex)
  if (capture && capture.value !== undefined) {
    return capture.value
  }

  const currIdx = currentCharIndex.value
  if (group.startPos < 0) return ''
  if (currIdx < group.startPos) return ''
  if (currIdx + 1 >= group.endPos) return group.finalValue
  if (store.matchResult) {
    const endIdx = Math.min(currIdx + 1, group.endPos)
    return store.matchResult.matchText.substring(group.startPos, endIdx) || ''
  }
  return ''
}

type GroupStatus = 'pending' | 'active' | 'done'

function getGroupStatus(group: GroupInfo): GroupStatus {
  const capture = findGroupCapture(group.groupIndex)
  const currIdx = currentCharIndex.value
  const effectiveEndPos = capture ? capture.endPos : group.endPos
  const effectiveStartPos = capture ? capture.startPos : group.startPos

  if (effectiveStartPos < 0) return 'pending'
  if (currIdx < effectiveStartPos) return 'pending'
  if (currIdx + 1 >= effectiveEndPos) return 'done'
  return 'active'
}

function getStatusClass(group: GroupInfo): string {
  const status = getGroupStatus(group)
  if (status === 'active') return 'bg-green-900 text-green-300'
  if (status === 'done') return 'bg-blue-900 text-blue-300'
  return 'bg-slate-700 text-slate-400'
}

function getStatusText(group: GroupInfo): string {
  const status = getGroupStatus(group)
  if (status === 'active') return '捕获中'
  if (status === 'done') return '已完成'
  return '未开始'
}

function getActiveProgress(group: GroupInfo): number {
  const status = getGroupStatus(group)
  if (status !== 'active') return 0
  if (group.endPos <= group.startPos) return 100
  const current = currentCharIndex.value + 1
  const total = group.endPos - group.startPos
  const progress = ((current - group.startPos) / total) * 100
  return Math.min(100, Math.max(0, progress))
}
</script>
