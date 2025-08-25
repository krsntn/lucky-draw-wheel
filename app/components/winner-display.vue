<script setup lang="ts">
import { useContestants } from "~/composable/contestants";
import { useWinner } from "~/composable/winner";

const confetti = ref();
const displayWinnerName = ref<string | null>();

const winner = useWinner();
const contestants = useContestants();

const isModalOpen = computed({
  get: () => !!winner.value,
  set: (open: boolean) => {
    if (!open) winner.value = "";
  },
});

watch(winner, (newWinner) => {
  if (newWinner) {
    displayWinnerName.value = newWinner;
    confetti.value.fire();
  }
});
</script>

<template>
  <UModal v-model:open="isModalOpen" :dismissible="false" title="Winner">
    <template #body>
      <div class="font-bold text-center text-3xl">
        🎉 <span class="px-4">{{ displayWinnerName }}</span> 🎉
      </div>
    </template>

    <template #footer>
      <div class="w-full flex justify-end items-center gap-2">
        <UButton
          label="Remove"
          variant="link"
          color="neutral"
          @click="
            contestants = contestants.filter((c) => c !== winner);
            winner = '';
          "
        />
        <UButton label="Close" color="primary" @click="winner = ''" />
      </div>
    </template>
  </UModal>
  <ConfettiWrapper
    ref="confetti"
    class="fixed top-0 right-0 w-screen h-screen pointer-events-none"
    :manualstart="true"
    :options="{
      shapes: ['square', 'circle', 'star'],
      particleCount: 400,
      spread: 200,
    }"
  />
</template>
