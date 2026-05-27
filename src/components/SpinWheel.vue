<template>
  <div ref="container" class="spin-container">
    <div class="rim-lights" aria-hidden="true">
      <span v-for="i in 28" :key="i" :style="{ '--i': i - 1 }"></span>
    </div>
    <div class="pointer" aria-hidden="true"></div>
    <div
      class="icon"
      @click="spin"
      @keyup.enter="spin"
      @keyup.space="spin"
      v-tooltip.bottom="{
        value: `↻ Spin!`,
        class: 'text-xl',
        escape: true
      }"
      aria-label="Girar ruleta"
      role="button"
      tabindex="0"
    ></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch } from 'vue';
import random from 'random';
import { Wheel, type ItemProps, type WheelProps } from 'spin-wheel';
import { useDialog } from 'primevue/usedialog';
import { TickSound } from '@/services/SettingService';
import { Items } from '@/services/ItemService';
import CongratulationDialog from '@/components/CongratulationDialog.vue';

const segmentStyles = [
  { backgroundColor: '#007e80', labelColor: '#ffffff' },
  { backgroundColor: '#f4f5f2', labelColor: '#071529' },
  { backgroundColor: '#ffffff', labelColor: '#071529' },
  { backgroundColor: '#071529', labelColor: '#ffffff' },
  { backgroundColor: '#008b8b', labelColor: '#ffffff' },
  { backgroundColor: '#071529', labelColor: '#ffffff' },
  { backgroundColor: '#f4f5f2', labelColor: '#071529' },
  { backgroundColor: '#071529', labelColor: '#ffffff' }
];

const properties: WheelProps = {
  // debug: import.meta.env.DEV,
  isInteractive: false,
  radius: 0.95,
  rotationResistance: 0,
  itemLabelRadius: 0.64,
  itemLabelRadiusMax: 0.18,
  itemLabelRotation: 180,
  itemLabelAlign: 'center',
  itemLabelColors: ['#fff'],
  itemLabelBaselineOffset: -0.08,
  // Should also change app.scss
  itemLabelFont:
    '"Montserrat", "Arial Black", "Suez One", "Mochiy Pop P One", "Jua", "Unbounded", "Mitr", "Noto Color Emoji"',
  itemLabelFontSizeMax: 46,
  itemBackgroundColors: [
    '#007e80',
    '#f4f5f2',
    '#ffffff',
    '#071529',
    '#008b8b',
    '#071529',
    '#f4f5f2',
    '#071529'
  ],
  rotationSpeedMax: 2000,
  borderColor: '#1b2a38',
  borderWidth: 18,
  lineWidth: 2,
  lineColor: '#172536',
  items: []
};

const container = ref();

let spinCount = 0;
let wheel: Wheel | undefined = undefined;

const buildWheelItems = (items: ItemProps[] = []) =>
  items.map((item, index) => {
    const style = segmentStyles[index % segmentStyles.length];
    const label = (item.label ?? '').toUpperCase().replace('SIGA PARTICIPANDO', 'SIGA\nPARTICIPANDO');

    return {
      ...item,
      backgroundColor: style.backgroundColor,
      image: null,
      label,
      labelColor: style.labelColor
    };
  });

const stopAndClearSound = () => {
  if (!wheel) return;

  wheel.onCurrentIndexChange = () => {};
  wheel.stop();
};

const playSound = () => {
  if (!TickSound.value) return;

  var src = TickSound.value.value.startsWith('data:')
    ? TickSound.value.value
    : `/sound/${TickSound.value.value}`;
  const audio = new Audio(src);
  audio.volume = 0.3;
  audio.play();
};

const spin = () => {
  if (!wheel) return;

  wheel.onCurrentIndexChange = () => {
    if (!wheel) return;

    playSound();

    // Change rotation resistance based on current speed.
    // Provide a more entertaining performance.
    switch (true) {
      case wheel.rotationSpeed < 30:
        wheel.rotationResistance = -10;
        break;
      case wheel.rotationSpeed < 100:
        wheel.rotationResistance = -30;
        break;
      case wheel.rotationSpeed < 400:
        wheel.rotationResistance = -100;
        break;
    }
  };

  wheel.rotationResistance = -400;
  wheel.spin(wheel.rotationSpeed + random.int(1000, 1600));
};

