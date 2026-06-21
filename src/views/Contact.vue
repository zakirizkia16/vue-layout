<template>
  <Layout>
    <div class="bg-white rounded-xl shadow-sm p-6">
      <div class="flex items-center gap-2 mb-4">
        <EnvelopeIcon class="w-6 h-6 text-yellow-600" />
        <h2 class="text-xl font-bold text-gray-800">Halaman Contact</h2>
      </div>
      <p class="text-gray-600 text-sm">
        Hubungi kami melalui email: contoh@email.com
      </p>
      <div class="mt-4 p-3 bg-yellow-50 border border-yellow-200 rounded-lg flex items-center gap-2">
        <PhoneIcon class="w-4 h-4 text-yellow-700" />
        <p class="text-sm text-yellow-700">Kontak kami untuk informasi lebih lanjut</p>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/layout/Layout.vue'
import { EnvelopeIcon, PhoneIcon } from '@heroicons/vue/24/outline'
</script>