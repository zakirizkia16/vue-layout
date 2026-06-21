<template>
  <Layout>
    <div class="bg-white rounded-xl shadow-sm p-6">
      <div class="flex items-center gap-2 mb-4">
        <InformationCircleIcon class="w-6 h-6 text-green-600" />
        <h2 class="text-xl font-bold text-gray-800">Halaman About</h2>
      </div>
      <p class="text-gray-600 text-sm">
        Ini adalah halaman About. Aplikasi ini dibuat dengan Vue 3 dan Tailwind CSS.
      </p>
      <div class="mt-4 p-3 bg-green-50 border border-green-200 rounded-lg flex items-center gap-2">
        <AcademicCapIcon class="w-4 h-4 text-green-700" />
        <p class="text-sm text-green-700">Belajar layouting dengan Vue 3</p>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
import { InformationCircleIcon, AcademicCapIcon } from '@heroicons/vue/24/outline'
</script>