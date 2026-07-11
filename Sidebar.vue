<template>
  <aside class="bg-gray-100 w-60 min-h-screen p-6 shadow">
    <nav class="flex flex-col space-y-4">
      <RouterLink to="/" class="block text-gray-700 hover:text-blue-600 font-medium">Home</RouterLink>
      <RouterLink to="/about" class="block text-gray-700 hover:text-blue-600 font-medium">About</RouterLink>
      <RouterLink to="/contact" class="block text-gray-700 hover:text-blue-600 font-medium">Contact</RouterLink>
      <RouterLink to="/profile" class="block text-gray-700 hover:text-blue-600 font-medium">Profile</RouterLink>
      
      <RouterLink to="/users" class="block text-gray-700 hover:text-blue-600 font-medium">API Users</RouterLink>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>