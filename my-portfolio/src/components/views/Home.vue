<template>
  <div class="home" @click="moveMoth">
    <!-- Polilla -->
    <div
      class="moth"
      :style="{ transform: `translate(${position.x}px, ${position.y}px)` }"
    >
      <MoonMoth :direction="direction"/>
    </div>

    <!-- Texto animado -->
    <div class="welcome-text">
      <div class="line">
        <span>{{ currentText[0] }}</span><span class="cursor-blink"></span>
      </div>
      <div class="line">
        <span>{{ currentText[1] }}</span>
      </div>
    </div>

    <!-- Luna cambio tema -->
    <div class="icon moon" @click.stop="toggleTheme">🌑</div>

    <!-- Esquina pasar página -->
    <div class="page-corner" @click="nextPage"></div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import MoonMoth from './MoonMoth.vue'

// Polilla vuelo natural
const position = ref({ x: window.innerWidth / 2, y: window.innerHeight / 2 })
const target = ref({ x: position.value.x, y: position.value.y })
const control = ref({ x: position.value.x, y: position.value.y }) // punto de control para curva
const direction = ref(1) // 1: frente, -1: volteada
const speed = 0.02

function randomTarget() {
  const padding = 50
  target.value.x = Math.random() * (window.innerWidth - padding * 2) + padding
  target.value.y = Math.random() * (window.innerHeight - padding * 2) + padding

  // punto de control aleatorio para curva
  control.value.x = (position.value.x + target.value.x) / 2 + (Math.random() - 0.5) * 150
  control.value.y = (position.value.y + target.value.y) / 2 + (Math.random() - 0.5) * 150

  // dirección polilla según horizontal
  direction.value = target.value.x >= position.value.x ? 1 : -1
}

function animateMoth() {
  // movimiento curvo cuadrático hacia el target
  const t = 0.02
  position.value.x = (1 - t) * (1 - t) * position.value.x + 2 * (1 - t) * t * control.value.x + t * t * target.value.x
  position.value.y = (1 - t) * (1 - t) * position.value.y + 2 * (1 - t) * t * control.value.y + t * t * target.value.y

  // si cerca del target, nuevo destino
  if (
    Math.abs(position.value.x - target.value.x) < 1 &&
    Math.abs(position.value.y - target.value.y) < 1
  ) {
    randomTarget()
  }

  requestAnimationFrame(animateMoth)
}

function moveMoth() {
  randomTarget() 
}

// Texto animado
const languageTexts = [
  ['welc', 'ome!'],
  ['bien', 'venido!'],
  ['bon', 'jour!'],
  ['will', 'kommen!'],
  ['ben', 'venuto!'],
  ['よう', 'こそ！'],
  ['환영합', '니다!']
]
const currentText = ref(['', ''])
let langIndex = 0

function typeText() {
  const [line1, line2] = languageTexts[langIndex]
  let i = 0
  let interval = setInterval(() => {
    currentText.value[0] = line1.slice(0, i + 1)
    currentText.value[1] = line2.slice(0, i + 1)
    i++
    if(i >= Math.max(line1.length, line2.length)) {
      clearInterval(interval)
      setTimeout(() => {
        currentText.value = ['', '']
        langIndex = (langIndex + 1) % languageTexts.length
        typeText()
      }, 2000)
    }
  }, 200)
}

// Tema y página
function toggleTheme() { document.body.classList.toggle('dark-theme') }
function nextPage() { alert('Pasando a la siguiente página...') }

onMounted(() => {
  randomTarget()
  animateMoth()
  typeText()
})
</script>

<style scoped>
.home {
  position: relative;
  height: 100vh;
  width: 100%;
  background-color: var(--color-bg);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.moth {
  position: absolute;
  top: 0;
  left: 0;
  transform: translate(-50%, -50%);
}

.welcome-text {
  text-align: center;
  font-size: 5rem;
  color: var(--color-text);
  line-height: 1.2;
  z-index: 1;
}

.line { display: block; }

.cursor-blink {
  border-right: 2px solid var(--color-text);
  animation: blink 0.7s step-start infinite;
}

@keyframes blink { 50% { border-color: transparent; } }

.icon.moon {
  position: absolute;
  top: var(--space-page);
  right: var(--space-page);
  font-size: 2rem;
  cursor: pointer;
  z-index: 2;
}

.page-corner {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 80px;
  height: 80px;
  background: transparent;
  border-top: 3px solid var(--color-text);
  border-left: 3px solid var(--color-text);
  cursor: pointer;
  clip-path: polygon(0 0, 100% 0, 100% 100%);
  z-index: 2;
}
</style>
