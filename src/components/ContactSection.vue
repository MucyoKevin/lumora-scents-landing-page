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

const contactInfo = {
  phone: '+256 792 445 854',
  phoneRaw: '256792445854',
  email: 'lumora.ug@gmail.com',
  instagram: 'https://www.instagram.com/lumora_scents?igsh=a2FoMG9zM3VzbnBi&utm_source=qr',
  instagramHandle: '@lumora_scents',
  tiktok: 'https://www.tiktok.com/@lumora.scents2',
  tiktokHandle: '@lumora.scents2'
}
</script>

<template>
  <section id="contact" class="contact-section" ref="sectionRef">
    <!-- Dark line separator -->
    <div class="dark-line"></div>
    
    <div class="contact-container" :class="{ visible: isVisible }">
      <!-- Left side - Branding & Message -->
      <div class="contact-branding">
        <div class="brand-logo">
          <img src="/logo.jpeg" alt="Lumora Scents" class="logo-image" />
        </div>
        <h2 class="contact-title">Let's Connect</h2>
        <p class="contact-message">
          We'd love to hear from you. Whether you have questions about our candles, 
          want to place a custom order, or simply want to share how Lumora has 
          touched your space — reach out to us.
        </p>
        <p class="tagline">Illuminate your moments with Lumora.</p>
      </div>

      <!-- Right side - Contact Details -->
      <div class="contact-details">
        <div class="contact-card">
          <h3 class="card-title">Get In Touch</h3>
          
          <!-- Phone -->
          <a :href="`tel:${contactInfo.phoneRaw}`" class="contact-item">
            <div class="contact-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
              </svg>
            </div>
            <div class="contact-text">
              <span class="contact-label">Phone</span>
              <span class="contact-value">{{ contactInfo.phone }}</span>
            </div>
          </a>

          <!-- Email -->
          <a :href="`mailto:${contactInfo.email}`" class="contact-item">
            <div class="contact-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
                <polyline points="22,6 12,13 2,6"></polyline>
              </svg>
            </div>
            <div class="contact-text">
              <span class="contact-label">Email</span>
              <span class="contact-value">{{ contactInfo.email }}</span>
            </div>
          </a>

          <!-- Social Media -->
          <div class="social-section">
            <h4 class="social-title">Follow Us</h4>
            <div class="social-links">
              <!-- Instagram -->
              <a :href="contactInfo.instagram" target="_blank" rel="noopener noreferrer" class="social-link instagram">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
                  <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
                  <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
                </svg>
                <span>{{ contactInfo.instagramHandle }}</span>
              </a>

              <!-- TikTok -->
              <a :href="contactInfo.tiktok" target="_blank" rel="noopener noreferrer" class="social-link tiktok">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64 2.93 2.93 0 0 1 .88.13V9.4a6.84 6.84 0 0 0-1-.05A6.33 6.33 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1-.1z"/>
                </svg>
                <span>{{ contactInfo.tiktokHandle }}</span>
              </a>
            </div>
          </div>
        </div>

        <!-- Made in Uganda badge -->
        <div class="made-badge">
          <span class="badge-icon">🇺🇬</span>
          <span class="badge-text">Proudly Made in Uganda</span>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-brand">
          <span class="footer-logo">Lumora</span>
          <span class="footer-tagline">Handcrafted Luxury Candles</span>
        </div>
        
        <nav class="footer-nav">
          <a href="#home">Home</a>
          <a href="#story">About</a>
          <a href="#collections">Collections</a>
          <a href="#contact">Contact</a>
        </nav>

        <div class="footer-bottom">
          <p class="copyright">© {{ new Date().getFullYear() }} Lumora Scents. All rights reserved.</p>
          <p class="handmade">Handmade by Sue with ♥</p>
        </div>
      </div>
    </footer>
  </section>
</template>

<style scoped>
.contact-section {
  background: var(--color-cream);
}

.dark-line {
  height: 2px;
  background: var(--color-dark);
}

