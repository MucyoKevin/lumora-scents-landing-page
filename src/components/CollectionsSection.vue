<script setup lang="ts">
import { ref, onMounted } from 'vue'

const isVisible = ref(false)
const activeCollection = ref(0)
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
    { threshold: 0.1 }
  )

  if (sectionRef.value) {
    observer.observe(sectionRef.value)
  }
})

const collections = [
  {
    id: 'essence',
    name: 'Essence of Home',
    tagline: 'Warm · Familiar · Comforting',
    description: 'Scents that wrap you in warmth and nostalgia, creating a sense of belonging.',
    theme: 'warm',
    products: [
      {
        name: 'Cinnamon Chai',
        description: 'Some days just need spice, warmth and a glowing candle.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.19 PM (3).jpeg'
      },
      {
        name: 'Ugandan Coffee Bean',
        description: 'Rich and roasted; an uplifting, heartwarming aroma.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.16 PM (1).jpeg'
      },
      {
        name: 'Coconut & Shea',
        description: 'Cosy, creamy, and subtly sweet.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.14 PM.jpeg'
      }
    ]
  },
  {
    id: 'nature',
    name: "Nature's Soul",
    tagline: 'Fresh · Botanical · Grounded',
    description: 'Fresh and lush fragrances inspired by nature\'s most serene moments.',
    theme: 'green',
    products: [
      {
        name: 'Rainforest Bloom',
        description: 'Fresh and lush; the air after a tropical rainfall.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.17 PM (1).jpeg'
      },
      {
        name: 'Spiced Hibiscus',
        description: 'A bold floral, accented with a hint of spice.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.16 PM (2).jpeg'
      },
      {
        name: 'Lavender Breeze',
        description: 'Soothingly herbal and gently invigorating.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.16 PM.jpeg'
      }
    ]
  },
  {
    id: 'golden',
    name: 'Golden Rituals',
    tagline: 'Deep · Intimate · Luxurious',
    description: 'Rich, indulgent scents for your most intimate and reflective moments.',
    theme: 'gold',
    products: [
      {
        name: 'Lemongrass Amber',
        description: 'Bright citrus meets warm amber depths.',
        image: '/photos/WhatsApp Image 2025-12-30 at 2.30.31 PM.jpeg'
      },
      {
        name: 'Papaya & Vanilla',
        description: 'A sun-kissed fruit blend, warm and relaxing.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.17 PM.jpeg'
      },
      {
        name: 'Coconut & Shea',
        description: 'Cosy, creamy, and subtly sweet.',
        image: '/photos/WhatsApp Unknown 2025-12-30 at 10.26.23 AM/WhatsApp Image 2025-12-22 at 7.43.14 PM.jpeg'
      }
    ]
  }
]

const setActiveCollection = (index: number) => {
  activeCollection.value = index
}
</script>

