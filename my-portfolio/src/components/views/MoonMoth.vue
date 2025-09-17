<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 200 200"
    class="moth-svg"
    :style="{ transform: `scaleX(${direction})` }"
  >
    <!-- Alas izquierda y derecha con animación de batido -->
    <path
      d="M100 100 C40 40, 20 120, 80 140 Z"
      stroke="var(--color-red)"
      fill="none"
      stroke-width="2"
      class="wing-left"
    />
    <path
      d="M100 100 C160 40, 180 120, 120 140 Z"
      stroke="var(--color-red)"
      fill="none"
      stroke-width="2"
      class="wing-right"
    />

    <!-- Cuerpo -->
    <line x1="100" y1="85" x2="100" y2="125" stroke="var(--color-red)" stroke-width="2"/>

    <!-- Antenas -->
    <path d="M95 85 Q90 70, 80 60" stroke="var(--color-red)" fill="none" stroke-width="2"/>
    <path d="M105 85 Q110 70, 120 60" stroke="var(--color-red)" fill="none" stroke-width="2"/>
  </svg>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  direction: { type: Number, default: 1 } // 1 frente, -1 volteada
})
</script>

<style scoped>
.moth-svg {
  width: 100px;
  height: 100px;
  cursor: pointer;
}

/* Animación de alas batientes */
@keyframes flap {
  0% { transform: rotate(0deg); }
  50% { transform: rotate(15deg); }
  100% { transform: rotate(0deg); }
}

.wing-left {
  transform-origin: 80px 100px;
  animation: flap 0.3s infinite ease-in-out;
}

.wing-right {
  transform-origin: 120px 100px;
  animation: flap 0.3s infinite ease-in-out;
}
</style>
