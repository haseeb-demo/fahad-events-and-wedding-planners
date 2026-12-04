<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Fahad events and wedding planners',
  category: 'Caterer',
  categories: ['Caterer'],
  address: 'Ghori, Ghori town G 6 Markaz town, Islamabad, 44000, Pakistan',
  complete_address: {
    borough: 'Ghori town G 6 Markaz town',
    street: 'Ghori',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 334 8409798',
  web_site: '',
  latitude: 33.7184014,
  longitude: 73.08526119999999,
  timezone: 'Asia/Karachi',
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 Hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours']
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfT3TXTDVYCDMlhA3miAE3QSjST34BRdzjaSCe7-zvt0ewHxY_w0UADz6fa6tXMRAeHz3CoWCQn1eVxcP830vONQ0IKiH-p2SFAfZgS9QLxTjV5B-ZzWY0Wt7cmiYvL5BHMMoFWMM67Qec=w1200-k-no',
  link: 'https://www.google.com/maps/place/Fahad+events+and+wedding+planners/data=!4m7!3m6!1s0x38dfbf9f787888e3:0x894758c502425a26!8m2!3d33.7184014!4d73.0852612!16s%2Fg%2F11zxg4hqy8!19sChIJ44h4eJ-_3zgRJlpCAsVYR4k?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  place_id: 'ChIJ44h4eJ-_3zgRJlpCAsVYR4k'
}

useSeoMeta({
  title: 'Fahad events and wedding planners | Caterer in Islamabad',
  description: 'Professional event planning, wedding coordination, and catering services located in Islamabad, Pakistan. Open 24 hours.',
  ogTitle: 'Fahad events and wedding planners | Caterer in Islamabad',
  ogDescription: 'Professional event planning, wedding coordination, and catering services located in Islamabad, Pakistan. Open 24 hours.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Fahad events and wedding planners | Caterer in Islamabad',
  twitterDescription: 'Professional event planning, wedding coordination, and catering services located in Islamabad, Pakistan. Open 24 hours.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const brandStyles = {
  '--brand': '#b45309',
  '--brand-dark': '#92400e',
  '--brand-soft': '#fef3c7',
  '--brand-ink': '#78350f'
}

const mobileMenuOpen = ref(false)
const imageFailed = ref(false)

const cleanedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const embedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const currentDay = ref<string | null>(null)

onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    currentDay.value = null
  }
})

