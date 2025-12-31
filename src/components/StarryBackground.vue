<template>
  <div class="starry-background">
    <div
      v-for="star in stars"
      :key="star.id"
      class="star"
      :style="{
        left: star.x + '%',
        top: star.y + '%',
        width: star.size + 'px',
        height: star.size + 'px',
        animationDelay: star.delay + 's',
        animationDuration: star.duration + 's'
      }"
    ></div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const stars = ref([])

onMounted(() => {
  // 生成随机星星
  const starCount = 150
  for (let i = 0; i < starCount; i++) {
    stars.value.push({
      id: i,
      x: Math.random() * 100,
      y: Math.random() * 70, // 只在上方70%区域显示星星，避免覆盖底部图片
      size: Math.random() * 2.5 + 0.5,
      delay: Math.random() * 5,
      duration: Math.random() * 3 + 2
    })
  }
})
</script>

<style scoped>
.starry-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
  background: linear-gradient(180deg, #000000 0%, #0a0a15 50%, #000000 100%);
}

.star {
  position: absolute;
  background: #ffffff;
  border-radius: 50%;
  box-shadow: 
    0 0 3px #ffffff,
    0 0 6px #ffffff,
    0 0 10px rgba(255, 255, 255, 0.5);
  animation: twinkle ease-in-out infinite;
}

@keyframes twinkle {
  0%, 100% {
    opacity: 0.3;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.2);
  }
}
</style>