.contact-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 5rem 2rem;
  opacity: 0;
  transform: translateY(40px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.contact-container.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Branding Side */
.contact-branding {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.brand-logo {
  margin-bottom: 2rem;
}

.logo-image {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
}

.contact-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.5rem, 5vw, 3.5rem);
  font-weight: 500;
  color: var(--color-dark);
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.contact-message {
  font-family: 'Jost', sans-serif;
  font-size: 1.1rem;
  font-weight: 300;
  line-height: 1.8;
  color: var(--color-text);
  margin-bottom: 2rem;
}

.tagline {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.25rem;
  font-style: italic;
  color: var(--color-gold);
}

/* Contact Details Side */
.contact-details {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.contact-card {
  background: white;
  border-radius: 20px;
  padding: 2.5rem;
  box-shadow: 
    0 10px 40px rgba(0, 0, 0, 0.08),
    0 0 0 1px rgba(0, 0, 0, 0.03);
}

.card-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--color-olive);
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid var(--color-cream-dark);
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  margin-bottom: 0.75rem;
  border-radius: 12px;
  text-decoration: none;
  transition: all 0.3s ease;
}

.contact-item:hover {
  background: var(--color-cream);
  transform: translateX(5px);
}

.contact-icon {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-cream);
  border-radius: 12px;
  color: var(--color-olive);
  transition: all 0.3s ease;
}

.contact-item:hover .contact-icon {
  background: var(--color-olive);
  color: white;
}

.contact-text {
  display: flex;
  flex-direction: column;
}

.contact-label {
  font-family: 'Jost', sans-serif;
  font-size: 0.8rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--color-muted);
}

.contact-value {
  font-family: 'Jost', sans-serif;
  font-size: 1.1rem;
  font-weight: 400;
  color: var(--color-dark);
}

/* Social Section */
.social-section {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--color-cream-dark);
}

.social-title {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--color-muted);
  margin-bottom: 1rem;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem;
  border-radius: 50px;
  text-decoration: none;
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.3s ease;
}

.social-link.instagram {
  background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);
  color: white;
}

.social-link.instagram:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(225, 48, 108, 0.4);
}

.social-link.tiktok {
  background: var(--color-dark);
  color: white;
}

.social-link.tiktok:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
}

.social-link svg {
  width: 20px;
  height: 20px;
}

/* Made Badge */
.made-badge {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  padding: 1rem 1.5rem;
  background: var(--color-dark);
  border-radius: 50px;
  align-self: flex-start;
}

.badge-icon {
  font-size: 1.5rem;
}

.badge-text {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  color: var(--color-cream);
}

/* Footer */
.footer {
  background: var(--color-dark);
  padding: 3rem 2rem 2rem;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  text-align: center;
}

.footer-brand {
  margin-bottom: 2rem;
}

.footer-logo {
  display: block;
  font-family: 'Cormorant Garamond', serif;
  font-size: 2rem;
  font-weight: 600;
  color: var(--color-gold);
  margin-bottom: 0.5rem;
}

.footer-tagline {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  font-weight: 300;
  color: rgba(245, 241, 235, 0.6);
  letter-spacing: 0.1em;
}

.footer-nav {
  display: flex;
  justify-content: center;
  gap: 2.5rem;
  margin-bottom: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid rgba(245, 241, 235, 0.1);
}

.footer-nav a {
  font-family: 'Jost', sans-serif;
  font-size: 0.9rem;
  color: var(--color-cream);
  text-decoration: none;
  transition: color 0.3s ease;
}

.footer-nav a:hover {
  color: var(--color-gold);
}

.footer-bottom {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.copyright {
  font-family: 'Jost', sans-serif;
  font-size: 0.85rem;
  color: rgba(245, 241, 235, 0.5);
}

.handmade {
  font-family: 'Cormorant Garamond', serif;
  font-size: 0.95rem;
  font-style: italic;
  color: var(--color-gold);
}

/* Responsive */
@media (max-width: 1024px) {
  .contact-container {
    grid-template-columns: 1fr;
    gap: 3rem;
    text-align: center;
  }

  .contact-branding {
    align-items: center;
  }

  .made-badge {
    align-self: center;
  }

  .social-links {
    flex-direction: column;
  }
}

@media (max-width: 640px) {
  .contact-container {
    padding: 3rem 1rem;
  }

  .contact-card {
    padding: 1.5rem;
  }

  .contact-item {
    padding: 0.75rem;
  }

  .contact-icon {
    width: 45px;
    height: 45px;
  }

  .footer-nav {
    flex-wrap: wrap;
    gap: 1.5rem;
  }

  .logo-image {
    width: 80px;
    height: 80px;
  }
}
</style>
