<script setup lang="ts">
import { ref } from 'vue'

const tasks = ref([
  { id: 1, description: 'Learn basic chords', completed: false },
  { id: 2, description: 'Practice strumming patterns', completed: false },
  { id: 3, description: 'Learn first song', completed: false },
])

const addTask = () => {
  const newTask = {
    id: tasks.value.length + 1,
    description: '',
    completed: false
  }
  tasks.value.push(newTask)
}

const removeTask = (id: number) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}
</script>

<template>
  <div class="plan-generation">
    <h2>Plan Generation</h2>
    <div class="task-list">
      <div v-for="task in tasks" :key="task.id" class="task-item">
        <input type="checkbox" v-model="task.completed" :id="'task-' + task.id">
        <input type="text" v-model="task.description" placeholder="Task description">
        <button @click="removeTask(task.id)" class="remove-btn">Remove</button>
      </div>
    </div>
    <button @click="addTask" class="add-btn">Add Task</button>
  </div>
</template>

<style scoped>
.plan-generation {
  max-width: 600px;
  margin: 0 auto;
}

.task-list {
  margin-bottom: 20px;
}

.task-item {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
  background-color: #f9f9f9;
  padding: 10px;
  border-radius: 5px;
  transition: all 0.3s ease;
}

.task-item:hover {
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.task-item input[type="checkbox"] {
  margin-right: 10px;
}

.task-item input[type="text"] {
  flex-grow: 1;
  margin-right: 10px;
  padding: 5px;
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
  display: block;
  width: 100%;
  padding: 10px;
  background-color: var(--secondary-color);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.add-btn:hover {
  background-color: #3ed1b0;
}
</style>