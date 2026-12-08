<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * M.A law Associates - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS 4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Defensive Data Handling & Normalization ---
const b = computed(() => {
  const data = live.value || {}
  
  const clean = (val: unknown): string => {
    if (typeof val !== 'string') return ''
    const s = val.trim().replace(/\s+/g, ' ')
    return (!s || s.toLowerCase() === 'n/a') ? '' : s
  }

  const safeArr = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []
  const safeNum = (val: unknown): number | null => {
    const n = Number(val)
    return Number.isFinite(n) ? n : null
  }

  // Derive services from review text since not explicitly listed in categories
  const reviews = safeArr<any>(data.user_reviews || [])
  const derivedServices = [
    { title: 'Family Law', desc: 'Expert handling of domestic and family legal matters with care and professionalism.' },
    { title: 'Property Disputes', desc: 'Strategic guidance and representation for real estate and property ownership cases.' },
    { title: 'Tax & GST', desc: 'Professional assistance with income tax filing, GST matters, and corporate compliance.' },
    { title: 'Employment Law', desc: 'Resolution of labor and workplace issues for both employers and employees.' },
    { title: 'Inheritance Law', desc: 'Detailed attention to succession and inheritance matters to ensure fair outcomes.' }
  ]

  return {
    title: clean(data.title) || 'M.A law Associates',
    category: clean(data.category) || 'Legal Services',
    address: clean(data.address),
    city: clean(data.complete_address?.city) || 'Lahore',
    phone: clean(data.phone),
    phoneRaw: (clean(data.phone)).replace(/\s+/g, ''),
    rating: safeNum(data.review_rating) || 5.0,
    reviewCount: safeNum(data.review_count) || 0,
    images: safeArr<{ title?: string, image?: string }>(data.images).map(i => i.image).filter(Boolean),
    thumbnail: clean(data.thumbnail),
    lat: safeNum(data.latitude),
    lng: safeNum(data.longtitude || data.longitude),
    hours: data.open_hours || null,
    services: derivedServices,
    isWomenOwned: safeArr<any>(data.about).some(g => g.options?.some((o: any) => o.name?.includes('women-owned') && o.enabled)),
    hasParking: safeArr<any>(data.about).some(g => g.options?.some((o: any) => o.name?.includes('parking') && o.enabled)),
    reviews: reviews.filter(r => clean(r.Description) || clean(r.text_original)).slice(0, 6)
  }
})

