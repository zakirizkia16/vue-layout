<template>
  <header class="bg-blue-600 text-white px-6 py-3 shadow-lg">
    <div class="container mx-auto flex justify-between items-center">
      <div class="flex items-center gap-2">
        <CubeIcon class="w-6 h-6" />
        <h1 class="text-xl font-semibold">Aplikasi Vue</h1>
      </div>
      <div class="flex items-center gap-2 text-sm">
        <UserIcon class="w-4 h-4" />
        <span>Welcome</span>
      </div>
    </div>
  </header>
</template>

<script setup>
import { CubeIcon, UserIcon } from '@heroicons/vue/24/outline'
</script>