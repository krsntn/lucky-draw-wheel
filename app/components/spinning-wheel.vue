<script setup>
import { useContestants } from "~/composable/contestants";
import { useWinner } from "~/composable/winner";

const wheelCanvas = ref(null);
const isSpinning = ref(false);
const fullScreenLabel = ref("Full Screen Mode");

const contestants = useContestants();
const segments = computed(() => contestants.value);

const isDark = computed(() =>
  document.documentElement.classList.contains("dark"),
);

const colors = [
  "#D50E25", // red
  "#3369E8", // blue
  "#009924", // green
  "#EEB210", // yellow-orange
  "#8E44AD", // purple
  "#00C2D1", // cyan / teal
  "#FF6F00", // deep orange
  "#2E2E2E", // dark gray / charcoal for neutral contrast
];

let rotation = 0;
let ctx;

function drawWheel() {
  const canvas = wheelCanvas.value;
  if (!canvas) return;

  const wheelWidth = canvas.width - 10;
  const wheelHeight = canvas.height - 10;
  const radius = wheelWidth / 2;
  const anglePerSegment = (2 * Math.PI) / segments.value.length;

  ctx = canvas.getContext("2d");
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Draw white padding circle (background behind wheel)
  ctx.beginPath();
  ctx.arc(radius, radius, radius, 0, 2 * Math.PI);
  ctx.fillStyle = isDark.value ? "#fff" : "oklch(37.2% 0.044 257.287)";
  ctx.fill();

  segments.value.forEach((segment, i) => {
    const angleStart = i * anglePerSegment + rotation;
    const angleEnd = angleStart + anglePerSegment;

    // Segment slice
    ctx.beginPath();
    ctx.moveTo(radius, radius);
    ctx.arc(radius, radius, radius - 8, angleStart, angleEnd);
    ctx.fillStyle =
      segments.value.length > 1 &&
      i % colors.length === 0 &&
      i === segments.value.length - 1
        ? colors[(i - 2) % colors.length]
        : colors[i % colors.length];
    ctx.fill();

    // Text
    ctx.save();
    ctx.translate(radius, radius);
    ctx.rotate(angleStart + anglePerSegment / 2);
    ctx.textBaseline = "middle";
    ctx.textAlign = "right";
    ctx.fillStyle = "#fff";
    ctx.font = `bold ${wheelWidth / 6}% sans-serif`;
    ctx.fillText(segment, radius - 13, 0);
    ctx.restore();
  });

  // Draw center circle
  ctx.beginPath();
  ctx.textBaseline = "middle";
  ctx.textAlign = "center";
  ctx.font = `${wheelWidth / 1.2}% sans-serif`;
  ctx.fillText("🎁", radius, radius + 4);

  // Draw pointer triangle on the right side of the wheel
  ctx.save();
  ctx.shadowColor = "rgba(0, 0, 0, 0.5)";
  ctx.shadowBlur = 6;
  ctx.shadowOffsetX = 2;
  ctx.shadowOffsetY = 2;

  ctx.beginPath();
  ctx.moveTo(wheelWidth - wheelWidth / 10, wheelHeight / 2); // Tip of the triangle
  ctx.lineTo(canvas.width, wheelHeight / 2 - wheelHeight / 36); // Top corner
  ctx.lineTo(canvas.width, wheelHeight / 2 + wheelHeight / 36); // Bottom corner
  ctx.closePath();

  ctx.fillStyle = isDark.value ? "#fff" : "oklch(44.4% 0.177 26.899";
  ctx.fill();

  ctx.restore();
}

function spinWheel() {
  if (isSpinning.value) return;
  isSpinning.value = true;

  const duration = 7000;
  const finalRotation = Math.random() * 360 + 360 * 5;
  const start = performance.now();

  function animate(now) {
    const elapsed = now - start;
    const t = Math.min(elapsed / duration, 1);

    // Ease-out rotation
    const eased = 1 - Math.pow(1 - t, 3);
    rotation = (finalRotation * eased * Math.PI) / 180;

    drawWheel();

    if (t < 1) {
      requestAnimationFrame(animate);
    } else {
      isSpinning.value = false;
      const angle = rotation % (2 * Math.PI);
      const segmentIndex =
        Math.floor(
          segments.value.length -
            (angle / (2 * Math.PI)) * segments.value.length,
        ) % segments.value.length;
      const winner = useWinner();
      winner.value = segments.value[segmentIndex];
    }
  }

  requestAnimationFrame(animate);
}

watch(segments, () => {
  drawWheel();
});

const updateCanvasSize = () => {
  const canvas = document.querySelector("canvas");
  if (canvas) {
    const maxWidth = document.body.offsetHeight - 300;
    const width = Math.min(maxWidth, canvas.offsetWidth);
    wheelCanvas.value.width = width;
    wheelCanvas.value.height = width;
  }
  drawWheel();
};

const handleFullScreenChange = () => {
  if (document.fullscreenElement) {
    fullScreenLabel.value = "Exit Full Screen Mode";
  } else {
    fullScreenLabel.value = "Full Screen Mode";
  }
};

onMounted(() => {
  updateCanvasSize();
  window.addEventListener("resize", updateCanvasSize);
  window.addEventListener("fullscreenchange", handleFullScreenChange);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", updateCanvasSize);
  window.removeEventListener("fullscreenchange", handleFullScreenChange);
});

const fullScreen = () => {
  const element = document.documentElement;
  if (document.fullscreenElement) {
    return document.exitFullscreen();
  }

  if (element.requestFullscreen) {
    element.requestFullscreen();
  } else if (element.mozRequestFullScreen) {
    // Firefox
    element.mozRequestFullScreen();
  } else if (element.webkitRequestFullscreen) {
    // Chrome, Safari and Opera
    element.webkitRequestFullscreen();
  } else if (element.msRequestFullscreen) {
    // IE/Edge
    element.msRequestFullscreen();
  }
};
</script>

<template>
  <div id="spinning-wheel" class="flex flex-col items-center gap-4 p-2">
    <canvas ref="wheelCanvas" :style="{ width: '100%' }" />
    <UButton
      :label="isSpinning ? 'Spinning...' : 'Spin the Wheel'"
      :disabled="isSpinning || contestants.length === 0"
      color="primary"
      class="text-xl px-6 py-2"
      @click="spinWheel"
    />
    <UButton
      :label="fullScreenLabel"
      color="primary"
      variant="link"
      class="text-xs"
      @click="fullScreen"
    />
  </div>
</template>
