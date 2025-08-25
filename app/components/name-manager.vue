<script setup>
import { useContestants } from "~/composable/contestants";

const inputNames = ref("");
const error = ref(null);

const contestants = useContestants();

const addNames = () => {
  const newNames = inputNames.value
    .split(/[,\n]/)
    .map((name) => name.trim())
    .filter((name) => name && !contestants.value.includes(name));

  if (newNames.length === 0) {
    error.value = "Please enter at least one name";
    return;
  }

  if (contestants.value.length + newNames.length > 100) {
    error.value = `Cannot add ${newNames.length} names. Maximum 100 contestants allowed.`;
    return;
  }

  contestants.value = Array.from(new Set([...contestants.value, ...newNames]));
  inputNames.value = "";
  error.value = null;
};

const clearNames = () => {
  contestants.value = [];
  error.value = null;
};
</script>

<template>
  <UCard class="backdrop-blur-sm shadow-xl flex-1">
    <template #header>
      <div class="font-bold text-2xl text-foreground flex items-center gap-2">
        <UIcon name="i-lucide-crown" class="w-6 h-6 text-primary" />
        Contestants ({{ contestants.length }}/100)
      </div>
    </template>

    <div class="flex flex-col gap-2">
      <UTextarea
        v-model="inputNames"
        placeholder="Enter name or multiple names separated by commas or new line..."
        :rows="3"
      />
      <div class="flex items-center gap-2">
        <UButton
          class="justify-center flex-1"
          label="Add Names"
          @click="addNames"
        />
        <UButton
          class="justify-center"
          label="Clear Names"
          variant="link"
          @click="clearNames"
        />
      </div>
    </div>

    <div v-if="error" class="text-error mt-2">{{ error }}</div>
    <div v-if="contestants.length > 0" class="space-y-2 mt-2">
      <div
        v-for="(name, index) in contestants"
        :key="name"
        class="flex items-center gap-2"
      >
        <NameField :index="index" :name="name" />
      </div>
    </div>
  </UCard>
</template>
