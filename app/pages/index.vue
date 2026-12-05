<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  definePageMeta 
} from '#imports'

/**
 * TECHNICAL CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

/**
 * DATA NORMALIZATION & NULL SAFETY
 */
const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanString(d.title) || 'Fahad Events and Wedding Planners',
    category: cleanString(d.category) || 'Caterer',
    categories: safeArray(d.categories),
    address: cleanString(d.address),
    completeAddress: d.complete_address || {},
    phone: cleanString(d.phone),
    website: cleanString(d.web_site),
    email: safeArray(d.emails)?.[0] || '',
    hours: d.open_hours || {},
    lat: safeNumber(d.latitude),
    lng: safeNumber(d.longitude || d.longtitude),
    thumbnail: d.thumbnail || '',
    images: safeArray(d.images),
    reviewsCount: safeNumber(d.review_count) || 0,
    rating: safeNumber(d.review_rating) || 0,
    timezone: d.timezone || 'Asia/Karachi',
    links: {
      maps: cleanString(d.link),
      booking: safeArray(d.reservations)?.[0]?.link || '',
      order: safeArray(d.order_online)?.[0]?.link || ''
    }
  }
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

/**
 * SEO & METADATA
 */
const pageTitle = computed(() => `${b.value.title} | Premium ${b.value.category} in Islamabad`)
const pageDesc = computed(() => {
  const city = b.value.completeAddress?.city || 'Islamabad'
  return `Fahad Events and Wedding Planners offers professional catering and event management services in ${city}. 24/7 service available for weddings and private parties.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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

/**
 * STRUCTURED DATA
 */
useSchemaOrg([
  {
    '@type': 'FoodEstablishment',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.completeAddress?.street,
      addressLocality: b.value.completeAddress?.city,
      postalCode: b.value.completeAddress?.postal_code,
      addressCountry: b.value.completeAddress?.country
    },
    geo: b.value.lat && b.value.lng ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    openingHours: 'Mo-Su 00:00-23:59' // Open 24/7 as per JSON
  }
])

/**
 * STATE MANAGEMENT
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

/**
 * METHODS
 */
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.email || 'fahadeventsplanner@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const navLinks = [
  { label: 'Services', to: '#services' },
  { label: 'About', to: '#about' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

const services = [
  { title: 'Wedding Planning', desc: 'Comprehensive coordination from decor to stage design for your special day.', icon: 'i-lucide-heart' },
  { title: 'Professional Catering', desc: 'Exquisite Pakistani and international menus tailored to your guest list.', icon: 'i-lucide-utensils' },
  { title: 'Corporate Events', desc: 'Seamless management for conferences, seminars, and business gatherings.', icon: 'i-lucide-briefcase' },
  { title: 'Birthday Celebrations', desc: 'Creative themes and catering for memorable birthday parties.', icon: 'i-lucide-cake' }
]
</script>

<template>
  <div class="min-h-dvh font-sans text-neutral-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#d4af37',
    '--brand-dark': '#b8860b',
    '--brand-soft': '#fcf8e3',
    '--brand-ink': '#8b6d00'
  }">
    
    <!-- HEADER -->
    <header class="fixed top-0 inset-x-0 z-50 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between" role="navigation">
        <a href="#hero" class="flex items-center gap-2 group outline-hidden" @click="closeMenu">
          <span class="text-xl font-bold tracking-tight text-neutral-900 group-hover:text-(--brand) transition-colors">
            Fahad<span class="text-(--brand-ink)">Events</span>
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-5 rounded-full"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-neutral-600 hover:text-neutral-900 outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-neutral-100 px-4 pt-2 pb-6 flex flex-col gap-4 shadow-xl">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to" 
            class="text-lg font-medium py-2 px-4 rounded-lg active:bg-neutral-50"
            @click="closeMenu"
          >
            {{ link.label }}
          </a>
          <div class="pt-4 px-4">
            <UButton 
              v-if="b.phone" 
              :to="`tel:${b.phone}`" 
              block 
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl"
            >
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- HERO -->
      <section id="hero" class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 lg:items-center">
            <div class="text-center lg:text-left">
              <UBadge variant="subtle" class="mb-4 rounded-full px-4 py-1 text-(--brand-ink) bg-(--brand-soft)">
                Professional Event Planners in Islamabad
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance leading-tight mb-6">
                Creating Moments That Last a <span class="text-(--brand-ink)">Lifetime</span>
              </h1>
              <p class="text-lg text-neutral-600 mb-8 max-w-xl mx-auto lg:mx-0 text-pretty">
                Experience world-class catering and seamless wedding planning. From intimate gatherings to grand celebrations, we handle every detail so you can enjoy your event.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton 
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-8 shadow-lg shadow-yellow-500/20"
                  to="#contact"
                >
                  Start Planning
                </UButton>
                <UButton 
                  v-if="b.phone" 
                  size="xl" 
                  variant="outline"
                  class="border-neutral-200 text-neutral-700 hover:bg-neutral-50 rounded-full px-8"
                  :to="`tel:${b.phone}`"
                >
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  Free Consultation
                </UButton>
              </div>
              
              <div class="mt-10 flex items-center justify-center lg:justify-start gap-4 text-sm text-neutral-500">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-8 rounded-full border-2 border-white bg-neutral-200" />
                </div>
                <span>Trusted by local families & businesses</span>
              </div>
            </div>

            <div class="relative lg:block">
              <div class="aspect-4/5 sm:aspect-video lg:aspect-square rounded-3xl overflow-hidden shadow-2xl relative">
                <img 
                  v-if="b.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
                <div v-else class="size-full bg-linear-to-br from-neutral-100 to-neutral-200 flex items-center justify-center">
                  <UIcon name="i-lucide-party-popper" class="size-24 text-neutral-300" />
                </div>
                <!-- Overlay badge -->
                <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur p-4 rounded-2xl border border-white/20 shadow-lg flex items-center gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-xl">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-neutral-900">Open 24/7</p>
                    <p class="text-xs text-neutral-500">Ready to serve at any hour</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-neutral-50 py-12 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-bold text-neutral-900 mb-1">24/7</p>
              <p class="text-sm text-neutral-500 font-medium uppercase tracking-wider">Service</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-neutral-900 mb-1">Islamabad</p>
              <p class="text-sm text-neutral-500 font-medium uppercase tracking-wider">Base</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-neutral-900 mb-1">Premium</p>
              <p class="text-sm text-neutral-500 font-medium uppercase tracking-wider">Catering</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-neutral-900 mb-1">Expert</p>
              <p class="text-sm text-neutral-500 font-medium uppercase tracking-wider">Planning</p>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-4">Our Signature Services</h2>
            <p class="text-lg text-neutral-600">We offer a full spectrum of event solutions designed to exceed expectations.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="p-8 rounded-3xl bg-white border border-neutral-100 shadow-sm hover:shadow-md transition-shadow group"
            >
              <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
              <p class="text-neutral-500 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT -->
      <section id="about" class="py-24 bg-neutral-900 text-white scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-video lg:aspect-square rounded-3xl overflow-hidden bg-neutral-800">
                <img 
                  v-if="b.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Events Atmosphere"
                  class="size-full object-cover opacity-60"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-(--brand) text-white p-8 rounded-3xl shadow-xl hidden sm:block">
                <p class="text-4xl font-bold mb-1">100%</p>
                <p class="text-xs uppercase tracking-widest font-semibold opacity-80">Dedication to Detail</p>
              </div>
            </div>

            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-6">Expertise in Every Detail</h2>
              <p class="text-lg text-neutral-400 mb-8 leading-relaxed">
                Located in Ghori Town, Islamabad, <span class="text-white font-semibold">{{ b.title }}</span> has established a reputation for excellence in the catering and event planning industry. 
              </p>
              
              <ul class="space-y-6">
                <li class="flex gap-4">
                  <div class="shrink-0 size-6 rounded-full bg-white/10 flex items-center justify-center mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-white">Always Available</h4>
                    <p class="text-neutral-400 text-sm">Operating 24/7 to meet your urgent event needs and planning sessions.</p>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="shrink-0 size-6 rounded-full bg-white/10 flex items-center justify-center mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-white">Custom Menus</h4>
                    <p class="text-neutral-400 text-sm">From traditional flavors to modern cuisine, our caterers craft meals that guests love.</p>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="shrink-0 size-6 rounded-full bg-white/10 flex items-center justify-center mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-white">Full-Service Management</h4>
                    <p class="text-neutral-400 text-sm">We handle the heavy lifting, from logistics to aesthetics, ensuring a stress-free host experience.</p>
                  </div>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & HOURS -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <!-- Map Side -->
            <div class="rounded-3xl overflow-hidden border border-neutral-100 shadow-xl bg-neutral-50 h-[400px] lg:h-[600px] relative">
              <iframe
                v-if="b.lat && b.lng"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACEME_NOT_NEEDED&q=${b.lat},${b.lng}&zoom=15`"
                class="size-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="size-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map-pin" class="size-16 text-neutral-200 mb-4" />
                <p class="text-neutral-500 font-medium">Located in {{ b.address || 'Islamabad, Pakistan' }}</p>
                <UButton v-if="b.links.maps" :to="b.links.maps" variant="link" class="mt-4 text-(--brand-ink)">View on Google Maps</UButton>
              </div>
            </div>

            <!-- Details Side -->
            <div>
              <h2 class="text-3xl font-bold text-neutral-900 mb-8">Visit or Contact Us</h2>
              
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 mb-1">Our Address</h3>
                    <p class="text-neutral-600 text-pretty leading-relaxed">
                      {{ b.address || 'Ghori Town, Islamabad, Pakistan' }}
                    </p>
                    <a v-if="b.links.maps" :href="b.links.maps" target="_blank" class="inline-flex items-center text-sm font-bold text-(--brand-ink) mt-2 hover:underline">
                      Get Directions <UIcon name="i-lucide-arrow-up-right" class="ml-1 size-3" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="shrink-0 size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 mb-1">Phone Number</h3>
                    <p class="text-neutral-600">{{ b.phone || '+92 334 8409798' }}</p>
                    <p class="text-xs text-neutral-400 mt-1">Available 24/7 for enquiries</p>
                  </div>
                </div>

                <div class="p-8 rounded-3xl bg-neutral-50 border border-neutral-100">
                  <h3 class="font-bold text-neutral-900 mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                    Opening Hours
                  </h3>
                  <div class="space-y-3">
                    <div 
                      v-for="(ranges, day) in b.hours" 
                      :key="day" 
                      class="flex justify-between text-sm py-1 border-b border-neutral-200/50 last:border-0"
                      :class="{'font-bold text-neutral-900': todayDay === day}"
                    >
                      <span>{{ day }}</span>
                      <span class="text-neutral-500" :class="{'text-(--brand-ink)': todayDay === day}">
                        {{ ranges[0] || 'Closed' }}
                      </span>
                    </div>
                    <div v-if="!Object.keys(b.hours).length" class="text-neutral-500 italic text-sm">
                      Open 24 hours every day.
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA MID -->
      <section class="py-20 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl sm:text-4xl font-extrabold mb-6">Ready to Plan Your Perfect Event?</h2>
          <p class="text-lg opacity-90 mb-10 max-w-2xl mx-auto">Join hundreds of happy families and corporate partners who trust us for their most important moments.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton to="#contact" size="xl" class="bg-white text-neutral-900 hover:bg-neutral-50 rounded-full px-10">
              Get a Quote
            </UButton>
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" variant="outline" class="border-white text-white hover:bg-white/10 rounded-full px-10">
              Call Us Directly
            </UButton>
          </div>
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-neutral-900 mb-4">Get in Touch</h2>
              <p class="text-neutral-600 mb-8">Fill out the form below and our event specialists will reach out to discuss your vision.</p>
              
              <div class="space-y-6">
                <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <h4 class="font-bold text-neutral-900 mb-2">Why choose us?</h4>
                  <ul class="text-sm text-neutral-600 space-y-2">
                    <li class="flex items-center gap-2">
                      <UIcon name="i-lucide-check" class="text-(--brand-ink) size-4" /> Customized planning for every budget
                    </li>
                    <li class="flex items-center gap-2">
                      <UIcon name="i-lucide-check" class="text-(--brand-ink) size-4" /> Experienced chefs and service staff
                    </li>
                    <li class="flex items-center gap-2">
                      <UIcon name="i-lucide-check" class="text-(--brand-ink) size-4" /> Reliable logistics and execution
                    </li>
                  </ul>
                </div>
              </div>
            </div>

            <!-- FORM -->
            <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-100 shadow-xl shadow-neutral-200/50">
              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'success'" class="p-6 bg-green-50 text-green-800 rounded-2xl border border-green-100" aria-live="polite">
                  <p class="font-bold mb-1">Your enquiry is ready!</p>
                  <p class="text-sm">Please send the draft message in your email app. If it didn't open, contact us at {{ b.phone }} or {{ b.email || 'fahadeventsplanner@example.com' }}.</p>
                  <UButton variant="link" class="mt-4 p-0 text-green-900" @click="formStatus = 'idle'">New Message</UButton>
                </div>

                <template v-else>
                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-neutral-700 ml-1">Full Name *</label>
                      <input 
                        v-model="form.name" 
                        id="name" 
                        type="text" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-3 focus:ring-(--brand-soft) outline-hidden transition-all bg-neutral-50/50"
                        placeholder="John Doe"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-neutral-700 ml-1">Email Address *</label>
                      <input 
                        v-model="form.email" 
                        id="email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-3 focus:ring-(--brand-soft) outline-hidden transition-all bg-neutral-50/50"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-neutral-700 ml-1">Phone (Optional)</label>
                    <input 
                      v-model="form.phone" 
                      id="phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-3 focus:ring-(--brand-soft) outline-hidden transition-all bg-neutral-50/50"
                      placeholder="+92 3XX XXXXXXX"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-neutral-700 ml-1">Your Requirements *</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-3 focus:ring-(--brand-soft) outline-hidden transition-all bg-neutral-50/50 resize-none"
                      placeholder="Tell us about your event date, guests, and vision..."
                    ></textarea>
                  </div>

                  <p class="text-xs text-neutral-400 ml-1">
                    This form opens your email app with your message ready to send.
                  </p>

                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl h-14"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email app...' : 'Send My Enquiry' }}
                  </UButton>
                </template>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-neutral-50 pt-20 pb-24 md:pb-12 border-t border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <span class="text-2xl font-bold tracking-tight text-neutral-900">
              Fahad<span class="text-(--brand-ink)">Events</span>
            </span>
            <p class="text-neutral-500 text-sm leading-relaxed max-w-xs">
              Professional catering and event planning services based in Islamabad, dedicated to making every occasion unique and memorable.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-neutral-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-neutral-500 hover:text-(--brand-ink) text-sm transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-neutral-900 mb-6">Contact info</h4>
            <ul class="space-y-4 text-sm text-neutral-500">
              <li class="flex gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5 text-(--brand-ink)" />
                {{ b.address || 'Ghori Town, Islamabad' }}
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 mt-0.5 text-(--brand-ink)" />
                {{ b.phone || '+92 334 8409798' }}
              </li>
              <li v-if="b.email" class="flex gap-2">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0 mt-0.5 text-(--brand-ink)" />
                {{ b.email }}
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-neutral-900 mb-6">Availability</h4>
            <p class="text-neutral-500 text-sm mb-2">We are open 24 hours a day, 7 days a week.</p>
            <UBadge class="bg-green-100 text-green-700 font-bold border-green-200">Open Always</UBadge>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-200 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-neutral-400">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div v-if="b.thumbnail" class="text-[10px] text-neutral-300 uppercase tracking-widest">
            Photo: Business Listing Thumbnail
          </div>
        </div>
      </div>
    </footer>

    <!-- STICKY ACTION BAR (MOBILE) -->
    <div class="md:hidden fixed bottom-6 inset-x-4 z-40">
      <div class="bg-neutral-900 text-white p-2 rounded-2xl shadow-2xl flex items-center gap-2 border border-white/10">
        <UButton 
          v-if="b.phone" 
          :to="`tel:${b.phone}`" 
          size="lg" 
          class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call
        </UButton>
        <UButton 
          v-if="b.links.maps" 
          :to="b.links.maps" 
          size="lg" 
          variant="ghost" 
          class="grow text-white hover:bg-white/10 font-bold rounded-xl"
        >
          <UIcon name="i-lucide-map" class="mr-2" />
          Map
        </UButton>
        <UButton 
          to="#contact" 
          size="lg" 
          variant="ghost" 
          class="p-3 text-white hover:bg-white/10 rounded-xl"
          aria-label="Contact Us"
        >
          <UIcon name="i-lucide-mail" class="size-6" />
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]" />
    </div>

    <!-- SKIP LINK -->
    <a href="#main" class="sr-only focus:not-sr-only fixed top-4 left-4 z-100 bg-(--brand) text-white px-4 py-2 rounded-lg">
      Skip to content
    </a>

  </div>
</template>

<style>
/* Smooth transition for hover effects */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
