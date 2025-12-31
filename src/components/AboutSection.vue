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
  <section id="about" class="about-section" ref="sectionRef">
    <!-- Dark top bar -->
    <div class="dark-bar dark-bar-top"></div>
    
    <!-- Green accent stripe -->
    <div class="accent-stripe"></div>
    
    <!-- Main content area -->
    <div class="about-content" :class="{ visible: isVisible }">
      <div class="about-container">
        <!-- Image side -->
        <div class="about-image-wrapper">
          <div class="image-frame">
            <img 
              src="/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.19 PM.jpeg" 
              alt="Lumora Lemongrass Amber Candle"
              class="about-image"
            />
          </div>
        </div>

        <!-- Text side -->
        <div class="about-text">
          <h2 class="about-title">ABOUT US</h2>
          
          <div class="about-card">
            <p class="about-paragraph">
              Lumora is a luxury home fragrance brand inspired by the timeless beauty of light and the emotional power of scent.
            </p>
            
            <p class="about-paragraph">
              Rooted in a deep appreciation for ritual and atmosphere, Lumora creates candles and home fragrances designed to bring calm, warmth, and intention into everyday living. Each piece is thoughtfully crafted to transform spaces into quiet sanctuaries — places where light softens the moment and scent lingers with purpose.
            </p>
            
            <p class="about-paragraph">
              Drawing inspiration from heritage light sources and reimagined through modern design, Lumora blends traditional warmth with contemporary elegance. Our collections are curated to reflect different moods and moments, from comforting familiarity to botanical freshness and intimate evening rituals.
            </p>
            
            <p class="about-paragraph">
              At the heart of Lumora is a commitment to craftsmanship and conscious creation. We use clean-burning waxes, cotton wicks, carefully selected fragrance oils, and refined design to ensure every product feels considered, elegant, and enduring.
            </p>
            
            <p class="about-paragraph highlight">
              Lumora exists for those who value slow living, beautiful spaces, and the quiet luxury of intentional moments.
            </p>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Dark bottom bar -->
    <div class="dark-bar dark-bar-bottom"></div>
  </section>
</template>

<style scoped>
.about-section {
  position: relative;
  overflow: hidden;
}

.dark-bar {
  background: var(--color-dark);
  height: 2px;
}

.dark-bar-top {
  position: relative;
}

.dark-bar-bottom {
  height: 2px;
}

.accent-stripe {
  height: 8px;
  background: var(--color-olive);
}

.about-content {
  background: var(--color-cream);
  padding: 5rem 2rem;
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.about-content.visible {
  opacity: 1;
  transform: translateY(0);
}

.about-container {
  max-width: 1300px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 0.8fr 1.2fr;
  gap: 4rem;
  align-items: center;
}

/* Image styling */
.about-image-wrapper {
  position: relative;
}

.image-frame {
  position: relative;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 
    0 25px 50px -12px rgba(0, 0, 0, 0.2),
    0 0 0 1px rgba(0, 0, 0, 0.05);
  transform: translateX(-60px);
}

.about-image {
  width: 100%;
  height: auto;
  display: block;
  transition: transform 0.6s ease;
}

.image-frame:hover .about-image {
  transform: scale(1.03);
}

/* Text styling */
.about-text {
  text-align: center;
}

.about-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 500;
  color: var(--color-dark);
  letter-spacing: 0.1em;
  margin-bottom: 2.5rem;
}

.about-card {
  background: var(--color-cream);
  border: 1px solid rgba(107, 115, 85, 0.2);
  border-radius: 30px;
  padding: 2.5rem 3rem;
  position: relative;
}

.about-card::before {
  content: '';
  position: absolute;
  top: -1px;
  left: 50px;
  right: 50px;
  height: 3px;
  background: linear-gradient(90deg, transparent, var(--color-olive), transparent);
}

.about-paragraph {
  font-family: 'Jost', sans-serif;
  font-size: 1rem;
  font-weight: 400;
  line-height: 1.8;
  color: var(--color-text);
  margin-bottom: 1.25rem;
  text-align: center;
}

.about-paragraph:last-child {
  margin-bottom: 0;
}

.about-paragraph.highlight {
  color: var(--color-olive);
  font-weight: 500;
  font-style: italic;
}

/* Responsive */
@media (max-width: 1024px) {
  .about-container {
    grid-template-columns: 1fr;
    gap: 3rem;
    text-align: center;
  }

  .image-frame {
    transform: none;
    max-width: 400px;
    margin: 0 auto;
  }

  .about-content {
    padding: 4rem 1.5rem;
  }
}

@media (max-width: 640px) {
  .about-content {
    padding: 3rem 1rem;
  }

  .about-card {
    padding: 1.5rem;
    border-radius: 20px;
  }

  .about-paragraph {
    font-size: 0.95rem;
  }

  .about-title {
    margin-bottom: 1.5rem;
  }
}
</style>

