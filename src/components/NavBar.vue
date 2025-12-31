<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Prevent body scroll when menu is open
watch(isMobileMenuOpen, (isOpen) => {
  if (isOpen) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
})

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  document.body.style.overflow = ''
})

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'About', href: '#story' },
  { name: 'Collections', href: '#collections' },
  { name: 'Founder', href: '#founder' },
  { name: 'Contact', href: '#contact' },
]
</script>

<template>
  <!-- Mobile Menu Overlay - Outside navbar for proper z-index -->
  <Teleport to="body">
    <div 
      class="mobile-overlay" 
      :class="{ open: isMobileMenuOpen }"
      @click="closeMobileMenu"
    ></div>
    <div class="mobile-menu" :class="{ open: isMobileMenuOpen }">
      <div class="mobile-menu-header">
        <a href="#home" class="mobile-logo" @click="closeMobileMenu">
          <img src="/logo.jpeg" alt="Lumora Scents" class="mobile-logo-image" />
          <span class="mobile-logo-text">Lumora</span>
        </a>
        <button class="mobile-close" @click="closeMobileMenu" aria-label="Close menu">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>
      <ul class="mobile-nav-links">
        <li v-for="link in navLinks" :key="link.name">
          <a :href="link.href" class="mobile-nav-link" @click="closeMobileMenu">
            {{ link.name }}
          </a>
        </li>
      </ul>
      <a href="https://wa.me/256792445854" target="_blank" rel="noopener noreferrer" class="mobile-cta" @click="closeMobileMenu">Get In Touch</a>
    </div>
  </Teleport>

  <nav class="navbar" :class="{ scrolled: isScrolled }">
    <div class="navbar-container">
      <!-- Logo -->
      <a href="#home" class="logo">
        <img src="/logo.jpeg" alt="Lumora Scents" class="logo-image" />
        <span class="logo-text">Lumora</span>
      </a>

      <!-- Desktop Navigation -->
      <ul class="nav-links">
        <li v-for="link in navLinks" :key="link.name">
          <a :href="link.href" class="nav-link">{{ link.name }}</a>
        </li>
      </ul>

      <!-- CTA Button - WhatsApp -->
      <a href="https://wa.me/256792445854" target="_blank" rel="noopener noreferrer" class="cta-button">Get In Touch</a>

      <!-- Mobile Menu Toggle -->
      <button 
        class="mobile-toggle" 
        @click="toggleMobileMenu"
        :class="{ active: isMobileMenuOpen }"
        aria-label="Toggle menu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </nav>
</template>

<style>
/* Global styles for teleported elements */
.mobile-overlay {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s ease, visibility 0.3s ease;
  z-index: 9998;
}

.mobile-overlay.open {
  opacity: 1;
  visibility: visible;
}

.mobile-menu {
  display: none;
  position: fixed;
  top: 0;
  right: 0;
  width: 85%;
  max-width: 400px;
  height: 100%;
  background: #f5f1eb;
  transform: translateX(100%);
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 9999;
  overflow-y: auto;
  box-shadow: -5px 0 30px rgba(0, 0, 0, 0.15);
}

.mobile-menu.open {
  transform: translateX(0);
}

.mobile-menu-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid rgba(0, 0, 0, 0.08);
}

.mobile-logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  text-decoration: none;
}

.mobile-logo-image {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  object-fit: cover;
}

.mobile-logo-text {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.5rem;
  font-weight: 600;
  color: #1a1a1a;
}

.mobile-close {
  background: none;
  border: none;
  padding: 0.5rem;
  cursor: pointer;
  color: #1a1a1a;
  transition: color 0.3s ease;
}

.mobile-close:hover {
  color: #c9a962;
}

.mobile-nav-links {
  list-style: none;
  padding: 1rem 0;
  margin: 0;
}

.mobile-nav-links li {
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
}

.mobile-nav-link {
  display: block;
  font-family: 'Jost', sans-serif;
  font-size: 1.15rem;
  font-weight: 400;
  color: #3d3d3d;
  text-decoration: none;
  padding: 1.25rem 1.5rem;
  transition: all 0.3s ease;
}

.mobile-nav-link:hover {
  color: #c9a962;
  background: rgba(201, 169, 98, 0.08);
  padding-left: 2rem;
}

.mobile-cta {
  display: block;
  font-family: 'Jost', sans-serif;
  font-size: 0.95rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  text-align: center;
  color: #f5f1eb;
  background: #6b7355;
  padding: 1.25rem 2rem;
  margin: 1.5rem;
  text-decoration: none;
  transition: all 0.3s ease;
}

.mobile-cta:hover {
  background: #c9a962;
  color: #1a1a1a;
}

@media (max-width: 968px) {
  .mobile-overlay,
  .mobile-menu {
    display: block;
  }
}
</style>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1rem 0;
  transition: all 0.3s ease;
  background: rgba(245, 241, 235, 0.98);
}

.navbar.scrolled {
  background: rgba(245, 241, 235, 0.98);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.08);
  padding: 0.75rem 0;
}

.navbar-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  text-decoration: none;
}

.logo-image {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.logo:hover .logo-image {
  transform: scale(1.05);
}

.logo-text {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.75rem;
  font-weight: 600;
  color: #1a1a1a;
  letter-spacing: 0.02em;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2.5rem;
  margin: 0;
  padding: 0;
}

.nav-link {
  font-family: 'Jost', sans-serif;
  font-size: 0.95rem;
  font-weight: 400;
  color: #3d3d3d;
  text-decoration: none;
  letter-spacing: 0.03em;
  position: relative;
  padding: 0.5rem 0;
  transition: color 0.3s ease;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 1px;
  background: #c9a962;
  transition: width 0.3s ease;
}

.nav-link:hover {
  color: #c9a962;
}

.nav-link:hover::after {
  width: 100%;
}

.cta-button {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: #f5f1eb;
  background: #6b7355;
  padding: 0.875rem 1.75rem;
  border-radius: 0;
  text-decoration: none;
  transition: all 0.3s ease;
}

.cta-button:hover {
  background: #c9a962;
  color: #1a1a1a;
  transform: translateY(-2px);
}

.mobile-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
}

.mobile-toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: #1a1a1a;
  transition: all 0.3s ease;
}

.mobile-toggle.active span:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.mobile-toggle.active span:nth-child(2) {
  opacity: 0;
}

.mobile-toggle.active span:nth-child(3) {
  transform: rotate(-45deg) translate(5px, -5px);
}

@media (max-width: 968px) {
  .nav-links,
  .cta-button {
    display: none;
  }

  .mobile-toggle {
    display: flex;
  }
}

@media (max-width: 480px) {
  .logo-text {
    font-size: 1.4rem;
  }

  .logo-image {
    width: 40px;
    height: 40px;
  }

  .navbar-container {
    padding: 0 1rem;
  }
}
</style>
