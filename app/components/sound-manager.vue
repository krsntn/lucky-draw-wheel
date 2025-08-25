<template>
  <!-- This component doesn't render anything -->
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watchEffect } from "vue";

const props = defineProps({
  isSpinning: Boolean,
  winner: {
    type: String,
    default: null,
  },
  onSpinStart: {
    type: Function,
    default: undefined,
  },
  onSpinEnd: {
    type: Function,
    default: undefined,
  },
});

const spinSoundRef = ref(null);
const winnerSoundRef = ref(null);
const clickSoundRef = ref(null);

let audioUtils = null;

// Create audio context and related methods
const createAudioContext = () => {
  const audioContext = new (window.AudioContext || window.webkitAudioContext)();

  const createSpinSound = () => {
    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();

    oscillator.connect(gainNode);
    gainNode.connect(audioContext.destination);

    oscillator.frequency.setValueAtTime(200, audioContext.currentTime);
    oscillator.frequency.exponentialRampToValueAtTime(
      100,
      audioContext.currentTime + 3,
    );

    gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(
      0.01,
      audioContext.currentTime + 3,
    );

    oscillator.type = "sawtooth";
    oscillator.start();
    oscillator.stop(audioContext.currentTime + 3);

    return oscillator;
  };

  const createWinnerSound = () => {
    const frequencies = [523, 659, 784, 1047]; // C, E, G, C (major chord)
    frequencies.forEach((freq, index) => {
      setTimeout(() => {
        const oscillator = audioContext.createOscillator();
        const gainNode = audioContext.createGain();

        oscillator.connect(gainNode);
        gainNode.connect(audioContext.destination);

        oscillator.frequency.setValueAtTime(freq, audioContext.currentTime);
        gainNode.gain.setValueAtTime(0.2, audioContext.currentTime);
        gainNode.gain.exponentialRampToValueAtTime(
          0.01,
          audioContext.currentTime + 0.5,
        );

        oscillator.type = "sine";
        oscillator.start();
        oscillator.stop(audioContext.currentTime + 0.5);
      }, index * 200);
    });
  };

  const createClickSound = () => {
    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();

    oscillator.connect(gainNode);
    gainNode.connect(audioContext.destination);

    oscillator.frequency.setValueAtTime(800, audioContext.currentTime);
    oscillator.frequency.exponentialRampToValueAtTime(
      400,
      audioContext.currentTime + 0.1,
    );

    gainNode.gain.setValueAtTime(0.1, audioContext.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(
      0.01,
      audioContext.currentTime + 0.1,
    );

    oscillator.type = "square";
    oscillator.start();
    oscillator.stop(audioContext.currentTime + 0.1);
  };

  return { createSpinSound, createWinnerSound, createClickSound, audioContext };
};

// Initialize audio context on first user interaction
const initAudio = () => {
  try {
    audioUtils = createAudioContext();
  } catch (error) {
    console.log("Audio not supported or blocked");
  }
};

// Handle first click event
const handleFirstClick = () => {
  initAudio();
  document.removeEventListener("click", handleFirstClick);
};

onMounted(() => {
  document.addEventListener("click", handleFirstClick);
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleFirstClick);
  if (audioUtils?.audioContext) {
    audioUtils.audioContext.close();
  }
});

// Watch for isSpinning prop and trigger spinning sound
watchEffect(() => {
  if (props.isSpinning) {
    props.onSpinStart?.();
    // Play spinning sound
    try {
      const audio = new Audio(
        "data:audio/wav;base64,UklGRnoGAABXQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQoGAACBhYqFbF1fdJivrJBhNjVgodDbq2EcBj+a2/LDciUFLIHO8tiJNwgZaLvt559NEAxQp+PwtmMcBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+DyvmwhBSuBzvLZiTYIG2m98OScTgwOUarm7blmGgU7k9n1unEiBC13yO/eizEIHWq+8+OWT",
      );
      audio.volume = 0.3;
      audio.play().catch(() => {});
    } catch (error) {
      // Fallback: no sound
    }
  }
});

// Watch for winner prop and trigger winner sound
watchEffect(() => {
  if (props.winner) {
    props.onSpinEnd?.();
    // Play winner sound
    try {
      setTimeout(() => {
        const audio = new Audio(
          "data:audio/wav;base64,UklGRnoGAABXQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQoGAACBhYqFbF1fdJivrJBhNjVgodDbq2EcBj+a2/LDciUFLIHO8tiJNwgZaLvt559NEAxQp+PwtmMcBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+DyvmwhBSuBzvLZiTYIG2m98OScTgwOUarm7blmGgU7k9n1unEiBC13yO/eizEIHWq+8+OWT",
        );
        audio.volume = 0.5;
        audio.play().catch(() => {});
      }, 500);
    } catch (error) {
      // Fallback: no sound
    }
  }
});
</script>