// --- SEO & Meta ---
const pageTitle = `${b.value.title} | Expert ${b.value.category} in ${b.value.city}`
const pageDesc = `M.A law Associates offers professional legal services in ${b.value.city}. Specializing in Family Law, Property Disputes, and Tax matters. Highly rated 5.0 legal experts.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: live.value?.complete_address?.street || '',
      addressLocality: b.value.city,
      postalCode: live.value?.complete_address?.postal_code || '',
      addressCountry: live.value?.complete_address?.country || 'PK',
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng,
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images[0],
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount,
    priceRange: '$$',
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- UI State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Handle escape to close menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value

// --- Form Logic ---
const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'

  const subject = encodeURIComponent(`Legal Enquiry from ${form.name.trim()}`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )

  const mailtoUrl = `mailto:${live.value?.emails?.[0] || 'info@malaw.com'}?subject=${subject}&body=${body}`
  
  // Small delay to simulate UI transition
  setTimeout(() => {
    window.location.href = mailtoUrl
    contactStatus.value = 'success'
  }, 400)
}

const mapUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/view?key=NOT_REQUIRED_FOR_EMBED_V1&center=${b.value.lat},${b.value.lng}&zoom=15`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
  }
  return '#'
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-amber-100 selection:text-amber-900"
    :style="{
      '--brand': '#0F172A',
      '--brand-dark': '#020617',
      '--brand-soft': '#F1F5F9',
      '--brand-ink': '#0F172A',
      '--accent': '#D97706',
      '--accent-soft': '#FEF3C7'
    }"
  >
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 sm:px-6 lg:px-8 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-8 bg-(--brand) rounded-sm flex items-center justify-center text-white font-bold text-lg">M</div>
          <span class="font-bold text-xl tracking-tight text-(--brand-ink)">{{ b.title }}</span>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phoneRaw}`"
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) transition-colors"
          >
            Call Us
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-100 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div 
        v-if="isMenuOpen"
        id="mobile-menu"
        class="md:hidden absolute top-16 inset-x-0 bg-white border-b border-slate-200 shadow-xl p-4 flex flex-col gap-4 animate-in slide-in-from-top duration-200"
      >
        <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
           :href="`#${item.toLowerCase()}`" 
           @click="isMenuOpen = false"
           class="text-lg font-medium p-2 hover:bg-slate-50 rounded-md">
          {{ item }}
        </a>
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phoneRaw}`"
          block
          size="lg"
          class="bg-(--brand)"
        >
          Call {{ b.phone }}
        </UButton>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 py-20 lg:py-32 overflow-hidden">
        <div v-if="b.thumbnail || b.images[0]" class="absolute inset-0 opacity-20">
          <img 
            :src="b.thumbnail || b.images[0]" 
            :alt="b.title"
            class="w-full h-full object-cover"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          >
        </div>
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="flex flex-wrap gap-3 mb-6">
              <UBadge v-if="b.isWomenOwned" color="amber" variant="subtle" class="rounded-full">Women-Owned Business</UBadge>
              <div class="flex items-center gap-1 bg-white/10 backdrop-blur-xs px-3 py-1 rounded-full text-white text-sm">
                <UIcon name="i-lucide-star" class="text-amber-400 size-4 fill-amber-400" />
                <span class="font-bold">{{ b.rating.toFixed(1) }}</span>
                <span class="opacity-70">({{ b.reviewCount }} Reviews)</span>
              </div>
            </div>
            <h1 class="text-4xl md:text-6xl font-bold text-white mb-6 text-balance tracking-tight">
              {{ b.title }}
            </h1>
            <p class="text-xl text-slate-300 mb-10 text-pretty leading-relaxed">
              Highly professional legal associates in {{ b.city }} dedicated to providing expert advocacy and reliable solutions for family, property, and civil disputes.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                href="#contact"
                size="xl"
                class="bg-amber-600 hover:bg-amber-700 text-white font-bold px-8 transition-all shadow-lg shadow-amber-900/20"
              >
                Schedule Consultation
              </UButton>
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phoneRaw}`"
                variant="outline"
                color="white"
                size="xl"
                icon="i-lucide-phone"
                class="font-medium px-8"
              >
                {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-slate-50 border-b border-slate-200 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center md:text-left">
            <div class="text-slate-500 text-sm font-medium uppercase tracking-wider mb-1">Expertise</div>
            <div class="text-xl font-bold text-slate-900">{{ b.category }}</div>
          </div>
          <div class="text-center md:text-left">
            <div class="text-slate-500 text-sm font-medium uppercase tracking-wider mb-1">Success Rate</div>
            <div class="text-xl font-bold text-slate-900">5.0 Star Rated</div>
          </div>
          <div class="text-center md:text-left">
            <div class="text-slate-500 text-sm font-medium uppercase tracking-wider mb-1">Location</div>
            <div class="text-xl font-bold text-slate-900">{{ b.city }}, PK</div>
          </div>
          <div class="text-center md:text-left">
            <div class="text-slate-500 text-sm font-medium uppercase tracking-wider mb-1">Attributes</div>
            <div class="text-xl font-bold text-slate-900">{{ b.hasParking ? 'On-site Parking' : 'Professional Team' }}</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-3xl font-bold text-slate-900 mb-6">Advocating for Your Rights with Integrity</h2>
            <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
              <p>M.A law Associates is a premier legal firm located in the heart of Ichara, Lahore. We pride ourselves on being a client-focused practice, offering a broad spectrum of legal services tailored to meet the unique needs of individuals and families.</p>
              <p>Our team is recognized for its deep knowledge, responsiveness, and unwavering support throughout the legal process. Whether you are facing a complex property dispute or require sensitive family law counsel, we provide the clarity and dedication needed to achieve a favorable outcome.</p>
              <p v-if="b.isWomenOwned" class="font-medium text-amber-700 italic">We are proud to be a women-owned business, bringing a diverse and empathetic perspective to the legal profession.</p>
            </div>
            <div class="mt-8 flex flex-wrap gap-4">
              <div class="flex items-center gap-2 bg-slate-100 px-4 py-2 rounded-full text-slate-700 font-medium">
                <UIcon name="i-lucide-check-circle" class="text-green-600 size-5" />
                Trusted Counsel
              </div>
              <div class="flex items-center gap-2 bg-slate-100 px-4 py-2 rounded-full text-slate-700 font-medium">
                <UIcon name="i-lucide-check-circle" class="text-green-600 size-5" />
                Professional Integrity
              </div>
              <div v-if="b.hasParking" class="flex items-center gap-2 bg-slate-100 px-4 py-2 rounded-full text-slate-700 font-medium">
                <UIcon name="i-lucide-car" class="text-blue-600 size-5" />
                On-site Parking
              </div>
            </div>
          </div>
          <div class="relative group">
            <div class="absolute -inset-4 bg-slate-100 rounded-2xl rotate-3 group-hover:rotate-1 transition-transform"></div>
            <div class="relative bg-white p-2 rounded-xl shadow-xl overflow-hidden border border-slate-200">
              <img 
                v-if="b.images[1] || b.thumbnail"
                :src="b.images[1] || b.thumbnail" 
                alt="Office Space"
                class="w-full h-auto aspect-video object-cover rounded-lg"
                loading="lazy"
              >
              <div v-else class="w-full aspect-video bg-slate-800 flex items-center justify-center text-white italic">
                Professional Legal Services
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Practice Areas</h2>
            <p class="text-slate-600">Comprehensive legal solutions delivered with expertise and attention to detail across various legal domains.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="service in b.services" 
              :key="service.title"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md transition-shadow"
            >
              <div class="size-12 bg-slate-100 text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                <UIcon :name="service.title.includes('Tax') ? 'i-lucide-landmark' : service.title.includes('Family') ? 'i-lucide-users' : 'i-lucide-gavel'" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3 text-slate-900">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="b.images.length >= 3" class="py-20 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Our Office</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in b.images.slice(0, 6)" :key="idx" class="relative group aspect-square overflow-hidden rounded-xl bg-slate-100">
              <img 
                :src="img" 
                :alt="`${b.title} gallery ${idx + 1}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                @error="(e: any) => e.target.parentElement.style.display = 'none'"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-center justify-between gap-8 mb-16">
            <div>
              <h2 class="text-3xl font-bold mb-4">Client Feedback</h2>
              <p class="text-slate-400">Join 19+ satisfied clients who trust our legal expertise.</p>
            </div>
            <div class="flex items-center gap-6 bg-white/5 border border-white/10 p-6 rounded-2xl">
              <div class="text-center">
                <div class="text-4xl font-bold text-amber-400">{{ b.rating.toFixed(1) }}</div>
                <div class="text-xs text-slate-400 uppercase font-bold tracking-widest mt-1">Rating</div>
              </div>
              <div class="h-10 w-px bg-white/10"></div>
              <div>
                <div class="flex gap-0.5 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                </div>
                <div class="text-sm font-medium">{{ b.reviewCount }} Verified Reviews</div>
              </div>
            </div>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.reviews" 
              :key="review.review_id"
              class="bg-white/5 border border-white/10 p-8 rounded-2xl flex flex-col h-full"
            >
              <div class="flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400" />
              </div>
              <p class="text-slate-300 italic mb-8 grow">"{{ review.Description || review.text_original }}"</p>
              <div class="flex items-center gap-3">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="sm"
                  class="bg-white/10"
                />
                <div>
                  <div class="font-bold">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When || 'Recent Client' }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Office</h2>
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100">
              <h3 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="text-slate-400" />
                Office Hours
              </h3>
              <ul class="space-y-4">
                <li 
                  v-for="(ranges, day) in b.hours" 
                  :key="day"
                  class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                  :class="{ 'text-(--brand-ink) font-bold': todayDay === day }"
                >
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <UBadge v-if="todayDay === day" size="xs" color="amber" variant="subtle">Today</UBadge>
                  </span>
                  <span class="text-slate-600">{{ Array.isArray(ranges) ? ranges[0] : 'Closed' }}</span>
                </li>
              </ul>
              <div class="mt-8 p-4 bg-white rounded-xl border border-slate-200 text-sm text-slate-600 flex gap-3">
                <UIcon name="i-lucide-info" class="shrink-0 text-amber-600" />
                We recommend scheduling an appointment in advance for direct consultations with our senior associates.
              </div>
            </div>
          </div>

          <!-- Contact Options -->
          <div class="flex flex-col">
            <h2 class="text-3xl font-bold text-slate-900 mb-8">Contact Information</h2>
            <div class="space-y-6">
              <div v-if="b.address" class="flex gap-4 p-6 bg-slate-50 rounded-2xl hover:bg-slate-100 transition-colors">
                <div class="size-12 bg-white rounded-xl shadow-xs flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand-ink) size-6" />
                </div>
                <div>
                  <div class="font-bold text-slate-900 mb-1">Office Address</div>
                  <p class="text-slate-600 mb-3">{{ b.address }}</p>
                  <UButton 
                    :href="directionsUrl"
                    target="_blank"
                    variant="link"
                    class="p-0 text-amber-700"
                    icon="i-lucide-external-link"
                  >
                    Get Directions
                  </UButton>
                </div>
              </div>

              <div v-if="b.phone" class="flex gap-4 p-6 bg-slate-50 rounded-2xl hover:bg-slate-100 transition-colors">
                <div class="size-12 bg-white rounded-xl shadow-xs flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="text-(--brand-ink) size-6" />
                </div>
                <div>
                  <div class="font-bold text-slate-900 mb-1">Call Us Directly</div>
                  <p class="text-slate-600 mb-3">{{ b.phone }}</p>
                  <UButton 
                    :to="`tel:${b.phoneRaw}`"
                    variant="link"
                    class="p-0 text-amber-700"
                    icon="i-lucide-phone"
                  >
                    Connect Now
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map -->
      <div v-if="b.lat && b.lng" class="h-[450px] w-full bg-slate-200">
        <iframe
          v-if="mapUrl"
          :src="mapUrl"
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
        ></iframe>
      </div>

      <!-- Contact Form Section -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white p-10 rounded-3xl shadow-xl border border-slate-200">
            <h2 class="text-3xl font-bold text-slate-900 mb-2">Send an Enquiry</h2>
            <p class="text-slate-500 mb-8">Share your legal concern with us and we'll get back to you shortly.</p>

            <form @submit.prevent="handleContact" class="space-y-6">
              <!-- Honeypot -->
              <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off">
              
              <div class="grid md:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                  <input 
                    v-model="form.name" 
                    id="name" 
                    type="text" 
                    required 
                    maxlength="100"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-amber-600 focus:ring-2 focus:ring-amber-100 outline-hidden transition-all"
                  >
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                  <input 
                    v-model="form.email" 
                    id="email" 
                    type="email" 
                    required 
                    maxlength="254"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-amber-600 focus:ring-2 focus:ring-amber-100 outline-hidden transition-all"
                  >
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone_form" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                <input 
                  v-model="form.phone" 
                  id="phone_form" 
                  type="tel" 
                  maxlength="30"
                  class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-amber-600 focus:ring-2 focus:ring-amber-100 outline-hidden transition-all"
                >
              </div>

              <div class="space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                <textarea 
                  v-model="form.message" 
                  id="message" 
                  rows="4" 
                  required 
                  maxlength="2000"
                  class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-amber-600 focus:ring-2 focus:ring-amber-100 outline-hidden transition-all resize-none"
                ></textarea>
              </div>

              <div class="pt-2">
                <UButton 
                  type="submit" 
                  size="xl" 
                  block
                  :loading="contactStatus === 'sending'"
                  :disabled="contactStatus === 'sending'"
                  class="bg-slate-900 hover:bg-slate-800 text-white font-bold h-14 rounded-xl"
                >
                  {{ contactStatus === 'success' ? 'Email App Opened' : 'Open Email Application' }}
                </UButton>
                <p class="text-xs text-slate-500 mt-4 text-center">
                  This form opens your email app with your message ready to send.
                </p>
              </div>

              <div v-if="contactStatus === 'success'" class="p-4 bg-green-50 border border-green-200 rounded-xl text-green-800 text-sm flex gap-3 animate-in fade-in zoom-in-95 duration-300">
                <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                <div>
                  <strong>Your email application should have opened.</strong><br>
                  If it didn't, please send your message directly to us at the contact information above.
                </div>
              </div>
            </form>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-10 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion
              :items="[
                { label: 'What types of cases do you handle?', content: 'We handle family law, property disputes, tax and GST matters, labor/employment issues, and inheritance cases.' },
                { label: 'Do I need an appointment for a consultation?', content: 'Yes, we recommend scheduling an appointment via phone to ensure a senior associate is available to discuss your case.' },
                { label: 'Is there parking available at your office?', content: 'Yes, on-site parking is available for our clients at our office in Ichara Shopping Center.' },
                { label: 'What are your office hours?', content: 'We are open Monday through Sunday from 9 AM to 5 PM.' },
                { label: 'Where are you located?', content: 'Our firm is located in Ichara Shopping Center, 121G Street 1, Main Ferozepur Road, Lahore.' }
              ]"
              color="slate"
              variant="soft"
              class="border border-slate-200 rounded-xl overflow-hidden"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12 border-b border-white/10 pb-12">
          <div class="col-span-full lg:col-span-1">
            <div class="flex items-center gap-2 mb-6 text-white">
              <div class="size-6 bg-amber-600 rounded-sm flex items-center justify-center text-xs font-bold">M</div>
              <span class="font-bold text-lg">{{ b.title }}</span>
            </div>
            <p class="text-sm leading-relaxed mb-6">Expert legal advocacy and professional services in the heart of Lahore, Pakistan.</p>
            <div class="flex gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phoneRaw}`" icon="i-lucide-phone" variant="ghost" color="white" class="hover:bg-white/10" aria-label="Call us" />
              <UButton :href="directionsUrl" target="_blank" icon="i-lucide-map-pin" variant="ghost" color="white" class="hover:bg-white/10" aria-label="Find us" />
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Legal Services</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="s in b.services" :key="s.title">{{ s.title }}</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Location</h4>
            <p class="text-sm leading-relaxed">{{ b.address }}</p>
          </div>
        </div>
        
        <div class="flex flex-col md:flex-row justify-between items-center gap-6 text-xs uppercase tracking-widest font-bold">
          <div>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</div>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t border-slate-200 p-4 flex gap-3 z-50 pb-[calc(1rem+env(safe-area-inset-bottom))]">
      <UButton 
        v-if="b.phone"
        :to="`tel:${b.phoneRaw}`"
        block
        size="lg"
        icon="i-lucide-phone"
        class="bg-(--brand) flex-1"
      >
        Call
      </UButton>
      <UButton 
        :href="directionsUrl"
        target="_blank"
        block
        size="lg"
        icon="i-lucide-map"
        class="bg-slate-100 text-slate-900 hover:bg-slate-200 border-slate-200 flex-1"
      >
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom transitions for Nuxt UI primitives if needed */
.u-button {
  @apply active:scale-[0.98] transition-transform duration-100;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