const handleImageError = () => {
  imageFailed.value = true
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandStyles">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-medium tracking-tight text-stone-900 hover:text-(--brand) transition-colors">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-600 hover:text-stone-900 hover:bg-stone-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="w-full flex items-center justify-center px-5 py-3 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-stone-900 text-white">
        <div class="absolute inset-0 z-0 opacity-40 mix-blend-overlay">
          <img
            v-if="!imageFailed"
            :src="business.thumbnail"
            :alt="`${business.title} – ${business.category}`"
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            @error="handleImageError"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/80 to-stone-950/40 z-0"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <UBadge variant="subtle" class="mb-6 bg-white/10 text-stone-200 border border-white/20 px-3 py-1 text-xs sm:text-sm tracking-wide uppercase">
              {{ business.category }} in Islamabad
            </UBadge>
            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-normal tracking-tight text-white mb-6 text-balance">
              {{ business.title }}
            </h1>
            <p class="text-lg sm:text-xl text-stone-300 font-light mb-10 max-w-2xl leading-relaxed text-pretty">
              Professional event management, comprehensive wedding planning, and tailored catering services based in {{ business.complete_address.borough || 'Islamabad' }}. Available around the clock to bring your vision to life.
            </p>
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
              <a
                :href="telLink"
                class="inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                Call +92 334 8409798
              </a>
              <a
                :href="directionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-medium text-white bg-white/10 hover:bg-white/20 border border-white/20 transition-all backdrop-blur-xs"
              >
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2" />
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start gap-4 p-2">
              <div class="p-3 rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Availability</p>
                <p class="text-base font-semibold text-stone-900">Open 24 Hours</p>
              </div>
            </div>
            <div class="flex items-center justify-center md:justify-start gap-4 p-2">
              <div class="p-3 rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Location</p>
                <p class="text-base font-semibold text-stone-900">{{ business.complete_address.city }}</p>
              </div>
            </div>
            <div class="flex items-center justify-center md:justify-start gap-4 p-2">
              <div class="p-3 rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-globe" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">Service Type</p>
                <p class="text-base font-semibold text-stone-900">Events & Catering</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">About Our Practice</span>
              <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 tracking-tight">
                Crafting memorable events and exquisite catering in Islamabad
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
                Fahad events and wedding planners specializes in full-scale event coordination and catering services. Based in Ghori Town, Islamabad, our team is dedicated to designing seamless celebrations, grand weddings, and private gatherings tailored to your precise preferences.
              </p>
              <p class="text-stone-600 text-base leading-relaxed">
                Operating 24 hours a day, we remain flexible and responsive to your scheduling needs, ensuring every detail is thoughtfully curated from concept to execution.
              </p>
              <div class="pt-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  Discuss your upcoming event <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden shadow-xl aspect-4/3 bg-stone-200">
                <img
                  v-if="!imageFailed"
                  :src="business.thumbnail"
                  :alt="`${business.title} showcase`"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-24 bg-white border-t border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16">
            <span class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Core Expertise</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 tracking-tight mt-2">
              Services & Specializations
            </h2>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200/80 hover:border-(--brand) transition-all">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900 mb-3">Wedding Planning</h3>
              <p class="text-stone-600 leading-relaxed">
                Complete wedding coordination from venue selection and thematic decoration to timeline management and flawless execution on your special day.
              </p>
            </div>
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200/80 hover:border-(--brand) transition-all">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-utensils" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900 mb-3">Professional Catering</h3>
              <p class="text-stone-600 leading-relaxed">
                Customized catering menus curated for private parties, corporate functions, and grand wedding receptions with top-tier culinary presentation.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-24 bg-stone-50 border-t border-stone-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 tracking-tight mt-2">
              Business Hours
            </h2>
            <p class="text-stone-600 mt-2">We are available around the clock to support your event planning needs.</p>
          </div>
          <div class="bg-white rounded-2xl shadow-xs border border-stone-200 overflow-hidden">
            <div class="divide-y divide-stone-200">
              <div
                v-for="(times, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between px-6 py-4 text-sm sm:text-base"
                :class="{ 'bg-(--brand-soft)/40 font-semibold': currentDay === day }"
              >
                <span class="text-stone-800 flex items-center gap-2">
                  {{ day }}
                  <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                </span>
                <span class="text-stone-600">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-24 bg-white border-t border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            <div class="lg:col-span-5 space-y-8">
              <div>
                <span class="text-xs uppercase tracking-widest text-(--brand-ink) font-semibold">Location & Contact</span>
                <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 tracking-tight mt-2">
                  Get in Touch
                </h2>
                <p class="text-stone-600 mt-3 leading-relaxed">
                  Reach out directly via phone or visit our location in Islamabad for a detailed consultation regarding your upcoming event.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Address</h3>
                    <p class="text-stone-600 mt-1 text-sm leading-relaxed">{{ cleanedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Phone</h3>
                    <p class="text-stone-600 mt-1 text-sm">
                      <a :href="telLink" class="hover:text-(--brand) transition-colors">{{ business.phone }}</a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call Now
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-stone-200 aspect-16/10 bg-stone-100">
                <iframe
                  :src="embedUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :title="`Map showing ${business.title}`"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-stone-800">
          <div class="md:col-span-6 space-y-4">
            <span class="font-serif text-xl text-white tracking-tight">{{ business.title }}</span>
            <p class="text-sm text-stone-400 max-w-md leading-relaxed">
              Professional event planning, wedding coordination, and catering services in Islamabad, Pakistan. Open 24 hours daily.
            </p>
          </div>
          <div class="md:col-span-3 space-y-3">
            <h4 class="text-xs uppercase tracking-wider text-stone-300 font-semibold">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div class="md:col-span-3 space-y-3">
            <h4 class="text-xs uppercase tracking-wider text-stone-300 font-semibold">Location & Map</h4>
            <p class="text-sm text-stone-400">{{ cleanedAddress }}</p>
            <p class="text-sm pt-2">
              <a
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="text-amber-500 hover:underline inline-flex items-center gap-1"
              >
                View on Google Maps <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </a>
            </p>
          </div>
        </div>
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Professional Caterer and Event Planner in Islamabad.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
