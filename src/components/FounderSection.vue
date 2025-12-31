<script setup lang="ts">
import { ref, onMounted } from 'vue'

const isVisible = ref(false)
const sectionRef = ref<HTMLElement | null>(null)

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          isVisible.value = true
          observer.disconnect()
        }
      })
    },
    { threshold: 0.2 }
  )

  if (sectionRef.value) {
    observer.observe(sectionRef.value)
  }
})
</script>

<template>
  <section id="founder" class="founder-section" ref="sectionRef">
    <!-- Dark line separator -->
    <div class="dark-line"></div>
    
    <!-- Main content with image and text -->
    <div class="founder-main" :class="{ visible: isVisible }">
      <!-- Left image -->
      <div class="founder-image-wrapper">
        <img 
          src="/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.18 PM.jpeg" 
          alt="Lumora Candle - Cozy Atmosphere"
          class="founder-image"
        />
      </div>
      
      <!-- Right content -->
      <div class="founder-content">
        <h2 class="founder-title">FOUNDER'S NOTE</h2>
        
        <div class="founder-text">
          <p class="founder-paragraph intro">
            My love for light began long before Lumora existed — long before I even knew what fragrance was.
          </p>
          
          <p class="founder-paragraph">
            As a young girl, I was captivated by the tiny paraffin lamps we used at home. They were simple, humble, and often overlooked, but to me, they were magical. I remember watching the golden flame dance quietly, filling the room with a soft glow that made everything feel calmer, warmer, safer.
          </p>
          
          <p class="founder-paragraph emphasis">
            That flame stayed with me.
          </p>
          
          <p class="founder-paragraph">
            As I grew, candles became my modern version of that childhood light — a small ritual that helped me slow down, breathe, and reconnect with myself. Each scent, each flicker, each moment felt intimate and grounding. Lumora is my tribute to that memory.
          </p>
          
          <p class="founder-paragraph">
            A celebration of light, calm, beauty and the emotional warmth we all seek in our homes. With Lumora, my hope is simple: that our candles become part of your rituals, your calm, your space, your story.
          </p>
          
          <p class="founder-paragraph closing">
            Thank you for allowing Lumora into your life.<br />
            May our light bring you the same timeless peace it once brought me.
          </p>
        </div>
      </div>
    </div>
    
    <!-- Bottom signature area with wood texture effect -->
    <div class="signature-area">
      <div class="signature-content">
        <p class="founder-name">Suzan</p>
        <p class="founder-role">Founder & Creative Director, Lumora</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.founder-section {
  position: relative;
  overflow: hidden;
}

.dark-line {
  background: var(--color-dark);
  height: 2px;
}

.founder-main {
  display: grid;
  grid-template-columns: 0.6fr 1fr;
  background: var(--color-cream);
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.founder-main.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Image */
.founder-image-wrapper {
  position: relative;
  height: 100%;
  min-height: 500px;
  overflow: hidden;
}

.founder-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.founder-image-wrapper:hover .founder-image {
  transform: scale(1.03);
}

/* Content */
.founder-content {
  padding: 4rem 5rem 4rem 4rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.founder-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.75rem;
  font-weight: 600;
  color: var(--color-olive);
  letter-spacing: 0.08em;
  margin-bottom: 2rem;
  text-transform: uppercase;
}

.founder-text {
  max-width: 650px;
}

.founder-paragraph {
  font-family: 'Jost', sans-serif;
  font-size: 1rem;
  font-weight: 300;
  line-height: 1.9;
  color: var(--color-text);
  margin-bottom: 1.25rem;
}

.founder-paragraph.intro {
  font-style: italic;
  color: var(--color-muted);
}

.founder-paragraph.emphasis {
  font-weight: 500;
  color: var(--color-dark);
  margin-top: 1.5rem;
}

.founder-paragraph.closing {
  margin-top: 1.5rem;
  font-style: italic;
}

/* Signature area with wood-like gradient effect */
.signature-area {
  background: linear-gradient(
    180deg,
    #4a3728 0%,
    #5c4332 20%,
    #6d503d 40%,
    #5c4332 60%,
    #4a3728 80%,
    #3d2c1e 100%
  );
  padding: 3rem 2rem;
  position: relative;
  overflow: hidden;
}

.signature-area::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    repeating-linear-gradient(
      90deg,
      transparent,
      transparent 100px,
      rgba(0, 0, 0, 0.03) 100px,
      rgba(0, 0, 0, 0.03) 200px
    ),
    repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(255, 255, 255, 0.02) 2px,
      rgba(255, 255, 255, 0.02) 4px
    );
  pointer-events: none;
}

.signature-content {
  max-width: 1400px;
  margin: 0 auto;
  text-align: right;
  padding-right: 4rem;
  position: relative;
  z-index: 1;
}

.founder-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 2.5rem;
  font-weight: 400;
  font-style: italic;
  color: var(--color-cream);
  margin-bottom: 0.5rem;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.founder-role {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.25rem;
  font-weight: 500;
  color: var(--color-cream);
  letter-spacing: 0.05em;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

/* Responsive */
@media (max-width: 1024px) {
  .founder-main {
    grid-template-columns: 1fr;
  }

  .founder-image-wrapper {
    min-height: 350px;
    max-height: 400px;
  }

  .founder-content {
    padding: 3rem 2rem;
  }

  .signature-content {
    text-align: center;
    padding-right: 0;
  }
}

@media (max-width: 640px) {
  .founder-image-wrapper {
    min-height: 280px;
  }

  .founder-content {
    padding: 2rem 1.5rem;
  }

  .founder-title {
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
  }

  .founder-paragraph {
    font-size: 0.95rem;
  }

  .signature-area {
    padding: 2rem 1rem;
  }

  .founder-name {
    font-size: 2rem;
  }

  .founder-role {
    font-size: 1rem;
  }
}
</style>

