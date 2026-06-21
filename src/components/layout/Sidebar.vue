<template>
  <aside class="bg-gray-100 w-full md:w-64 min-h-screen p-4 shadow-lg">
    <nav>
      <ul class="space-y-1">
        <li>
          <RouterLink 
            to="/" 
            class="flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-blue-500 hover:text-white transition-all duration-200 text-gray-700"
            active-class="!bg-blue-500 !text-white shadow-md"
          >
            <HomeIcon class="w-5 h-5 flex-shrink-0" />
            <span class="text-sm font-medium">Home</span>
          </RouterLink>
        </li>
        <li>
          <RouterLink 
            to="/about" 
            class="flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-blue-500 hover:text-white transition-all duration-200 text-gray-700"
            active-class="!bg-blue-500 !text-white shadow-md"
          >
            <InformationCircleIcon class="w-5 h-5 flex-shrink-0" />
            <span class="text-sm font-medium">About</span>
          </RouterLink>
        </li>
        <li>
          <RouterLink 
            to="/contact" 
            class="flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-blue-500 hover:text-white transition-all duration-200 text-gray-700"
            active-class="!bg-blue-500 !text-white shadow-md"
          >
            <EnvelopeIcon class="w-5 h-5 flex-shrink-0" />
            <span class="text-sm font-medium">Contact</span>
          </RouterLink>
        </li>
      </ul>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
import { 
  HomeIcon, 
  InformationCircleIcon, 
  EnvelopeIcon 
} from '@heroicons/vue/24/outline'
</script>