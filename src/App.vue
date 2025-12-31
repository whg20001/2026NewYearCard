<template>
  <div class="app-container">
    <!-- 星空背景 -->
    <StarryBackground />
    
    <!-- 烟花画布 -->
    <FireworksCanvas />
    
    <!-- 新年祝福文字 -->
    <div class="greeting-container">
      <h1 class="greeting-title">
        <span class="year">2026</span>
        <span class="text">新年快乐</span>
      </h1>
      <p class="greeting-subtitle">Happy New Year</p>
      <p class="greeting-message">愿你在新的一年里，万事如意，幸福安康！</p>
    </div>
    
    <!-- 底部背景图片 -->
    <div class="bottom-background">
      <img src="/image1.png" alt="新年庆典" class="bottom-image" />
    </div>
  </div>
</template>

<script setup>
import FireworksCanvas from './components/FireworksCanvas.vue'
import StarryBackground from './components/StarryBackground.vue'
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  margin: 0;
  overflow: hidden;
  background: #000000;
  min-height: 100vh;
  font-family: 'Noto Sans SC', 'Microsoft YaHei', sans-serif;
}
</style>

<style scoped>
.app-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

/* 祝福文字容器 - 移到顶部避免遮挡底部人物 */
.greeting-container {
  position: fixed;
  top: 15%;
  left: 50%;
  transform: translateX(-50%);
  text-align: center;
  z-index: 10;
  pointer-events: none;
}

.greeting-title {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.year {
  font-size: 5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #FFD700, #FFA500, #FF6347, #FFD700);
  background-size: 200% 200%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 30px rgba(255, 215, 0, 0.5);
  animation: gradient-shift 3s ease infinite, glow 2s ease-in-out infinite alternate;
}

.text {
  font-size: 4rem;
  font-weight: 700;
  color: #FFD700;
  text-shadow: 
    0 0 10px rgba(255, 215, 0, 0.8),
    0 0 20px rgba(255, 215, 0, 0.6),
    0 0 30px rgba(255, 215, 0, 0.4),
    0 0 40px rgba(255, 215, 0, 0.3);
  animation: pulse 2s ease-in-out infinite;
}

.greeting-subtitle {
  font-size: 1.8rem;
  color: rgba(255, 255, 255, 0.9);
  letter-spacing: 8px;
  text-transform: uppercase;
  margin-bottom: 25px;
  text-shadow: 0 0 15px rgba(255, 255, 255, 0.5);
  animation: fadeInUp 1.5s ease-out;
}

.greeting-message {
  font-size: 1.3rem;
  color: rgba(255, 255, 255, 0.8);
  letter-spacing: 2px;
  line-height: 1.6;
  animation: fadeInUp 2s ease-out;
}

/* 底部背景图片 - 显示在最上层 */
.bottom-background {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  height: auto;
  z-index: 20;
  pointer-events: none;
}

.bottom-image {
  width: 100%;
  height: auto;
  max-height: 40vh;
  object-fit: cover;
  object-position: bottom;
  display: block;
  opacity: 0.9;
  mask-image: linear-gradient(to top, rgba(0, 0, 0, 1) 60%, rgba(0, 0, 0, 0) 100%);
  -webkit-mask-image: linear-gradient(to top, rgba(0, 0, 0, 1) 60%, rgba(0, 0, 0, 0) 100%);
}

/* 动画 */
@keyframes gradient-shift {
  0%, 100% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
}

@keyframes glow {
  from {
    filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.6));
  }
  to {
    filter: drop-shadow(0 0 40px rgba(255, 165, 0, 0.9));
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.02);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 响应式适配 */
@media (max-width: 768px) {
  .year {
    font-size: 3.5rem;
  }
  
  .text {
    font-size: 2.5rem;
  }
  
  .greeting-subtitle {
    font-size: 1.2rem;
    letter-spacing: 4px;
  }
  
  .greeting-message {
    font-size: 1rem;
    padding: 0 20px;
  }
  
  .bottom-image {
    max-height: 30vh;
  }
}
</style>
