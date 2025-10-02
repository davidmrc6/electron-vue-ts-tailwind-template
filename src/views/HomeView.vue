<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

function increaseCount() {
  count.value += 1
}
</script>

<template>
  <main>
    <div class="flex flex-col items-center justify-center text-center w-full h-auto mx-auto mt-8">
      <p class="text-4xl">Welcome!</p>
      <p class="text-lg">This is a simple template for Electron + Vue + Typescript + Tailwind3</p>

      <p class="mt-4 text-lg font-bold">Current count: {{ count }}</p>
      <button
        class="mt-2 text-lg px-6 py-3 border border-gray-400 bg-gray-100 rounded-xl"
        @click="increaseCount"
      >
        Increase count
      </button>
    </div>
  </main>
</template>
