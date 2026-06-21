<template>
  <Layout>
    <div class="bg-white rounded-xl shadow-sm p-6">
      <div class="flex items-center gap-2 mb-4">
        <HomeIcon class="w-6 h-6 text-blue-600" />
        <h2 class="text-xl font-bold text-gray-800">Halaman Home</h2>
      </div>
      <p class="text-gray-600 text-sm">
        Selamat datang di aplikasi Vue 3 dengan Tailwind CSS!
        Ini adalah halaman utama.
      </p>
      <div class="mt-4 p-3 bg-blue-50 border border-blue-200 rounded-lg flex items-center gap-2">
        <SparklesIcon class="w-4 h-4 text-blue-700" />
        <p class="text-sm text-blue-700">Konten ini berada di dalam slot Layout</p>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
import { HomeIcon, SparklesIcon } from '@heroicons/vue/24/outline'
</script>