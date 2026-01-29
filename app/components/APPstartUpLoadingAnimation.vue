<script setup lang="ts">
const isLoading = ref(true)
const isTransitioning = ref(false)

// Auto-hide after animation completes
onMounted(() => {
  // Wait for at least 2 full animation cycles (1.6s * 2 = 3.2s) + buffer
  setTimeout(() => {
    isTransitioning.value = true
    
    // Hide completely after transition
    setTimeout(() => {
      isLoading.value = false
    }, 1000)
  }, 3000)
})
</script>

<template>
  <Transition name="dive-in">
    <div v-if="isLoading" class="startup-loader" :class="{ 'transitioning': isTransitioning }">
      <!-- Infinity jump loader -->
      <div class="loader-content">
        <div class="loader-background"></div>
        <svg class="infinity-loader" viewBox="0 0 187.3 93.7" preserveAspectRatio="xMidYMid meet">
          <defs>
            <linearGradient id="infinityGradient" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" style="stop-color:#6b3fff;stop-opacity:1" />
              <stop offset="50%" style="stop-color:#0066ff;stop-opacity:1" />
              <stop offset="100%" style="stop-color:#d4ff00;stop-opacity:1" />
            </linearGradient>
          </defs>
          <path id="outline" stroke="url(#infinityGradient)" fill="none" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" stroke-miterlimit="10" 
                d="M93.9,46.4c9.3,9.5,13.8,17.9,23.5,17.9s17.5-7.8,17.5-17.5s-7.8-17.6-17.5-17.5c-9.7,0.1-13.3,7.2-22.1,17.1 c-8.9,8.8-15.7,17.9-25.4,17.9s-17.5-7.8-17.5-17.5s7.8-17.5,17.5-17.5S86.2,38.6,93.9,46.4z" />
          <path id="outline-bg" opacity="0.15" stroke="#d0d0d0" fill="none" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" stroke-miterlimit="10" 
                d="M93.9,46.4c9.3,9.5,13.8,17.9,23.5,17.9s17.5-7.8,17.5-17.5s-7.8-17.6-17.5-17.5c-9.7,0.1-13.3,7.2-22.1,17.1 c-8.9,8.8-15.7,17.9-25.4,17.9s-17.5-7.8-17.5-17.5s7.8-17.5,17.5-17.5S86.2,38.6,93.9,46.4z" />
        </svg>
      </div>
    </div>
  </Transition>
</template>

<style scoped lang="scss">
.startup-loader {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-background);
  
  &.transitioning {
    animation: zoomOut 1s cubic-bezier(0.76, 0, 0.24, 1) forwards;
    
    .loader-content {
      animation: contentZoom 1s cubic-bezier(0.76, 0, 0.24, 1) forwards;
    }
  }
}

.loader-content {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 4rem;
  min-width: 600px;
  min-height: 400px;
  
  @media (max-width: 768px) {
    padding: 3rem;
    min-width: 450px;
    min-height: 320px;
  }
  
  @media (max-width: 480px) {
    padding: 2rem;
    min-width: 320px;
    min-height: 240px;
  }
}

.loader-background {
  position: absolute;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(107, 63, 255, 0.15) 0%, rgba(0, 102, 255, 0.08) 40%, transparent 70%);
  animation: pulse 3s ease-in-out infinite;
  
  @media (max-width: 768px) {
    width: 450px;
    height: 450px;
  }
  
  @media (max-width: 480px) {
    width: 320px;
    height: 320px;
  }
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
    opacity: 0.5;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.8;
  }
}

.infinity-loader {
  width: 450px;
  height: 250px;
  position: relative;
  z-index: 1;
  
  @media (max-width: 768px) {
    width: 320px;
    height: 180px;
  }
  
  @media (max-width: 480px) {
    width: 240px;
    height: 130px;
  }
}

// Animation variables
$len: 242.776657104492;
$time: 1.6s;

#outline {
  stroke-dasharray: $len * 0.01, $len;
  stroke-dashoffset: 0;
  animation: infinityJump $time linear infinite;
}

@keyframes infinityJump {
  12.5% {
    stroke-dasharray: $len * 0.14, $len;
    stroke-dashoffset: -$len * 0.11;
  }
  43.75% {
    stroke-dasharray: $len * 0.35, $len;
    stroke-dashoffset: -$len * 0.35;
  }
  100% {
    stroke-dasharray: $len * 0.01, $len;
    stroke-dashoffset: -$len * 0.99;
  }
}

// Zoom out transition
@keyframes zoomOut {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(3);
    filter: blur(20px);
  }
}

@keyframes contentZoom {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(5);
  }
}

// Vue transition
.dive-in-leave-active {
  transition: all 1s cubic-bezier(0.76, 0, 0.24, 1);
}

.dive-in-leave-to {
  opacity: 0;
  transform: scale(3);
  filter: blur(20px);
}
</style>