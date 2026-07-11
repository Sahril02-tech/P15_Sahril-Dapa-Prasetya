<template>
  <Layout>
    <div class="mb-6">
      <h2 class="text-2xl font-semibold text-blue-700">Data Pengguna (API Integration)</h2>
      <p class="text-sm text-gray-500">Data ini diambil secara real-time dari API https://reqres.in</p>
    </div>

    <div v-if="loading" class="flex flex-col items-center justify-center py-12 space-y-4">
      <div class="animate-spin rounded-full h-10 w-10 border-4 border-blue-600 border-t-transparent"></div>
      <p class="text-gray-500 text-sm animate-pulse">Sedang memuat data dari API...</p>
    </div>

    <div v-else-if="users && users.length > 0" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      <div 
        v-for="user in users" 
        :key="user.id" 
        class="bg-white p-6 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center text-center transform transition hover:scale-105 hover:shadow-md duration-200"
      >
        <img 
          :src="user.avatar" 
          :alt="user.first_name" 
          class="w-20 h-20 rounded-full object-cover mb-4 ring-4 ring-blue-50"
        />
        <h3 class="text-lg font-bold text-gray-800">
          {{ user.first_name }} {{ user.last_name }}
        </h3>
        <p class="text-sm text-gray-500 mb-2">{{ user.email }}</p>
        <span class="px-3 py-1 bg-blue-50 text-blue-600 text-xs font-semibold rounded-full">
          ID: #{{ user.id }}
        </span>
      </div>
    </div>

    <div v-else class="text-center py-12 text-gray-500">
      Gagal memuat atau data dari API ReqRes kosong.
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Layout from '../components/Layout.vue'
import axios from 'axios'

const users = ref([])
const loading = ref(true)

const fetchUsersAsli = async () => {
  try {
    loading.value = true
    
    const response = await axios.get('https://jsonplaceholder.typicode.com/users')
    
    users.value = response.data.map(user => ({
      id: user.id,
      first_name: user.name, // Kita pakai properti name bawaan API ini
      last_name: '',
      email: user.email,
      avatar: `https://api.dicebear.com/7.x/pixel-art/svg?seed=${user.username}`
    }))

  } catch (error) {
    console.error('Gagal mengambil data dari API:', error)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchUsersAsli()
})
</script>