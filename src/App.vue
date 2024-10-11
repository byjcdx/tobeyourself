<script setup lang="ts">
import { ref } from 'vue'
import WelcomePage from './components/WelcomePage.vue'
import GoalSetting from './components/GoalSetting.vue'
import PlanGeneration from './components/PlanGeneration.vue'
import TaskPlanning from './components/TaskPlanning.vue'
import CheckInRewards from './components/CheckInRewards.vue'

const currentPage = ref('welcome')

const navigateTo = (page: string) => {
  currentPage.value = page
}
</script>

<template>
  <div class="app-container">
    <nav>
      <button @click="navigateTo('welcome')" :class="{ active: currentPage === 'welcome' }">Home</button>
      <button @click="navigateTo('goal-setting')" :class="{ active: currentPage === 'goal-setting' }">Goal Setting</button>
      <button @click="navigateTo('plan-generation')" :class="{ active: currentPage === 'plan-generation' }">Plan Generation</button>
      <button @click="navigateTo('task-planning')" :class="{ active: currentPage === 'task-planning' }">Task Planning</button>
      <button @click="navigateTo('check-in-rewards')" :class="{ active: currentPage === 'check-in-rewards' }">Check-in & Rewards</button>
    </nav>

    <main>
      <transition name="fade" mode="out-in">
        <component :is="currentPage === 'welcome' ? WelcomePage :
                    currentPage === 'goal-setting' ? GoalSetting :
                    currentPage === 'plan-generation' ? PlanGeneration :
                    currentPage === 'task-planning' ? TaskPlanning :
                    CheckInRewards">
        </component>
      </transition>
    </main>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap');

:root {
  --primary-color: #4A90E2;
  --secondary-color: #50E3C2;
  --background-color: #F5F5F5;
  --text-color: #333333;
  --accent-color: #F5A623;
}

body {
  font-family: 'Roboto', sans-serif;
  background-color: var(--background-color);
  color: var(--text-color);
  line-height: 1.6;
}

.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

nav {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  background-color: white;
  border-radius: 8px;
  padding: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

nav button {
  padding: 10px 15px;
  background-color: transparent;
  color: var(--text-color);
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s ease;
}

nav button:hover {
  background-color: var(--primary-color);
  color: white;
}

nav button.active {
  background-color: var(--primary-color);
  color: white;
}

main {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

h1, h2, h3 {
  color: var(--primary-color);
}

button {
  padding: 10px 15px;
  background-color: var(--primary-color);
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s ease;
}

button:hover {
  background-color: var(--secondary-color);
  transform: translateY(-2px);
}

button:active {
  transform: translateY(0);
}

input[type="text"], input[type="number"], textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 16px;
  transition: border-color 0.3s ease;
}

input[type="text"]:focus, input[type="number"]:focus, textarea:focus {
  border-color: var(--primary-color);
  outline: none;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>