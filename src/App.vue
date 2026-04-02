<script setup>
import { computed, ref } from 'vue'
import sha256 from 'crypto-js/sha256'
const title = 'Alles Gute zum Geburtstag!!'
const subtitle =
  'Bah bah bah.'
const romanticMessage =
  'Du bist mein Snookems Pookems, hihi'
const lockCombination = '1 - 2 - 3'
const successTitle = 'Unlocked'
const successMessage = 'Sehr gut!'
const errorMessage = 'Versuche es noch einmal!'

const questions = ref([
  {
    prompt: 'Rätsel 1',
    placeholder: 'Type your answer',
    answer: ['Jason'],
    userInput: ''
  },
  {
    prompt: 'Rätsel 2',
    placeholder: 'Type your answer',
    answer: ['L'],
    userInput: ''
  },
  {
    prompt: 'Rätsel 3',
    placeholder: 'Type your answer',
    answer: ['9'],
    userInput: ''
  }
])

const unlocked = ref(false)
const message = ref('')

const floatingHearts = Array.from({ length: 16 }, (_, i) => ({
  id: i,
  left: Math.random() * 100,
  duration: 9 + Math.random() * 9,
  delay: Math.random() * 8,
  size: 14 + Math.random() * 20,
  symbol: Math.random() > 0.5 ? '❤' : '♡'
}))

const progress = computed(() => {
  const answered = questions.value.filter(q => q.userInput.trim() !== '').length
  return Math.round((answered / questions.value.length) * 100)
})

function normalize(value) {
  return value
    .trim()
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9 ]/g, '')
    .replace(/\s+/g, ' ')
}

function isMatch(input, validAnswers) {
  const normalizedInput = normalize(input)
  return validAnswers.some(answer => normalize(answer) === normalizedInput)
}

function checkAnswers() {
  console.log("clicked");
  const correct = questions.value.every(q => isMatch(q.userInput, q.answer))

  if (correct) {
    unlocked.value = true
    message.value = successMessage
  } else {
    unlocked.value = false
    message.value = errorMessage
  }
}

function resetQuiz() {
  questions.value.forEach(q => {
    q.userInput = ''
  })
  unlocked.value = false
  message.value = ''
}
</script>

<template>
  <div>
    <div class="floating-hearts">
      <div
        v-for="heart in floatingHearts"
        :key="heart.id"
        class="heart"
        :style="{
          left: heart.left + '%',
          animationDuration: heart.duration + 's',
          animationDelay: heart.delay + 's',
          fontSize: heart.size + 'px'
        }"
      >
        {{ heart.symbol }}
      </div>
    </div>

    <div class="wrap">
      <div class="card">
        <div class="badge">✨ An meinen Spinky Pinky ✨</div>
        <h1>{{ title }}</h1>
        <p class="intro">{{ subtitle }}</p>

        <div v-if="!unlocked">
          <div class="progress" aria-hidden="true">
            <div class="progress-bar" :style="{ width: progress + '%' }"></div>
          </div>

          <div
            v-for="(question, index) in questions"
            :key="index"
            class="question-card"
          >
            <div class="question-top">
              <div class="question-number">Question {{ index + 1 }}</div>
            </div>

            <div class="question-text">{{ question.prompt }}</div>
            <div style="height: 10px"></div>

            <input
              v-model="question.userInput"
              :placeholder="question.placeholder"
              autocomplete="off"
            />
          </div>

          <div class="actions">
            <button class="primary" @click="checkAnswers"> Check </button>
          </div>
        </div>

        <div v-else class="result">
          <h1 class="success-heading">{{ successTitle }}</h1>

          <div class="lock-box">
            <div class="lock-title">Lock combination</div>
            <div class="combination">{{ lockCombination }}</div>
          </div>

          <p class="love-note">{{ romanticMessage }}</p>

          <div class="actions">
            <button class="secondary" @click="resetQuiz">Start again</button>
          </div>
        </div>

        <div class="message">{{ message }}</div>
        <div class="footer-note"> Hab dich lieb </div>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --bg1: #fff5f7;
  --bg2: #ffe4ec;
  --card: rgba(255, 255, 255, 0.82);
  --text: #5c2a3a;
  --muted: #8d5a6b;
  --accent: #e85d8e;
  --accent-dark: #cc3f73;
  --gold: #c79a3b;
  --success-bg: rgba(232, 93, 142, 0.1);
  --success-border: rgba(232, 93, 142, 0.3);
  --shadow: 0 20px 50px rgba(152, 74, 101, 0.16);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
  color: var(--text);
  background:
    radial-gradient(circle at top left, rgba(255, 255, 255, 0.85), transparent 32%),
    radial-gradient(circle at bottom right, rgba(255, 214, 228, 0.9), transparent 30%),
    linear-gradient(135deg, var(--bg1), var(--bg2));
  overflow-x: hidden;
}

