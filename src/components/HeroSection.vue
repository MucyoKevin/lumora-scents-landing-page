<script setup lang="ts">
import { ref, onMounted } from 'vue'

const isVisible = ref(false)

onMounted(() => {
  setTimeout(() => {
    isVisible.value = true
  }, 100)
})
</script>

<template>
  <section id="home" class="hero">
    <!-- Decorative botanical elements -->
    <div class="botanical-decor botanical-top-right"></div>
    <div class="botanical-decor botanical-bottom-left"></div>
    
    <!-- Floating particles -->
    <div class="particles">
      <span v-for="n in 8" :key="n" class="particle" :style="{ '--delay': `${n * 0.5}s` }"></span>
    </div>
    
    <div class="hero-container" :class="{ visible: isVisible }">
      <!-- Left Content -->
      <div class="hero-content">
        <span class="hero-tagline">— Artisanal Luxury —</span>
        <h1 class="hero-title">
          Illuminate Your <br />
          <span class="highlight">Moments</span>
        </h1>
        <p class="hero-description">
          Discover the art of ambiance with our handcrafted candles. 
          Each Lumora creation is infused with premium botanicals, 
          designed to transform your space into a sanctuary of scent.
        </p>
        <div class="hero-actions">
          <a href="#collections" class="btn-primary">Explore Collection</a>
          <a href="#about" class="btn-secondary">Our Story</a>
        </div>
        
        <!-- Trust indicators -->
        <div class="trust-badges">
          <div class="badge">
            <span class="badge-icon">✦</span>
            <span class="badge-text">100% Natural</span>
          </div>
          <div class="badge">
            <span class="badge-icon">✦</span>
            <span class="badge-text">Hand-Poured</span>
          </div>
          <div class="badge">
            <span class="badge-icon">✦</span>
            <span class="badge-text">Eco-Friendly</span>
          </div>
        </div>
      </div>

      <!-- Right Image -->
      <div class="hero-image-wrapper">
        <div class="image-frame">
          <img 
            src="/photos/hero.PNG" 
            alt="Lumora Scents Collection - Handcrafted Luxury Candles" 
            class="hero-image"
          />
        </div>
        <!-- Decorative accent -->
        <div class="image-accent"></div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="scroll-indicator">
      <span class="scroll-text">Scroll</span>
      <div class="scroll-line"></div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  background: var(--color-cream);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  padding-top: 80px;
}

/* Decorative botanical elements using CSS */
.botanical-decor {
  position: absolute;
  pointer-events: none;
  opacity: 0.15;
}

.botanical-top-right {
  top: 0;
  right: 0;
  width: 400px;
  height: 400px;
  background: 
    radial-gradient(ellipse 60% 40% at 70% 30%, var(--color-olive) 0%, transparent 50%),
    radial-gradient(ellipse 40% 60% at 85% 45%, var(--color-sage) 0%, transparent 40%),
    radial-gradient(ellipse 30% 50% at 60% 20%, var(--color-gold) 0%, transparent 35%);
}

.botanical-bottom-left {
  bottom: 0;
  left: 0;
  width: 300px;
  height: 500px;
  background: 
    radial-gradient(ellipse 50% 80% at 20% 80%, var(--color-olive) 0%, transparent 40%),
    radial-gradient(ellipse 30% 60% at 35% 70%, var(--color-sage) 0%, transparent 30%);
}

/* Floating particles */
.particles {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.particle {
  position: absolute;
  width: 4px;
  height: 4px;
  background: var(--color-gold);
  border-radius: 50%;
  opacity: 0.3;
  animation: float 8s ease-in-out infinite;
  animation-delay: var(--delay);
}

.particle:nth-child(1) { top: 20%; left: 10%; }
.particle:nth-child(2) { top: 60%; left: 5%; }
.particle:nth-child(3) { top: 40%; left: 85%; }
.particle:nth-child(4) { top: 80%; left: 90%; }
.particle:nth-child(5) { top: 15%; left: 70%; }
.particle:nth-child(6) { top: 70%; left: 30%; }
.particle:nth-child(7) { top: 30%; left: 50%; }
.particle:nth-child(8) { top: 85%; left: 60%; }

@keyframes float {
  0%, 100% {
    transform: translateY(0) scale(1);
    opacity: 0.3;
  }
  50% {
    transform: translateY(-20px) scale(1.2);
    opacity: 0.6;
  }
}

.hero-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem;
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 4rem;
  align-items: center;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.hero-container.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Hero Content */
.hero-content {
  position: relative;
  z-index: 2;
}

.hero-tagline {
  display: inline-block;
  font-family: 'Jost', sans-serif;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--color-olive);
  margin-bottom: 1.5rem;
}