const dialog = useDialog();
const openCongratulationDialog = ($event: {
  type: 'rest';
  currentIndex: number;
  rotation: number;
}) => {
  dialog.open(CongratulationDialog, {
    props: {
      modal: true,
      showHeader: false,
      style: 'border: 0',
      contentStyle: 'border: 0; backgroundColor: transparent',
      dismissableMask: true
    },
    data: {
      item: Items.value![$event.currentIndex]
    }
  });
};

onMounted(() => {
  watch(Items, (newValue) => {
    wheel!.items = buildWheelItems(newValue || []);
  });

  wheel = new Wheel(container.value, {
    ...properties,
    items: buildWheelItems(Items.value || [])
  });

  wheel.onRest = ($event) => {
    stopAndClearSound();
    openCongratulationDialog($event);
  };

  wheel.onSpin = () => {
    gtag('event', 'spin');
    gtag('event', 'spin_count', {
      count: ++spinCount
    });
  };

  wheel.resize();
});
</script>

<style lang="scss" scoped>
@import 'primeflex/core/_variables.scss';

.spin-container {
  --light-count: 28;
  aspect-ratio: 1/1;
  overflow: visible;
  width: min(92vw, 940px);
  height: min(92vw, 940px);

  margin-top: 6.25rem;
  margin-bottom: 0;
  position: relative;
  filter: drop-shadow(0 34px 42px rgba(0, 0, 0, 0.42));

  &::before {
    background:
      radial-gradient(circle at 50% 50%, transparent 92%, rgba(12, 205, 204, 0.95) 92.3%, rgba(3, 104, 116, 0.98) 94.3%, transparent 94.9%),
      radial-gradient(circle at 50% 50%, transparent 86%, rgba(255, 255, 255, 0.18) 86.2%, transparent 87%),
      radial-gradient(circle at 50% 50%, #263444 0%, #101b28 83%, #050c17 91%, #1f2b38 96%, #07111d 100%);
    border-radius: 50%;
    box-shadow:
      inset 0 0 0 4px rgba(255, 255, 255, 0.08),
      inset 0 0 24px rgba(255, 255, 255, 0.1),
      0 0 0 1px rgba(255, 255, 255, 0.2),
      0 36px 90px rgba(0, 0, 0, 0.58);
    content: '';
    inset: -22px;
    position: absolute;
    z-index: -2;
  }

  &::after {
    background:
      radial-gradient(circle at 50% 50%, transparent 95%, rgba(255, 255, 255, 0.2) 95.4%, transparent 96.2%),
      radial-gradient(circle at 50% 50%, #172331 0%, #07111d 100%);
    border-radius: 50%;
    content: '';
    inset: -4px;
    position: absolute;
    z-index: -1;
  }

  :deep(canvas) {
    height: 100% !important;
    inset: 0;
    position: absolute;
    width: 100% !important;
    z-index: 1;
  }
}

.rim-lights {
  border-radius: 50%;
  inset: 0;
  pointer-events: none;
  position: absolute;
  z-index: 2;

  span {
    animation: rimPulse 1.4s ease-in-out infinite;
    animation-delay: calc(var(--i) * -0.07s);
    background:
      radial-gradient(circle at 42% 34%, #ffffff 0 10%, #d9ffff 14%, #2df5ff 42%, #008b8b 70%, transparent 72%);
    border-radius: 50%;
    box-shadow:
      0 0 12px rgba(45, 245, 255, 0.88),
      0 0 26px rgba(0, 139, 139, 0.72);
    height: clamp(13px, 1.8vw, 22px);
    left: 50%;
    opacity: 0.78;
    position: absolute;
    top: 50%;
    transform:
      rotate(calc(360deg / var(--light-count) * var(--i)))
      translateY(calc((min(92vw, 940px) / -2) + 34px))
      translate(-50%, -50%);
    width: clamp(13px, 1.8vw, 22px);
  }
}

.pointer {
  background: #ffffff;
  background:
    radial-gradient(circle at 50% 23%, #263646 0 18%, #fff2c8 19% 29%, #07111d 30% 38%, transparent 39%),
    linear-gradient(108deg, rgba(255, 255, 255, 0.58), transparent 28%),
    linear-gradient(180deg, #fff4bf 0%, #f2b248 35%, #c8751b 70%, #7d3b0d 100%);
  border-radius: 58% 58% 46% 46%;
  box-shadow:
    inset 12px 8px 18px rgba(255, 255, 255, 0.34),
    inset -16px -10px 22px rgba(85, 35, 0, 0.34),
    0 18px 28px rgba(0, 0, 0, 0.42);
  clip-path: polygon(50% 100%, 12% 46%, 12% 18%, 26% 4%, 50% 0, 74% 4%, 88% 18%, 88% 46%);
  height: clamp(132px, 15vw, 178px);
  left: 50%;
  position: absolute;
  top: clamp(-124px, -10.5vw, -88px);
  transform: translateX(-50%);
  width: clamp(92px, 10.5vw, 124px);
  z-index: 5;

  &::after {
    background:
      linear-gradient(100deg, rgba(255, 255, 255, 0.5), transparent 42%),
      linear-gradient(180deg, #ffd77d 0%, #d88b24 74%, #8c420d 100%);
    clip-path: polygon(50% 100%, 18% 0, 82% 0);
    content: '';
    height: 55%;
    left: 10px;
    position: absolute;
    top: 43%;
    width: calc(100% - 20px);
  }
}

@keyframes rimPulse {
  0%,
  100% {
    filter: brightness(0.72);
    opacity: 0.45;
    transform:
      rotate(calc(360deg / var(--light-count) * var(--i)))
      translateY(calc((min(92vw, 940px) / -2) + 34px))
      translate(-50%, -50%)
      scale(0.82);
  }

  45% {
    filter: brightness(1.75);
    opacity: 1;
    transform:
      rotate(calc(360deg / var(--light-count) * var(--i)))
      translateY(calc((min(92vw, 940px) / -2) + 34px))
      translate(-50%, -50%)
      scale(1.12);
  }
}

.button-container {
  margin-top: -5.5rem;

  button {
    z-index: 2;
    position: relative;

    $background-color: #0c0f1d;
    background: $background-color;

    &:hover {
      filter: brightness(1.3);
    }
  }
}

.icon {
  $icon-size: clamp(112px, 14.5vw, 154px);
  align-items: center;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.24), transparent 30%),
    radial-gradient(circle at 50% 45%, #0c1a28 0%, #07111d 67%, #101b28 100%);
  border: 5px solid rgba(255, 255, 255, 0.72);
  box-shadow:
    inset 0 0 0 4px rgba(0, 0, 0, 0.42),
    inset 0 18px 28px rgba(255, 255, 255, 0.07),
    0 13px 28px rgba(0, 0, 0, 0.45);
  color: white;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  font-family: var(--font-family);
  font-size: clamp(1.9rem, 4.2vw, 3.15rem);
  font-weight: 900;
  justify-content: center;
  line-height: 0.95;
  text-shadow: 0 6px 18px rgba(0, 0, 0, 0.5);

  width: $icon-size;
  height: $icon-size;
  border-radius: 50%;

  position: absolute;
  top: calc(calc(50%) - calc($icon-size / 2));
  left: calc(calc(50%) - calc($icon-size / 2));
  z-index: 3;

  &:hover {
    filter: brightness(1.13);
    transform: translateY(-1px);
  }

  &::before {
    color: #ffffff;
    content: 'GIRAR';
    display: block;
    font-size: clamp(1.45rem, 3.15vw, 2.45rem);
    letter-spacing: 0;
  }

  &::after {
    content: none;
  }
}
</style>
