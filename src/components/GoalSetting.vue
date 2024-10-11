<script setup lang="ts">
import { ref } from 'vue'

const goal = ref('')
const measurable = ref('')
const timeframe = ref('')
const relevance = ref('')

const submitGoal = () => {
  console.log('Goal submitted:', { goal: goal.value, measurable: measurable.value, timeframe: timeframe.value, relevance: relevance.value })
  // Reset form
  goal.value = ''
  measurable.value = ''
  timeframe.value = ''
  relevance.value = ''
}
</script>

<template>
  <div class="goal-setting">
    <h2>Goal Setting</h2>
    <form @submit.prevent="submitGoal">
      <div class="form-group">
        <label for="goal">Specific Goal:</label>
        <input id="goal" v-model="goal" required placeholder="e.g., Practice guitar daily">
      </div>
      <div class="form-group">
        <label for="measurable">Measurable Outcome:</label>
        <input id="measurable" v-model="measurable" required placeholder="e.g., Learn 5 new songs">
      </div>
      <div class="form-group">
        <label for="timeframe">Time Frame:</label>
        <input id="timeframe" v-model="timeframe" required placeholder="e.g., 3 months">
      </div>
      <div class="form-group">
        <label for="relevance">Relevance to Long-term Plans:</label>
        <textarea id="relevance" v-model="relevance" required placeholder="How does this goal align with your long-term plans?"></textarea>
      </div>
      <button type="submit" class="submit-btn">Set Goal</button>
    </form>
  </div>
</template>

<style scoped>
.goal-setting {
  max-width: 600px;
  margin: 0 auto;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input, textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 16px;
  transition: all 0.3s ease;
}

input:focus, textarea:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 2px rgba(74, 144, 226, 0.2);
}

.submit-btn {
  display: block;
  width: 100%;
  padding: 12px;
  background-color: var(--primary-color);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.submit-btn:hover {
  background-color: var(--secondary-color);
}

.submit-btn:active {
  transform: scale(0.98);
}
</style>