<template>
  <section id="collections" class="collections-section" ref="sectionRef">
    <!-- Dark line separator -->
    <div class="dark-line"></div>
    
    <!-- Section Header -->
    <div class="section-header" :class="{ visible: isVisible }">
      <h2 class="section-title">SCENT COLLECTIONS</h2>
      <p class="section-subtitle">Discover fragrances curated for every mood and moment</p>
    </div>

    <!-- Collection Cards Overview -->
    <div class="collections-overview" :class="{ visible: isVisible }">
      <div 
        v-for="(collection, index) in collections" 
        :key="collection.id"
        class="collection-card"
        :class="[collection.theme, { active: activeCollection === index }]"
        @click="setActiveCollection(index)"
      >
        <div class="card-arch"></div>
        <div class="card-content">
          <h3 class="card-title">{{ collection.name }}</h3>
          <p class="card-tagline">{{ collection.tagline }}</p>
        </div>
        <div class="card-fragrances">
          <p class="fragrances-label">Fragrances in this collection:</p>
          <ul class="fragrances-list">
            <li v-for="product in collection.products" :key="product.name">
              {{ product.name }}
            </li>
          </ul>
        </div>
      </div>
    </div>

    <!-- Collection Detail Sections -->
    <div 
      v-for="(collection, index) in collections" 
      :key="`detail-${collection.id}`"
      class="collection-detail"
      :class="[collection.theme, { active: activeCollection === index, visible: isVisible }]"
    >
      <!-- Dark bar top -->
      <div class="detail-dark-bar"></div>
      
      <!-- Accent stripe -->
      <div class="detail-accent" :class="collection.theme"></div>
      
      <!-- Collection header -->
      <div class="detail-header">
        <h3 class="detail-title">{{ collection.name.toUpperCase() }}</h3>
        <p class="detail-tagline">{{ collection.tagline }}</p>
      </div>

      <!-- Products grid -->
      <div class="products-grid">
        <div 
          v-for="(product, pIndex) in collection.products" 
          :key="product.name"
          class="product-card"
          :style="{ '--delay': `${pIndex * 0.15}s` }"
        >
          <div class="product-divider" v-if="pIndex > 0"></div>
          <div class="product-image-wrapper">
            <img 
              :src="product.image" 
              :alt="product.name"
              class="product-image"
            />
          </div>
          <div class="product-info">
            <h4 class="product-name">{{ product.name }}</h4>
            <p class="product-description">{{ product.description }}</p>
          </div>
        </div>
      </div>

      <!-- Dark bar bottom -->
      <div class="detail-dark-bar"></div>
    </div>
  </section>
</template>

<style scoped>
.collections-section {
  background: var(--color-cream);
  overflow: hidden;
}

.dark-line {
  height: 2px;
  background: var(--color-dark);
}

/* Section Header */
.section-header {
  text-align: center;
  padding: 4rem 2rem 3rem;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.section-header.visible {
  opacity: 1;
  transform: translateY(0);
}

.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 500;
  color: var(--color-olive);
  letter-spacing: 0.1em;
  margin-bottom: 1rem;
}

.section-subtitle {
  font-family: 'Jost', sans-serif;
  font-size: 1.1rem;
  font-weight: 300;
  color: var(--color-muted);
}

/* Collections Overview Cards */
.collections-overview {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem 4rem;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1) 0.2s;
}

.collections-overview.visible {
  opacity: 1;
  transform: translateY(0);
}

.collection-card {
  position: relative;
  border-radius: 200px 200px 20px 20px;
  padding: 2rem 1.5rem;
  cursor: pointer;
  transition: all 0.4s ease;
  min-height: 380px;
  display: flex;
  flex-direction: column;
}

