<script setup>
import { ref } from "vue";
const props = defineProps({
  game: Object,
});
</script>

<template>
  <div
    class="bg-white border-2 border-gray-300 flex-1 h-16 flex justify-between items-center text-sm font-bold text-[#333] px-2 uppercase tracking-wider mt-1 rounded-full"
  >
    <span class="font-bold">Started</span>
    <span class="font-bold">{{ game.win_lines }} መስመር</span>
  </div>
  <div
    class="mt-4 p-2 text-white border rounded-xl shadow-md h-[200px] flex justify-center items-center text-center text-sm tracking-wider"
  >
    Please wait for this game to be completed.
  </div>
</template>
