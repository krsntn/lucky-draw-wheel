<script setup lang="ts">
import { useContestants } from "~/composable/contestants";

const props = defineProps<{
  index: number;
  name: string;
}>();

const contestants = useContestants();

const isEditing = ref(false);
const inputName = ref<string | null>(props.name);
const error = ref<string | null>(null);

const startEditing = (index: number) => {
  if (contestants.value[index] !== undefined) {
    isEditing.value = true;
    error.value = null;
  }
};

const saveEdit = () => {
  if (inputName.value === null) {
    return;
  }

  if (inputName.value.trim() === props.name) {
    isEditing.value = false;
    error.value = null;
    return;
  }

  const trimmedName = inputName.value.trim();
  if (!trimmedName) {
    error.value = "Name cannot be empty";
    return;
  }

  if (contestants.value.includes(trimmedName)) {
    error.value = "This name is already in the list";
    return;
  }

  const nameList = [...contestants.value];
  nameList[props.index] = trimmedName;
  contestants.value = nameList;
  isEditing.value = false;
  error.value = null;
};

const cancelEdit = () => {
  inputName.value = props.name;
  isEditing.value = false;
  error.value = null;
};

const deleteName = (index: number) => {
  contestants.value = contestants.value.filter((_, i) => i !== index);
  error.value = null;
};

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === "Enter") {
    e.preventDefault();
    saveEdit();
  }
};
</script>

<template>
  <div class="w-full flex flex-col">
    <div class="flex-1 flex items-center gap-2">
      <UInput
        v-model="inputName"
        :error="error"
        :ui="{ root: 'flex-1', base: 'flex-1 disabled:ring-0' }"
        :disabled="!isEditing"
        @keydown="handleKeydown"
      />

      <UButton
        v-if="!isEditing"
        color="neutral"
        variant="ghost"
        @click="startEditing(props.index)"
      >
        <UIcon name="i-lucide-pencil" class="w-4 h-4" />
      </UButton>

      <UButton
        v-if="!isEditing"
        color="neutral"
        variant="ghost"
        @click="deleteName(props.index)"
      >
        <UIcon name="i-lucide-trash-2" class="w-4 h-4" />
      </UButton>

      <UButton v-if="isEditing" color="success" @click="saveEdit()">
        <UIcon name="i-lucide-check" class="w-4 h-4" />
      </UButton>

      <UButton v-if="isEditing" color="error" @click="cancelEdit()">
        <UIcon name="i-lucide-x" class="w-4 h-4" />
      </UButton>
    </div>
    <div v-if="error" class="pl-2 text-sm text-error">{{ error }}</div>
  </div>
</template>
