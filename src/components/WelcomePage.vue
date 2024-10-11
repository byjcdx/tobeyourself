<script setup lang="ts">
// Welcome page component
</script>

<template>
  <div class="welcome-page">
    <h1>Welcome to tobeyourself</h1>
    <p>Your AI task planning assistant to help you achieve your goals and develop new habits.</p>
    <ul>
      <li><span class="icon">🎯</span> Set clear and achievable goals</li>
      <li><span class="icon">📝</span> Generate detailed plans</li>
      <li><span class="icon">📊</span> Track your progress</li>
      <li><span class="icon">🏆</span> Stay motivated with rewards</li>
    </ul>
  </div>
</template>

<style scoped>
.welcome-page {
  text-align: center;
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: 2.5em;
  margin-bottom: 20px;
}

p {
  font-size: 1.2em;
  margin-bottom: 30px;
}

ul {
  list-style-type: none;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}

li {
  background-color: #f0f0f0;
  padding: 15px;
  border-radius: 8px;
  width: 200px;
  text-align: left;
  transition: transform 0.3s ease;
}

li:hover {
  transform: translateY(-5px);
}

.icon {
  font-size: 1.5em;
  margin-right: 10px;
}
</style>