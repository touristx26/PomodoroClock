<template>
  <div 
    class="app-container" 
    :class="{ 'dark-theme': isDark }"
  >
    <header class="header">
      <h1 class="title">番茄时钟</h1>
      <button 
        class="theme-toggle" 
        @click="toggleTheme"
        :aria-label="isDark ? '切换到亮色主题' : '切换到暗色主题'"
      >
        <span class="theme-icon">{{ isDark ? '☀️' : '🌙' }}</span>
      </button>
    </header>
    
    <main class="main-content">
      <PomodoroClock />
    </main>
    
    <footer class="footer">
      <p>专注 · 休息 · 高效</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import PomodoroClock from './components/PomodoroClock.vue'

const isDark = ref(false)

const toggleTheme = () => {
  isDark.value = !isDark.value
  localStorage.setItem('pomodoro-theme', isDark.value ? 'dark' : 'light')
}

onMounted(() => {
  const savedTheme = localStorage.getItem('pomodoro-theme')
  if (savedTheme === 'dark') {
    isDark.value = true
  }
})
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f5f7fa;
  color: #2c3e50;
  transition: background-color 0.3s ease, color 0.3s ease;
}

.app-container.dark-theme {
  background-color: #1a1a2e;
  color: #eaeaea;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
}

.title {
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: 0.5px;
}

.theme-toggle {
  background: none;
  border: none;
  cursor: pointer;
  padding: 10px;
  border-radius: 50%;
  transition: background-color 0.2s ease;
}

.theme-toggle:hover {
  background-color: rgba(0, 0, 0, 0.1);
}

.dark-theme .theme-toggle:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.theme-icon {
  font-size: 1.25rem;
}

.main-content {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.footer {
  text-align: center;
  padding: 20px;
  font-size: 0.875rem;
  opacity: 0.7;
}
</style>
