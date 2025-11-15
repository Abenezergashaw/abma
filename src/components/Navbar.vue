<script setup>
defineProps({
  wallet: Number,
  game: Object,
  stake: Number,
});
</script>

<template>
  <div class="flex justify-between items-center gap-1">
    <div
      class="text-[#333] rounded-lg border-2 border-gray-300 flex-1 h-12 flex justify-center items-center text-lg font-extrabold bg-[#ededed]"
    >
      {{ game?.count || 0 }}
    </div>
    <div
      class="text-[#333] rounded-lg border-2 border-gray-300 flex-1 h-12 flex flex-col justify-center items-center text-sm font-bold bg-[#ededed]"
    >
      <span class="font-bold">Wallet</span>
      <span>{{ wallet }}</span>
    </div>
    <div
      class="text-[#333] rounded-lg border-2 border-gray-300 flex-1 h-12 flex flex-col justify-center items-center text-sm bg-[#ededed]"
    >
      <span class="font-bold">Stake</span>
      <span>{{ stake }}</span>
    </div>
  </div>
</template>