.collection-card.warm {
  background: linear-gradient(180deg, #e8dcc8 0%, #f5f0e6 100%);
}

.collection-card.green {
  background: linear-gradient(180deg, #4a5942 0%, #5c6b52 100%);
}

.collection-card.gold {
  background: linear-gradient(180deg, #e8dcc8 0%, #f5f0e6 100%);
}

.collection-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.collection-card.active {
  box-shadow: 0 0 0 3px var(--color-gold);
}

.card-arch {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 120px;
  border-radius: 200px 200px 0 0;
}

.card-content {
  text-align: center;
  padding-top: 1rem;
  margin-bottom: 2rem;
}

.card-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.75rem;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.collection-card.warm .card-title,
.collection-card.gold .card-title {
  color: var(--color-text);
}

.collection-card.green .card-title {
  color: var(--color-cream);
}

.card-tagline {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 400;
}

.collection-card.warm .card-tagline,
.collection-card.gold .card-tagline {
  color: var(--color-muted);
}

.collection-card.green .card-tagline {
  color: rgba(245, 241, 235, 0.8);
}

.card-fragrances {
  margin-top: auto;
}

.fragrances-label {
  font-family: 'Jost', sans-serif;
  font-size: 0.85rem;
  font-weight: 500;
  margin-bottom: 0.75rem;
}

.collection-card.warm .fragrances-label,
.collection-card.gold .fragrances-label {
  color: var(--color-text);
}

.collection-card.green .fragrances-label {
  color: var(--color-cream);
}

.fragrances-list {
  list-style: disc;
  padding-left: 1.25rem;
  font-family: 'Jost', sans-serif;
  font-size: 0.95rem;
}

.fragrances-list li {
  margin-bottom: 0.35rem;
}

.collection-card.warm .fragrances-list,
.collection-card.gold .fragrances-list {
  color: var(--color-text);
}

.collection-card.green .fragrances-list {
  color: rgba(245, 241, 235, 0.9);
}

/* Collection Detail Sections */
.collection-detail {
  display: none;
  opacity: 0;
  transition: opacity 0.5s ease;
}

.collection-detail.active {
  display: block;
}

.collection-detail.visible.active {
  opacity: 1;
}

.detail-dark-bar {
  height: 80px;
  background: var(--color-dark);
}

.detail-accent {
  height: 6px;
}

.detail-accent.warm {
  background: #a67c52;
}

.detail-accent.green {
  background: var(--color-olive);
}

.detail-accent.gold {
  background: var(--color-gold);
}

.detail-header {
  text-align: center;
  padding: 3rem 2rem 2rem;
  background: var(--color-cream);
}

.detail-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 500;
  letter-spacing: 0.15em;
  margin-bottom: 0.5rem;
}

.collection-detail.warm .detail-title {
  color: #8b5a2b;
}

.collection-detail.green .detail-title {
  color: var(--color-olive);
}

.collection-detail.gold .detail-title {
  color: #8b6914;
}

.detail-tagline {
  font-family: 'Jost', sans-serif;
  font-size: 1.25rem;
  font-weight: 400;
  color: var(--color-text);
}

/* Products Grid */
.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  background: var(--color-cream);
  padding: 2rem 0 4rem;
  position: relative;
}

.product-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 1rem 2rem;
  position: relative;
  animation: fadeInUp 0.6s ease forwards;
  animation-delay: var(--delay);
  opacity: 0;
}

.collection-detail.visible .product-card {
  opacity: 1;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.product-divider {
  position: absolute;
  left: 0;
  top: 20%;
  bottom: 20%;
  width: 2px;
  background: var(--color-gold);
}

.product-image-wrapper {
  width: 100%;
  max-width: 280px;
  margin-bottom: 1.5rem;
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.4s ease;
}

.product-card:hover .product-image-wrapper {
  transform: scale(1.03);
}

.product-image {
  width: 100%;
  height: auto;
  display: block;
}

.product-info {
  max-width: 300px;
}

.product-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.35rem;
  font-weight: 500;
  color: var(--color-text);
  margin-bottom: 0.5rem;
}

.product-description {
  font-family: 'Jost', sans-serif;
  font-size: 0.95rem;
  font-weight: 300;
  line-height: 1.6;
  color: var(--color-muted);
}

/* Nature's Soul special dark background styling */
.collection-detail.green .detail-header {
  background: var(--color-dark);
}

.collection-detail.green .detail-tagline {
  color: var(--color-cream);
}

.collection-detail.green .products-grid {
  background: var(--color-dark);
}

.collection-detail.green .product-name {
  color: var(--color-cream);
}

.collection-detail.green .product-description {
  color: rgba(245, 241, 235, 0.8);
}

.collection-detail.green .product-image-wrapper {
  background: var(--color-olive);
  padding: 1rem;
  border-radius: 200px 200px 20px 20px;
}

/* Responsive */
@media (max-width: 1024px) {
  .collections-overview {
    grid-template-columns: 1fr;
    max-width: 400px;
    gap: 1.5rem;
  }

  .collection-card {
    min-height: auto;
    padding: 2rem 1.5rem;
    border-radius: 30px;
  }

  .products-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .product-divider {
    display: none;
  }
}

@media (max-width: 640px) {
  .section-header {
    padding: 3rem 1rem 2rem;
  }

  .collections-overview {
    padding: 0 1rem 3rem;
  }

  .detail-dark-bar {
    height: 50px;
  }

  .detail-header {
    padding: 2rem 1rem;
  }

  .product-card {
    padding: 1rem;
  }

  .product-image-wrapper {
    max-width: 220px;
  }
}
</style>