.hero-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 500;
  line-height: 1.15;
  color: var(--color-dark);
  margin-bottom: 1.5rem;
}

.hero-title .highlight {
  color: var(--color-gold);
  font-style: italic;
  position: relative;
}

.hero-title .highlight::after {
  content: '';
  position: absolute;
  bottom: 0.1em;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, var(--color-gold), transparent);
}

.hero-description {
  font-family: 'Jost', sans-serif;
  font-size: 1.1rem;
  font-weight: 300;
  line-height: 1.8;
  color: var(--color-text);
  max-width: 500px;
  margin-bottom: 2.5rem;
}

.hero-actions {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
  margin-bottom: 3rem;
}

.btn-primary {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-cream);
  background: var(--color-dark);
  padding: 1.125rem 2.25rem;
  text-decoration: none;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.btn-primary::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: var(--color-gold);
  transition: left 0.3s ease;
  z-index: -1;
}

.btn-primary:hover {
  color: var(--color-dark);
}

.btn-primary:hover::before {
  left: 0;
}

.btn-secondary {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-dark);
  background: transparent;
  padding: 1.125rem 2.25rem;
  text-decoration: none;
  border: 1px solid var(--color-dark);
  transition: all 0.3s ease;
}

.btn-secondary:hover {
  background: var(--color-dark);
  color: var(--color-cream);
}

/* Trust badges */
.trust-badges {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
}

.badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.badge-icon {
  color: var(--color-gold);
  font-size: 0.75rem;
}

.badge-text {
  font-family: 'Jost', sans-serif;
  font-size: 0.85rem;
  font-weight: 400;
  color: var(--color-muted);
  letter-spacing: 0.02em;
}

/* Hero Image */
.hero-image-wrapper {
  position: relative;
  z-index: 1;
}

.image-frame {
  position: relative;
  border-radius: 200px 200px 20px 20px;
  overflow: hidden;
  box-shadow: 
    0 25px 50px -12px rgba(0, 0, 0, 0.15),
    0 0 0 1px rgba(201, 169, 98, 0.1);
}

.hero-image {
  width: 100%;
  height: auto;
  display: block;
  transition: transform 0.6s ease;
}

.hero-image-wrapper:hover .hero-image {
  transform: scale(1.02);
}

.image-accent {
  position: absolute;
  top: -20px;
  right: -20px;
  width: 150px;
  height: 150px;
  border: 2px solid var(--color-gold);
  border-radius: 50%;
  opacity: 0.3;
  animation: pulse 3s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
    opacity: 0.3;
  }
  50% {
    transform: scale(1.05);
    opacity: 0.5;
  }
}

/* Scroll indicator */
.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.scroll-text {
  font-family: 'Jost', sans-serif;
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-muted);
}

.scroll-line {
  width: 1px;
  height: 40px;
  background: linear-gradient(to bottom, var(--color-gold), transparent);
  animation: scrollBounce 1.5s ease-in-out infinite;
}

@keyframes scrollBounce {
  0%, 100% {
    transform: scaleY(1);
    opacity: 1;
  }
  50% {
    transform: scaleY(0.6);
    opacity: 0.5;
  }
}

/* Responsive */
@media (max-width: 1024px) {
  .hero-container {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 3rem;
  }

  .hero-content {
    order: 1;
  }

  .hero-image-wrapper {
    order: 0;
    max-width: 600px;
    margin: 0 auto;
  }

  .hero-description {
    max-width: 600px;
    margin: 0 auto 2.5rem;
  }

  .hero-actions {
    justify-content: center;
  }

  .trust-badges {
    justify-content: center;
  }

  .image-frame {
    border-radius: 20px;
  }
}

@media (max-width: 640px) {
  .hero {
    padding-top: 100px;
  }

  .hero-container {
    padding: 1.5rem;
    gap: 2rem;
  }

  .hero-title {
    font-size: 2.25rem;
  }

  .hero-description {
    font-size: 1rem;
  }

  .hero-actions {
    flex-direction: column;
    width: 100%;
  }

  .btn-primary,
  .btn-secondary {
    width: 100%;
    text-align: center;
  }

  .trust-badges {
    flex-direction: column;
    gap: 1rem;
  }

  .botanical-top-right {
    width: 200px;
    height: 200px;
  }

  .botanical-bottom-left {
    width: 150px;
    height: 300px;
  }

  .scroll-indicator {
    display: none;
  }
}
</style>

