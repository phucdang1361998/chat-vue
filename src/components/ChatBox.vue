<template>
  <div class="chat-container">
    <!-- Nhập thông tin -->
    <div v-if="!chatStarted" class="user-setup">
      <h2>🔐 Bắt đầu cuộc trò chuyện</h2>
      <input v-model="inputSenderId" placeholder="Tên bạn" />
      <input v-model="inputRecipientId" placeholder="Người nhận" />
      <button @click="startChat">Bắt đầu</button>
    </div>

    <!-- Giao diện chat -->
    <div v-else class="chat-box">
      <div class="chat-header">
        <h3>💬 {{ senderId }} ↔ {{ recipientId }}</h3>
      </div>

      <div class="messages" ref="messageContainer">
        <div
          v-for="msg in messages"
          :key="msg.id"
          :class="['message', msg.sender === senderId ? 'sent' : 'received']"
        >
          <div class="bubble">
            {{ msg.content }}
          </div>
        </div>
      </div>

      <form @submit.prevent="sendMessage" class="input-area">
        <input v-model="newMessage" placeholder="Nhập tin nhắn..." />
        <button type="submit">📨</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, nextTick } from 'vue'
import axios from 'axios'
import { io } from 'socket.io-client'

const inputSenderId = ref('')
const inputRecipientId = ref('')
const senderId = ref('')
const recipientId = ref('')
const newMessage = ref('')
const allMessages = ref([])
const chatStarted = ref(false)
const messageContainer = ref(null)

let socket

const messages = computed(() =>
  allMessages.value.sort((a, b) => new Date(a.createdAt) - new Date(b.createdAt))
)

const scrollToBottom = () => {
  nextTick(() => {
    if (messageContainer.value) {
      messageContainer.value.scrollTop = messageContainer.value.scrollHeight
    }
  })
}

const fetchMessages = async () => {
  const param = `?senderId=${senderId.value}&recipientId=${recipientId.value}`
  const res = await axios.get('http://localhost:3000/messages' + param)
  allMessages.value = res.data
  scrollToBottom()
}

const startChat = () => {
  senderId.value = inputSenderId.value.trim()
  recipientId.value = inputRecipientId.value.trim()

  if (!senderId.value || !recipientId.value) {
    alert('Vui lòng điền đầy đủ thông tin!')
    return
  }

  socket = io('http://localhost:3000', {
    query: {
      userId: senderId.value,
    },
    transports: ['websocket'],
  })

  const handleMessage = (msg) => {
    const isRelevant =
      (msg.sender === senderId.value && msg.recipient === recipientId.value) ||
      (msg.sender === recipientId.value && msg.recipient === senderId.value)

    if (isRelevant) {
      allMessages.value.push(msg)
      scrollToBottom()
    }
  }

  socket.on('message_received', handleMessage)
  socket.on('newMessage', handleMessage)

  fetchMessages()
  chatStarted.value = true
}

const sendMessage = () => {
  if (!newMessage.value.trim()) return

  const msg = {
    content: newMessage.value.trim(),
    sender: senderId.value,
    recipient: recipientId.value,
  }
  newMessage.value = ''
  socket.emit('sendMessage', msg)
}
</script>

<style scoped>
.chat-container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 1rem;
  font-family: 'Segoe UI', sans-serif;
  background: #f4f6f8;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.user-setup {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  background: #fff;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: inset 0 0 5px rgba(0, 0, 0, 0.05);
}

.user-setup h2 {
  margin-bottom: 1rem;
  color: #111827;
}

.user-setup input {
  height: 20px;
  padding: 5px;
  background-color: #e5e7eb;
  color: black;
}

.user-setup button {
    background: #3b82f6;
}

.chat-box {
  display: flex;
  flex-direction: column;
  height: 80vh;
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
}

.chat-header {
  padding: 1rem;
  background: #3b82f6;
  color: #fff;
  text-align: center;
  font-weight: bold;
}

.messages {
  flex: 1;
  padding: 1rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  background: #f9fafb;
  scrollbar-width: none;
}

.message {
  display: flex;
  max-width: 70%;
}

.message.sent {
  align-self: flex-end;
  justify-content: flex-end;
}

.message.received {
  align-self: flex-start;
  justify-content: flex-start;
}

.bubble {
  padding: 0.6rem 1rem;
  border-radius: 18px;
  background-color: #e5e7eb;
  color: #111827;
  word-break: break-word;
  line-height: 1.4;
  font-size: 0.95rem;
}

.message.sent .bubble {
  background-color: #3b82f6;
  color: #fff;
}

.input-area {
  display: flex;
  border-top: 1px solid #e5e7eb;
  padding: 0.75rem 1rem;
  background: #fff;
}

.input-area input {
  flex: 1;
  border: none;
  outline: none;
  padding: 0.6rem 1rem;
  border-radius: 20px;
  background: #f1f5f9;
  font-size: 1rem;
  color: black;
}

.input-area button {
  background: #3b82f6;
  color: #fff;
  border: none;
  padding: 0.6rem 1rem;
  margin-left: 0.5rem;
  border-radius: 20px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background 0.2s ease;
}

.input-area button:hover {
  background: #2563eb;
}
</style>
