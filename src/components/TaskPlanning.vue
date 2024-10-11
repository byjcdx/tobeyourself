<script setup lang="ts">
import { ref } from 'vue'

const schedule = ref([
  { day: 'Monday', tasks: ['Practice chords for 30 minutes', 'Learn new song intro'] },
  { day: 'Tuesday', tasks: ['Finger exercises for 15 minutes', 'Review yesterday\'s progress'] },
  { day: 'Wednesday', tasks: ['Practice strumming patterns', 'Work on song verse'] },
  { day: 'Thursday', tasks: ['Theory study for 20 minutes', 'Practice scales'] },
  { day: 'Friday', tasks: ['Full song run-through', 'Record progress video'] },
  { day: 'Saturday', tasks: ['Free practice session', 'Learn new technique'] },
  { day: 'Sunday', tasks: ['Rest day', 'Listen to inspirational music'] },
])

const addTask = (day: string) => {
  const daySchedule = schedule.value.find(s => s.day === day)
  if (daySchedule) {
    daySchedule.tasks.push('')
  }
}

const removeTask = (day: string, index: number) => {
  const daySchedule = schedule.value.find(s => s.day === day)
  if (daySchedule) {
    daySchedule.tasks.splice(index, 1)
  }
}
</script>

<template>
  <div class="task-planning">
    <h2>Weekly Task Planning</h2>
    <div v-for="day in schedule" :key="day.day" class="day-schedule">
      <h3>{{ day.day }}</h3>
      <ul>
        <li v-for="(task, index) in day.tasks" :key="index">
          <input type="text" v-model="day.tasks[index]">
          <button @click="removeTask(day.day, index)" class="remove-btn">Remove</button>
        </li>
      </ul>
      <button @click="addTask(day.day)" class="add-btn">Add Task</button>
    </div>
  </div>
</template>

<style scoped>
.task-planning {
  max-width: 800px;
  margin: 0 auto;
}

.day-schedule {
  background-color: #f9f9f9;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
}

h3 {
  margin-top: 0;
  color: var(--primary-color);
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}

input[type="text"] {
  flex-grow: 1;
  margin-right: 10px;
  padding: 8px;
}

.remove-btn {
  background-color: #ff4d4d;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 3px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.remove-btn:hover {
  background-color: #ff3333;
}

.add-btn {
  background-color: var(--secondary-color);
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.add-btn:hover {
  background-color: #3ed1b0;
}
</style>