.floating-hearts {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.heart {
  position: absolute;
  bottom: -40px;
  color: rgba(232, 93, 142, 0.22);
  animation: floatUp linear infinite;
  user-select: none;
}

@keyframes floatUp {
  from {
    transform: translateY(0) scale(1) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  to {
    transform: translateY(-120vh) scale(1.15) rotate(16deg);
    opacity: 0;
  }
}

.wrap {
  position: relative;
  z-index: 1;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 22px;
}

.card {
  width: 100%;
  max-width: 560px;
  background: var(--card);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.9);
  border-radius: 28px;
  padding: 26px 20px 24px;
  box-shadow: var(--shadow);
  position: relative;
  overflow: hidden;
}

.card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.28), transparent 28%);
  pointer-events: none;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.75);
  color: var(--accent-dark);
  font-size: 0.9rem;
  font-weight: 700;
  margin-bottom: 14px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
}

h1 {
  margin: 0;
  font-size: 2rem;
  line-height: 1.15;
  text-align: center;
}

.intro {
  margin: 12px 0 24px;
  text-align: center;
  color: var(--muted);
  line-height: 1.6;
  font-size: 1rem;
}

.progress {
  height: 10px;
  background: rgba(232, 93, 142, 0.1);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 18px;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #ff8fb2, #e85d8e);
  border-radius: 999px;
  transition: width 0.35s ease;
}

.question-card {
  padding: 16px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.62);
  border: 1px solid rgba(232, 93, 142, 0.14);
  margin-bottom: 14px;
}

.question-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 10px;
}

.question-number {
  font-size: 0.86rem;
  font-weight: 800;
  color: var(--accent-dark);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.question-text {
  font-size: 1.02rem;
  line-height: 1.45;
  font-weight: 600;
}

input {
  width: 100%;
  border: 1px solid rgba(232, 93, 142, 0.22);
  background: rgba(255, 255, 255, 0.92);
  border-radius: 16px;
  padding: 14px 15px;
  font-size: 1rem;
  color: var(--text);
  outline: none;
  transition: 0.2s ease;
}

input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 4px rgba(232, 93, 142, 0.12);
}

.actions {
  margin-top: 18px;
  display: grid;
  gap: 10px;
}

button {
  border: none;
  border-radius: 18px;
  padding: 15px 18px;
  font-size: 1rem;
  font-weight: 800;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.2s ease, filter 0.2s ease;
}

button:active {
  transform: translateY(1px) scale(0.995);
}

.primary {
  color: white;
  background: linear-gradient(135deg, var(--accent), var(--accent-dark));
  box-shadow: 0 14px 26px rgba(232, 93, 142, 0.24);
}

.secondary {
  background: rgba(255, 255, 255, 0.9);
  color: var(--accent-dark);
  border: 1px solid rgba(232, 93, 142, 0.18);
}

.message {
  margin-top: 14px;
  text-align: center;
  min-height: 22px;
  font-weight: 700;
  color: var(--accent-dark);
}

.result {
  text-align: center;
  padding: 20px 16px 10px;
}

.success-heading {
  font-size: 1.7rem;
}

.lock-box {
  margin-top: 18px;
  padding: 22px 18px;
  border-radius: 24px;
  background: var(--success-bg);
  border: 1px solid var(--success-border);
}

.lock-title {
  font-size: 0.92rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--accent-dark);
  font-weight: 800;
  margin-bottom: 12px;
}

.combination {
  font-size: 2.5rem;
  line-height: 1.1;
  font-weight: 900;
  letter-spacing: 0.16em;
  color: var(--gold);
  text-shadow: 0 2px 10px rgba(199, 154, 59, 0.18);
  word-break: break-word;
}

.love-note {
  margin-top: 16px;
  color: var(--muted);
  line-height: 1.6;
}

.footer-note {
  margin-top: 18px;
  text-align: center;
  font-size: 0.9rem;
  color: var(--muted);
}

@media (max-width: 480px) {
  .card {
    padding: 22px 16px 20px;
    border-radius: 24px;
  }

  h1 {
    font-size: 1.7rem;
  }

  .combination {
    font-size: 2rem;
    letter-spacing: 0.12em;
  }
}
</style>