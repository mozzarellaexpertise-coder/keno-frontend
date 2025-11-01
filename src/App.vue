<script setup>
import { ref } from "vue";

const allNumbers = Array.from({ length: 80 }, (_, i) => i + 1);
const selectedNumbers = ref([]);
const drawnNumbers = ref([]);
const isDrawing = ref(false);
let interval;

// Add player number selection
function toggleSelect(n) {
  if (isDrawing.value) return; // block while drawing

  if (selectedNumbers.value.includes(n)) {
    selectedNumbers.value = selectedNumbers.value.filter(x => x !== n);
  } else if (selectedNumbers.value.length < 10) {
    selectedNumbers.value.push(n);
  }
}

// Fake backend animation
async function startDraw() {
  if (isDrawing.value || selectedNumbers.value.length === 0) return;

  drawnNumbers.value = [];
  isDrawing.value = true;
  let count = 0;

  interval = setInterval(() => {
    if (count >= 20) {
      clearInterval(interval);
      isDrawing.value = false;
      return;
    }

    const remaining = allNumbers.filter(n => !drawnNumbers.value.includes(n));
    const next = remaining[Math.floor(Math.random() * remaining.length)];
    drawnNumbers.value.push(next);
    count++;
  }, 500);
}
</script>

<template>
  <div class="container">
    <h1>🎰 Keno Draw</h1>

    <p class="info">
      Selected: <strong>{{ selectedNumbers.length }}</strong> / 10
    </p>

    <button @click="startDraw" :disabled="isDrawing || selectedNumbers.length === 0">
      {{ isDrawing ? "Drawing..." : "Start Draw" }}
    </button>

    <div class="grid">
      <div
        v-for="n in allNumbers"
        :key="n"
        @click="toggleSelect(n)"
        :class="[
          'number',
          drawnNumbers.includes(n) ? 'hit' :
          selectedNumbers.includes(n) ? 'selected' : ''
        ]"
      >
        {{ n }}
      </div>
    </div>
  </div>
</template>

<style>
.container {
  text-align: center;
  margin: 20px;
  font-family: Arial, sans-serif;
}

.info {
  margin: 10px 0;
  font-size: 18px;
}

button {
  padding: 10px 25px;
  font-size: 20px;
  margin-bottom: 20px;
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: default;
}

.grid {
  display: grid;
  grid-template-columns: repeat(10, 1fr);
  gap: 8px;
  max-width: 600px;
  margin: auto;
}

.number {
  padding: 12px;
  border-radius: 8px;
  background: #222;
  color: #ccc;
  font-size: 16px;
  cursor: pointer;
  transition: 0.2s;
}

.number.selected {
  background: dodgerblue;
  color: white;
  font-weight: bold;
}

.number.hit {
  background: gold;
  color: black;
  font-weight: bold;
}
</style>