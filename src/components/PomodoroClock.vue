<template>
  <div 
    class="pomodoro-card"
    :class="{ 'dark-theme': isDark }"
  >
    <div class="mode-selector">
      <button 
        v-for="mode in modes" 
        :key="mode.key"
        class="mode-btn"
        :class="{ active: currentMode === mode.key }"
        @click="switchMode(mode.key)"
      >
        {{ mode.label }}
      </button>
    </div>
    
    <div class="timer-display">
      <div class="time-text">{{ formattedTime }}</div>
      <div class="progress-ring">
        <svg viewBox="0 0 220 220" class="progress-svg">
          <circle 
            cx="110" 
            cy="110" 
            r="100" 
            class="progress-bg"
          />
          <circle 
            cx="110" 
            cy="110" 
            r="100" 
            class="progress-bar"
            :stroke-dasharray="circumference"
            :stroke-dashoffset="progressOffset"
          />
        </svg>
      </div>
    </div>
    
    <div class="controls">
      <button 
        v-if="!isRunning"
        class="control-btn start-btn"
        @click="startTimer"
      >
        {{ isPaused ? '继续' : '开始' }}
      </button>
      <button 
        v-else
        class="control-btn pause-btn"
        @click="pauseTimer"
      >
        暂停
      </button>
      <button 
        class="control-btn reset-btn"
        @click="resetTimer"
      >
        重置
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const modes = [
  { key: 'focus', label: '专注', duration: 25 * 60 },
  { key: 'shortBreak', label: '短休息', duration: 5 * 60 },
  { key: 'longBreak', label: '长休息', duration: 10 * 60 }
]

const currentMode = ref('focus')
const timeLeft = ref(25 * 60)
const isRunning = ref(false)
const isPaused = ref(false)
const isDark = ref(false)

let timerInterval = null

const circumference = 2 * Math.PI * 100

const progressOffset = computed(() => {
  const totalTime = modes.find(m => m.key === currentMode.value).duration
  const progress = (totalTime - timeLeft.value) / totalTime
  return circumference * (1 - progress)
})

const formattedTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60)
  const seconds = timeLeft.value % 60
  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
})

const switchMode = (modeKey) => {
  if (currentMode.value === modeKey) return
  
  if (isRunning.value) {
    pauseTimer()
  }
  
  currentMode.value = modeKey
  const mode = modes.find(m => m.key === modeKey)
  timeLeft.value = mode.duration
  isPaused.value = false
}

const startTimer = () => {
  if (isRunning.value) return
  
  isRunning.value = true
  isPaused.value = false
  
  timerInterval = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      pauseTimer()
      onTimerComplete()
    }
  }, 1000)
}

const pauseTimer = () => {
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
  isRunning.value = false
  isPaused.value = true
}

const resetTimer = () => {
  pauseTimer()
  const mode = modes.find(m => m.key === currentMode.value)
  timeLeft.value = mode.duration
  isPaused.value = false
}

const onTimerComplete = () => {
  if ('Notification' in window && Notification.permission === 'granted') {
    new Notification('番茄时钟', {
      body: currentMode.value === 'focus' ? '专注时间结束，该休息一下了！' : '休息结束，准备开始新的专注吧！',
      icon: '🍅'
    })
  }
}

const requestNotificationPermission = () => {
  if ('Notification' in window && Notification.permission === 'default') {
    Notification.requestPermission()
  }
}

const checkTheme = () => {
  const savedTheme = localStorage.getItem('pomodoro-theme')
  isDark.value = savedTheme === 'dark'
}

const handleStorageChange = (e) => {
  if (e.key === 'pomodoro-theme') {
    isDark.value = e.newValue === 'dark'
  }
}

onMounted(() => {
  checkTheme()
  requestNotificationPermission()
  window.addEventListener('storage', handleStorageChange)
})

onUnmounted(() => {
  if (timerInterval) {
    clearInterval(timerInterval)
  }
  window.removeEventListener('storage', handleStorageChange)
})

watch(currentMode, () => {
  if (isRunning.value) {
    pauseTimer()
  }
})
</script>

<style scoped>
.pomodoro-card {
  width: 100%;
  max-width: 400px;
  background: white;
  border-radius: 24px;
  padding: 40px 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
  transition: background-color 0.3s ease, box-shadow 0.3s ease;
}

.dark-theme {
  background: #16213e;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
}

.mode-selector {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 40px;
}

.mode-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 20px;
  background: #f0f0f0;
  color: #666;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.dark-theme .mode-btn {
  background: #0f3460;
  color: #a0a0a0;
}

.mode-btn:hover {
  background: #e0e0e0;
}

.dark-theme .mode-btn:hover {
  background: #1a4a7a;
}

.mode-btn.active {
  background: #ff6b6b;
  color: white;
}

.timer-display {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  margin-bottom: 40px;
  height: 240px;
}

.time-text {
  font-size: 4.5rem;
  font-weight: 700;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  color: #2c3e50;
  z-index: 10;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.dark-theme .time-text {
  color: #eaeaea;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.progress-ring {
  position: absolute;
  width: 220px;
  height: 220px;
}

.progress-svg {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.progress-bg {
  fill: none;
  stroke: #e8e8e8;
  stroke-width: 8;
}

.dark-theme .progress-bg {
  stroke: #1a1a2e;
}

.progress-bar {
  fill: none;
  stroke: #ff6b6b;
  stroke-width: 8;
  stroke-linecap: round;
  transition: stroke-dashoffset 1s linear;
}

.controls {
  display: flex;
  justify-content: center;
  gap: 16px;
}

.control-btn {
  padding: 14px 32px;
  border: none;
  border-radius: 30px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  min-width: 100px;
}

.start-btn {
  background: #ff6b6b;
  color: white;
}

.start-btn:hover {
  background: #ff5252;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 107, 107, 0.4);
}

.pause-btn {
  background: #ffb347;
  color: white;
}

.pause-btn:hover {
  background: #ffa726;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 179, 71, 0.4);
}

.reset-btn {
  background: #f0f0f0;
  color: #666;
}

.dark-theme .reset-btn {
  background: #0f3460;
  color: #a0a0a0;
}

.reset-btn:hover {
  background: #e0e0e0;
}

.dark-theme .reset-btn:hover {
  background: #1a4a7a;
}
</style>
