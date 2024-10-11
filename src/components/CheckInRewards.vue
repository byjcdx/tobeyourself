<script setup lang="ts">
import { ref } from 'vue'

const coins = ref(100)
const dailyStreak = ref(5)
const rewards = ref([
  { id: 1, name: 'Custom Theme', cost: 50, purchased: false },
  { id: 2, name: 'Progress Chart', cost: 100, purchased: false },
  { id: 3, name: 'Motivational Quotes Pack', cost: 75, purchased: false },
])

const checkIn = () => {
  coins.value += 10
  dailyStreak.value++
}

const purchaseReward = (rewardId: number) => {
  const reward = rewards.value.find(r => r.id === rewardId)
  if (reward && !reward.purchased && coins.value >= reward.cost) {
    coins.value -= reward.cost
    reward.purchased = true
  }
}
</script>

<template>
  <div class="check-in-rewards">
    <h2>Check-in & Rewards</h2>
    <div class="stats">
      <div class="stat-item">
        <span class="stat-label">Coins:</span>
        <span class="stat-value">{{ coins }}</span>
      </div>
      <div class="stat-item">
        <span class="stat-label">Daily Streak:</span>
        <span class="stat-value">{{ dailyStreak }} days</span>
      </div>
    </div>
    <button @click="checkIn" class="check-in-btn">Daily Check-in</button>
    <div class="rewards-shop">
      <h3>Rewards Shop</h3>
      <ul>
        <li v-for="reward in rewards" :key="reward.id" class="reward-item">
          <span class="reward-name">{{ reward.name }}</span>
          <span class="reward-cost">{{ reward.cost }} coins</span>
          <button 
            @click="purchaseReward(reward.id)" 
            :disabled="reward.purchased || coins < reward.cost"
            class="purchase-btn"
          >
            {{ reward.purchased ? 'Purchased' : 'Buy' }}
          </button>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.check-in-rewards {
  max-width: 600px;
  margin: 0 auto;
}

.stats {
  display: flex;
  justify-content: space-around;
  background-color: #f0f0f0;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.stat-item {
  text-align: center;
}

.stat-label {
  font-weight: bold;
  color: var(--primary-color);
}

.stat-value {
  font-size: 1.2em;
  color: var(--accent-color);
}

.check-in-btn {
  display: block;
  width: 100%;
  padding: 12px;
  background-color: var(--accent-color);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 20px;
}

.check-in-btn:hover {
  background-color: #e09400;
}

.rewards-shop {
  background-color: #f9f9f9;
  padding: 15px;
  border-radius: 8px;
}

.reward-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  padding: 10px;
  background-color: white;
  border-radius: 5px;
  transition: all 0.3s ease;
}

.reward-item:hover {
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.reward-name {
  font-weight: bold;
}

.reward-cost {
  color: var(--accent-color);
}

.purchase-btn {
  padding: 5px 10px;
  background-color: var(--primary-color);
  color: white;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.purchase-btn:hover:not(:disabled) {
  background-color: var(--secondary-color);
}

.purchase-btn:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}
</style>