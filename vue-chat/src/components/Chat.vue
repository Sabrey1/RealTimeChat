<template>
  <div class="chat-container">
    <div>
      <h3>Current User: {{ username || 'None' }}</h3>
      <button @click="switchUser('user1')">User 1</button>
      <button @click="switchUser('user2')">User 2</button>
    </div>

    <div class="messages">
      <div v-for="(msg, index) in messages" :key="index">
        <strong>{{ msg.user }}:</strong> {{ msg.text }}
      </div>
    </div>

    <input
      v-model="newMessage"
      @keyup.enter="sendMessage"
      placeholder="Type a message..."
      :disabled="!username"
    />
    <button @click="sendMessage" :disabled="!username">Send</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';

const username = ref('');
const messages = ref([]);
const newMessage = ref('');
let ws = null;

onMounted(() => {
  // initialize websocket
  ws = new WebSocket('ws://localhost:8080');

  ws.onopen = () => console.log('Connected to WebSocket server');

  ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    messages.value.push(data);
  };

  ws.onclose = () => console.log('Disconnected from server');
});

onBeforeUnmount(() => {
  if (ws) ws.close();
});

function switchUser(user) {
  username.value = user;
}

function sendMessage() {
  if (!username.value || newMessage.value.trim() === '') return;

  ws.send(JSON.stringify({ user: username.value, text: newMessage.value }));
  newMessage.value = '';
}
</script>

<style scoped>
.chat-container {
  display: flex;
  flex-direction: column;
  height: 400px;
  width: 350px;
  border: 1px solid #ccc;
  padding: 10px;
}

.messages {
  flex: 1;
  overflow-y: auto;
  margin: 10px 0;
  border: 1px solid #eee;
  padding: 5px;
}

input {
  padding: 5px;
  margin-bottom: 5px;
  width: 100%;
}

button {
  padding: 5px;
  margin-right: 5px;
}
</style>
