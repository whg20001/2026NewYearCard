<template>
  <canvas ref="canvasRef" class="fireworks-canvas"></canvas>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvasRef = ref(null)
let ctx = null
let width = 0
let height = 0
let particles = []
let fireworks = []
let animationId = null
let intervalId = null

// 随机颜色
const colors = [
  '#FFD700', // 金
  '#FF4500', // 红橙
  '#FF69B4', // 粉
  '#00FF7F', // 春绿
  '#00BFFF', // 深天蓝
  '#FFA500', // 橙
  '#FFFFFF', // 白
  '#FF1493', // 深粉红
  '#7B68EE', // 中板岩蓝
  '#00CED1'  // 深青色
]

function randomColor() {
  return colors[Math.floor(Math.random() * colors.length)]
}

class Firework {
  constructor(x, y, targetX, targetY) {
    this.x = x
    this.y = y
    this.targetX = targetX
    this.targetY = targetY
    this.speed = 4 + Math.random() * 2
    this.angle = Math.atan2(targetY - y, targetX - x)
    this.vx = Math.cos(this.angle) * this.speed
    this.vy = Math.sin(this.angle) * this.speed
    this.distanceToTarget = Math.hypot(targetX - x, targetY - y)
    this.distanceTraveled = 0
    this.dead = false
    this.color = randomColor()
    this.tail = []
    this.tailLength = 8
  }

  update() {
    this.tail.push({ x: this.x, y: this.y })
    if (this.tail.length > this.tailLength) {
      this.tail.shift()
    }
    
    this.x += this.vx
    this.y += this.vy
    this.distanceTraveled += this.speed

    if (this.distanceTraveled >= this.distanceToTarget) {
      this.dead = true
      createParticles(this.targetX, this.targetY, this.color)
    }
  }

  draw() {
    // 绘制尾迹
    this.tail.forEach((point, index) => {
      const alpha = (index + 1) / this.tailLength * 0.4
      ctx.beginPath()
      ctx.arc(point.x, point.y, 2, 0, Math.PI * 2)
      ctx.fillStyle = this.color
      ctx.globalAlpha = alpha
      ctx.fill()
    })
    ctx.globalAlpha = 1
    
    // 绘制烟花主体
    ctx.beginPath()
    ctx.arc(this.x, this.y, 3, 0, Math.PI * 2)
    ctx.fillStyle = this.color
    ctx.shadowBlur = 10
    ctx.shadowColor = this.color
    ctx.fill()
    ctx.shadowBlur = 0
  }
}

class Particle {
  constructor(x, y, color) {
    this.x = x
    this.y = y
    this.color = color
    const angle = Math.random() * Math.PI * 2
    const speed = Math.random() * 6 + 2
    this.vx = Math.cos(angle) * speed
    this.vy = Math.sin(angle) * speed
    this.alpha = 1
    this.decay = Math.random() * 0.015 + 0.008
    this.gravity = 0.06
    this.size = Math.random() * 2 + 1
  }

  update() {
    this.vx *= 0.96
    this.vy *= 0.96
    this.vy += this.gravity
    this.x += this.vx
    this.y += this.vy
    this.alpha -= this.decay
  }

  draw() {
    ctx.save()
    ctx.globalAlpha = this.alpha
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2)
    ctx.fillStyle = this.color
    ctx.shadowBlur = 8
    ctx.shadowColor = this.color
    ctx.fill()
    ctx.restore()
  }
}

function createParticles(x, y, color) {
  const particleCount = 80 + Math.floor(Math.random() * 40)
  for (let i = 0; i < particleCount; i++) {
    particles.push(new Particle(x, y, color))
  }
}

function resize() {
  const canvas = canvasRef.value
  if (canvas) {
    width = canvas.width = window.innerWidth
    height = canvas.height = window.innerHeight
  }
}

function animate() {
  // 清除画布使背景透明，可以看到星星
  ctx.clearRect(0, 0, width, height)

  fireworks = fireworks.filter(fw => {
    fw.update()
    fw.draw()
    return !fw.dead
  })

  particles = particles.filter(p => {
    p.update()
    p.draw()
    return p.alpha > 0
  })

  animationId = requestAnimationFrame(animate)
}

function launchRandomFirework() {
  const startX = Math.random() * width
  const targetX = Math.random() * width * 0.8 + width * 0.1
  const targetY = Math.random() * height * 0.5 + height * 0.05
  fireworks.push(new Firework(startX, height, targetX, targetY))
}

function handleClick(e) {
  const rect = canvasRef.value.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  createParticles(x, y, randomColor())
  fireworks.push(new Firework(width / 2, height, x, y))
}

onMounted(() => {
  const canvas = canvasRef.value
  ctx = canvas.getContext('2d')
  resize()
  
  window.addEventListener('resize', resize)
  canvas.addEventListener('click', handleClick)
  
  // 自动燃放烟花
  intervalId = setInterval(launchRandomFirework, 1000)
  
  // 初始发射几个烟花
  for (let i = 0; i < 3; i++) {
    setTimeout(launchRandomFirework, i * 300)
  }
  
  animate()
})

onUnmounted(() => {
  window.removeEventListener('resize', resize)
  if (canvasRef.value) {
    canvasRef.value.removeEventListener('click', handleClick)
  }
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  if (intervalId) {
    clearInterval(intervalId)
  }
})
</script>

<style scoped>
.fireworks-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: block;
  z-index: 1;
  pointer-events: auto;
}
</style>
