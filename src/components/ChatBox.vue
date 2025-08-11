<template>
  <div class="flex h-screen w-full bg-gray-100 font-sans">
    <!-- Sidebar -->
    <div v-if="chatStarted" class="w-1/4 bg-white border-r border-gray-300 p-4">
      <h2 class="text-xl font-bold text-blue-600 mb-4">🧑‍🤝‍🧑 Danh sách bạn bè</h2>
      <div class="flex flex-col gap-2">
          <div class="text-gray-700" v-for="(user,index) in listUser" :key="index">
            <div class="flex gap-2 items-center">
              <div class="w-3 h-3 bg-green-500 rounded-4xl"></div>
              <button @click="fetchMessages(user)" class="cursor-pointer font-bold">{{ user }}</button>
            </div>
          </div>
          <div>
            Thêm người nhắn
          </div>
      </div>
    </div>

    <!-- Start Chat Form -->
    <div v-if="!chatStarted" class="m-auto w-full max-w-md p-8 bg-white shadow-lg rounded-xl flex flex-col items-center space-y-4">
      <h2 class="text-2xl font-bold text-blue-600">🔐 Service Chat</h2>
      <input v-model="inputSenderId" placeholder="Nhập tên bạn" class="border-2 p-2 border-gray-300" />
      <!-- <input v-model="inputRecipientId" placeholder="Người nhận" class="input-field" /> -->
      <button @click="startChat" class="w-full bg-blue-600 text-white py-2 rounded-md font-semibold hover:bg-blue-700 transition">
        Bắt đầu
      </button>
    </div>

    <!-- Chat Box -->
    <div v-else class="flex flex-col flex-1 h-screen">
      <!-- Header -->
      <div class="bg-blue-600 text-white py-4 px-6 text-lg font-semibold">
        💬 {{ senderId }} ↔ {{ recipientId }}
      </div>

      <!-- Messages -->
      <div ref="messageContainer" class="flex flex-col flex-1 overflow-y-auto p-4 space-y-2 bg-gray-200">
        <div
          v-for="msg in messages"
          :key="msg.id"
          :class="[
            'max-w-xs p-2 rounded-lg',
            msg.sender === senderId ? 'bg-blue-500 text-white justify-end self-end' : 'bg-white text-gray-800 justify-start self-start',
          ]"
          class="whitespace-pre-line"
        >
          {{ msg.content }}
        </div>
      </div>

      <!-- Message Input -->
      <div class="bg-white border-t border-gray-300 p-4">
        <form @submit.prevent="sendMessage" class="flex gap-2">
          <input
            v-model="newMessage"
            placeholder="Nhập tin nhắn..."
            class="flex-1 border border-gray-300 rounded-md px-4 py-2 focus:outline-none focus:ring focus:border-blue-400"
          />
          <button
            type="submit"
            class="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 transition"
          >
            Gửi
          </button>
        </form>
      </div>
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
const listUser = ref([])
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

const fetchMessages = async (user) => {
  recipientId.value = user
  const param = `?senderId=${senderId.value}&recipientId=${user}`
  const res = await axios.get('http://localhost:3000/messages' + param)
  allMessages.value = res.data
  scrollToBottom()
}

const getListUser = async () => {
  const res = await axios.get(`http://localhost:3000/messages/conversations/${senderId.value}`,{
      headers: {
        Authorization: `Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiIiLCJpYXQiOjE3NTQ4OTgwMDAsImV4cCI6MTc1NDk4NDQwMCwibmFtZSI6InBodWMgZGFuZyIsInVzZXJuYW1lIjoiaXRwZGEiLCJqdGkiOjI0MDB9.vhbXNNJhfq6doTWJFhW19j2HoeldUGEC1QROZm-sSo8`
      }
  })
  listUser.value = res.data
  scrollToBottom()
}

const startChat = () => {
  senderId.value = inputSenderId.value.trim()
  recipientId.value = inputRecipientId.value.trim()

  if (!senderId.value) {
    alert('Vui lòng điền đầy đủ thông tin!')
    return
  }

  socket = io('http://localhost:3000', {
    query: {
      userId: senderId.value,
    },
    transports: ['websocket'],
  })

  // const handleMessage = (msg) => {
  //   const isRelevant =
  //     (msg.sender === senderId.value && msg.recipient === recipientId.value) ||
  //     (msg.sender === recipientId.value && msg.recipient === senderId.value)

  //   if (isRelevant) {
  //     allMessages.value.push(msg)
  //     scrollToBottom()
  //   }
  // }

  // socket.on('message_received', handleMessage)
  // socket.on('newMessage', handleMessage)

  // fetchMessages()
  getListUser()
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
