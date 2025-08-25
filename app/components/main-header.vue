<script setup>
import { motion } from "motion-v";

const flagColors = ["#B41701", "#E1E0E0"];
const flagCount = ref(0);
const headerRef = ref(null);

const calculateFlagCount = () => {
  const width = headerRef.value.offsetWidth;
  flagCount.value = Math.floor(width / 42);
};

onMounted(() => {
  calculateFlagCount();
  window.addEventListener("resize", calculateFlagCount);
});

onUnmounted(() => {
  window.removeEventListener("resize", calculateFlagCount);
});
</script>

<template>
  <div ref="headerRef" class="flex flex-col justify-center items-center py-8">
    <h1 class="text-2xl sm:text-5xl md:text-6xl font-bold mb-2">
      🎪 Lucky Draw Wheel 🎪
    </h1>
    <div class="text-xs sm:text-sm text-center">
      Add names, spin the wheel, and celebrate the winner!
    </div>
    <div class="flex justify-center space-x-3 my-4">
      <motion.div
        v-for="i in flagCount"
        :key="i"
        class="carnival-flag mb-2"
        :style="{ borderTopColor: flagColors[i % flagColors.length] }"
        :initial="{ y: 0 }"
        :animate="{ y: 20 }"
        :transition="{
          duration: 2,
          repeat: Infinity,
          repeatType: 'reverse',
          delay: (i - 1) * 0.1,
        }"
      />
    </div>
  </div>
</template>

<style scoped>
.carnival-flag {
  width: 0;
  height: 0;
  border-left: 12px solid transparent;
  border-right: 12px solid transparent;
  border-top: 28px solid;
}
</style>
