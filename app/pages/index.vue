<script setup lang="ts">
/**
 * Sunnyside Roofing Co - Fresno, CA
 * Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Defensive Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Helper functions for data safety
const clean = (v: unknown): string => {
  if (typeof v !== 'string') return ''
  const trimmed = v.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

const safeArr = <T>(v: unknown): T[] => Array.isArray(v) ? v as T[] : []
const safeNum = (v: unknown): number | null => {
  if (v === null || v === undefined || v === '') return null
  const n = Number(v)
  return Number.isFinite(n) ? n : null
}

// Business facts
const title = computed(() => clean(b.value?.title) || 'Sunnyside Roofing Co')
const category = computed(() => clean(b.value?.category) || 'Roofing Contractor')
const phone = computed(() => clean(b.value?.phone))
const address = computed(() => clean(b.value?.address))
const city = computed(() => clean(b.value?.complete_address?.city) || 'Fresno')
const region = computed(() => clean(b.value?.complete_address?.state) || 'California')

// SEO & Metadata
const seoTitle = computed(() => `${title.value} | ${category.value} in ${city.value}, ${region.value}`)
const seoDesc = computed(() => {
  const base = `${title.value} provides professional ${category.value.toLowerCase()} services in ${city.value}.`
  return b.value?.description ? clean(b.value.description).slice(0, 150) : base
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: city.value,
      addressRegion: region.value,
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: 'US'
    },
    telephone: phone.value,
    image: clean(b.value?.thumbnail),
    geo: {
      latitude: safeNum(b.value?.latitude),
      longitude: safeNum(b.value?.longitude) || safeNum(b.value?.longtitude)
    }
  })
])

// --- Component State ---

const isMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Contact', href: '#contact' }
]

// --- Contact Form Logic ---

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const validateForm = () => {
  let isValid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) isValid = false
  return isValid
}

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  if (form.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  // Prepare mailto
  const recipient = b.value?.emails?.[0] || 'info@sunnysideroofing.com'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  // Redirect to mailto
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Dynamic Content Helpers ---

const businessImages = computed(() => {
  const imgs = safeArr<string>(b.value?.images)
  const thumb = clean(b.value?.thumbnail)
  const gallery = [...imgs]
  if (thumb && !gallery.includes(thumb)) gallery.unshift(thumb)
  return gallery.filter(url => url.startsWith('http')).slice(0, 9)
})

const reviewData = computed(() => {
  const reviews = safeArr<any>(b.value?.user_reviews)
  return reviews.filter(r => clean(r.Description) || clean(r.text_original)).slice(0, 6)
})

const hours = computed(() => b.value?.open_hours || null)

const mapsUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longtitude) || safeNum(b.value?.longitude)
  if (lat && lng) return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_IF_NEEDED&q=${lat},${lng}`
  if (address.value) return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_IF_NEEDED&q=${encodeURIComponent(address.value)}`
  return ''
})

const directionsUrl = computed(() => {
  if (address.value) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address.value)}`
  return ''
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100" 
       style="--brand: #1e3a8a; --brand-dark: #1e1b4b; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-home" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 truncate">{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="neutral" variant="solid" 
                   class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6 py-2 shadow-sm font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-slate-600" 
                :aria-expanded="isMenuOpen" 
                aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Navigation Drawer -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="isMenuOpen = false"
             class="text-lg font-medium text-slate-900 py-2 border-b border-slate-50 last:border-0">
            {{ link.name }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="lg" block class="bg-(--brand) text-white mt-4">
            Call {{ phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col lg:flex-row items-center gap-12">
          <div class="flex-1 text-center lg:text-left z-10">
            <UBadge color="neutral" variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) border-blue-100 rounded-full px-4 py-1.5 font-semibold">
              <UIcon name="i-lucide-shield-check" class="mr-1.5 size-4" />
              Professional {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
              Reliable Roofing Solutions in <span class="text-(--brand-ink)">{{ city }}</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 max-w-2xl mx-auto lg:mx-0 text-pretty">
              Sunnyside Roofing Co specializes in high-quality roofing and asphalt services. 
              Serving {{ city }}, {{ region }} with dedication and professional expertise.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :href="'#contact'" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-xl shadow-lg transition-all hover:-translate-y-0.5">
                Get a Free Quote
              </UButton>
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" variant="outline" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 rounded-xl">
                <UIcon name="i-lucide-phone" class="mr-2" />
                Contact Us
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="mt-12 flex items-center justify-center lg:justify-start gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="['size-5', i <= Math.round(b.review_rating) ? 'fill-current' : 'opacity-30']" />
              </div>
              <p class="text-sm text-slate-500 font-medium">
                Rated <span class="text-slate-900 font-bold">{{ b.review_rating }}/5</span> based on {{ b.review_count }} verified reviews
              </p>
            </div>
          </div>
          
          <div class="flex-1 w-full max-w-xl lg:max-w-none">
            <div class="relative rounded-3xl overflow-hidden shadow-2xl border-8 border-white bg-slate-100 aspect-4/3">
              <img v-if="businessImages[0]" :src="businessImages[0]" 
                   :alt="title" 
                   referrerpolicy="no-referrer"
                   class="w-full h-full object-cover"
                   fetchpriority="high"
                   decoding="async"
                   @error="(e: any) => e.target.style.display = 'none'">
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-50 text-slate-300">
                <UIcon name="i-lucide-home" class="size-24 opacity-20" />
              </div>
              <!-- Floating Badge -->
              <div class="absolute bottom-6 left-6 bg-white/95 backdrop-blur shadow-lg rounded-2xl p-4 hidden sm:block">
                <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Local Expert</p>
                <p class="text-slate-900 font-bold">{{ city }}, {{ region }}</p>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Decoration -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/2 w-96 h-96 bg-blue-50/50 rounded-full blur-3xl -z-10"></div>
        <div class="absolute bottom-0 left-0 translate-y-1/2 -translate-x-1/2 w-64 h-64 bg-slate-50 rounded-full blur-3xl -z-10"></div>
      </section>

      <!-- Business Highlights -->
      <section class="bg-slate-50 py-16 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-slate-400 text-xs font-bold uppercase tracking-widest mb-2">Location</p>
              <p class="text-slate-900 font-semibold">{{ city }}, CA</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-slate-400 text-xs font-bold uppercase tracking-widest mb-2">Category</p>
              <p class="text-slate-900 font-semibold">{{ category }}</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-slate-400 text-xs font-bold uppercase tracking-widest mb-2">Expertise</p>
              <p class="text-slate-900 font-semibold">Asphalt & Roofing</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-slate-400 text-xs font-bold uppercase tracking-widest mb-2">Availability</p>
              <p class="text-slate-900 font-semibold">Mon - Sat</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                   <div class="bg-slate-100 rounded-2xl aspect-square overflow-hidden shadow-sm">
                      <UIcon name="i-lucide-hammer" class="w-full h-full p-12 text-(--brand-ink) opacity-10" />
                   </div>
                   <div class="bg-(--brand) rounded-2xl aspect-video overflow-hidden shadow-md flex items-center justify-center">
                      <UIcon name="i-lucide-check-circle" class="size-12 text-white" />
                   </div>
                </div>
                <div class="space-y-4">
                  <div class="bg-(--brand-soft) rounded-2xl aspect-video overflow-hidden shadow-sm flex items-center justify-center">
                      <UIcon name="i-lucide-sun" class="size-12 text-(--brand-ink)" />
                  </div>
                  <div class="bg-slate-100 rounded-2xl aspect-square overflow-hidden shadow-sm">
                    <UIcon name="i-lucide-ruler" class="w-full h-full p-12 text-(--brand-ink) opacity-10" />
                  </div>
                </div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Established Local Roofing Specialists</h2>
              <p class="text-slate-600 leading-relaxed mb-6 text-pretty">
                Sunnyside Roofing Co is a dedicated roofing contractor serving the residential and commercial needs of {{ city }} and surrounding areas. We specialize in asphalt roofing and comprehensive contracting solutions designed to stand the test of time.
              </p>
              <p class="text-slate-600 leading-relaxed mb-10 text-pretty">
                Our approach is rooted in quality materials and professional integrity. We understand that your roof is your property's first line of defense, which is why we focus on durable solutions for every project.
              </p>
              
              <ul class="space-y-4 mb-8">
                <li v-for="item in ['Licensed & Insured Local Contractor', 'Specialists in Asphalt Roofing', 'Comprehensive Repair & Installation', 'Dedicated Customer Service']" 
                    :key="item" class="flex items-start gap-3">
                  <UIcon name="i-lucide-circle-check" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-700 font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Our Professional Services</h2>
            <p class="text-slate-600">Expert solutions for your home and business, delivered with professional care and quality materials.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-layers" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Asphalt Roofing</h3>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Expert installation and maintenance of asphalt roofing systems, providing a cost-effective and durable solution for your property.
              </p>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-amber-50 text-amber-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Roof Repairs</h3>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Prompt repair services for leaks, missing shingles, and general wear to extend the life of your existing roof and prevent water damage.
              </p>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-emerald-50 text-emerald-600 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-construction" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">General Contracting</h3>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Professional oversight for larger roofing projects and asphalt work, ensuring high standards of safety and workmanship.
              </p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton :href="'#contact'" color="neutral" variant="outline" class="rounded-full px-8 py-3 font-semibold">
              Inquire About Other Services
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="businessImages.length >= 3" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-bold text-slate-900 mb-4">Project Gallery</h2>
          <p class="text-slate-600 mb-12">Showcasing our recent work in {{ city }}.</p>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in businessImages" :key="idx" 
                 class="group relative aspect-square rounded-2xl overflow-hidden bg-slate-100">
              <img :src="img" :alt="`${title} Project ${idx + 1}`" 
                   loading="lazy"
                   referrerpolicy="no-referrer"
                   class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                   @error="(e: any) => e.target.parentElement.style.display = 'none'">
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between gap-6 mb-16">
            <div>
              <h2 class="text-3xl font-bold mb-4">Customer Feedback</h2>
              <p class="text-slate-400">Direct insights from our clients in {{ region }}.</p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-white/5 p-4 rounded-2xl border border-white/10">
              <div class="text-4xl font-black text-amber-400">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                   <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                          :class="['size-4', i <= Math.round(b.review_rating) ? 'fill-current' : 'opacity-20']" />
                </div>
                <div class="text-sm text-slate-400">{{ b.review_count }} Reviews</div>
              </div>
            </div>
          </div>

          <div v-if="reviewData.length > 0" class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviewData" :key="review.review_id" class="bg-white/5 border border-white/10 p-8 rounded-3xl">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" icon="i-lucide-user" class="border-2 border-white/10" />
                <div>
                  <p class="font-bold text-white">{{ review.Name || 'Client' }}</p>
                  <div class="flex text-amber-400">
                     <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                            :class="['size-3', i <= (review.Rating || 5) ? 'fill-current' : 'opacity-20']" />
                  </div>
                </div>
              </div>
              <p class="text-slate-300 leading-relaxed italic text-sm text-pretty mb-4">
                "{{ clean(review.text_original || review.Description) }}"
              </p>
              <p v-if="review.published_at" class="text-xs text-slate-500 font-medium">
                {{ new Date(review.published_at).toLocaleDateString() }}
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white/5 rounded-3xl border border-white/10">
            <p class="text-slate-400">We take all feedback seriously. Contact us to share your experience.</p>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="py-24 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white border border-slate-100 rounded-3xl shadow-xl overflow-hidden">
            <div class="bg-(--brand) p-8 text-white text-center">
              <UIcon name="i-lucide-clock" class="size-12 mb-4 mx-auto opacity-80" />
              <h2 class="text-2xl font-bold">Standard Operating Hours</h2>
              <p class="text-blue-100 mt-2">Available for quotes and service throughout the week.</p>
            </div>
            <div class="p-8">
              <div v-if="hours" class="space-y-4">
                <div v-for="(times, day) in hours" :key="day" 
                     :class="['flex items-center justify-between py-3 px-4 rounded-xl transition-colors', today === day ? 'bg-(--brand-soft) text-(--brand-ink) font-bold' : 'text-slate-600']">
                  <span class="flex items-center gap-3">
                    <UIcon v-if="today === day" name="i-lucide-calendar-check" class="size-5" />
                    {{ day }}
                  </span>
                  <span class="font-mono text-sm uppercase">{{ clean(times[0]) || 'Closed' }}</span>
                </div>
              </div>
              <p v-else class="text-center text-slate-500 italic">Please contact us directly for our current hours.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Get in Touch</h2>
              <p class="text-slate-600 mb-10 leading-relaxed text-pretty">
                Have questions about your roof or need a professional assessment? Reach out to Sunnyside Roofing Co today. We are ready to assist you with reliable advice and professional quotes.
              </p>
              
              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-5">
                  <div class="size-12 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone-call" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase mb-1">Call Our Office</p>
                    <a :href="`tel:${phone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="address" class="flex items-start gap-5">
                  <div class="size-12 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase mb-1">Our Location</p>
                    <p class="text-lg font-bold text-slate-900">{{ address }}</p>
                    <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="text-sm font-medium text-(--brand-ink) hover:underline mt-1 block">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-5">
                  <div class="size-12 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase mb-1">Service Area</p>
                    <p class="text-lg font-bold text-slate-900">{{ city }} and Surrounding Areas</p>
                  </div>
                </div>
              </div>

              <!-- Mini Map / Image placeholder -->
              <div v-if="mapsUrl" class="mt-12 rounded-3xl overflow-hidden border border-slate-200 shadow-md h-64 bg-slate-100">
                <iframe
                  :src="mapsUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 text-sm mb-8">This form opens your email app with your message ready to send.</p>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-5">
                <!-- Honeypot -->
                <div class="sr-only">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="name" class="text-sm font-semibold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                           class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                           placeholder="John Doe">
                    <p v-if="formErrors.name" class="text-xs text-red-500">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-1.5">
                    <label for="email" class="text-sm font-semibold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                           class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                           placeholder="john@example.com">
                    <p v-if="formErrors.email" class="text-xs text-red-500">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="tel" class="text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                  <input id="tel" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                         class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                         placeholder="(555) 000-0000">
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="text-sm font-semibold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" rows="5" required maxlength="2000"
                            class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                            placeholder="Tell us about your project..."></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500">{{ formErrors.message }}</p>
                </div>

                <div class="pt-4">
                  <UButton type="submit" size="xl" block 
                           :loading="formStatus === 'sending'"
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg">
                    <span v-if="formStatus === 'idle'">Send Enquiry</span>
                    <span v-else-if="formStatus === 'success'">Email Prepared!</span>
                    <span v-else>Processing...</span>
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="bg-emerald-50 text-emerald-700 p-4 rounded-xl text-sm border border-emerald-100 mt-4">
                  <p class="font-bold mb-1 flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" />
                    Success!
                  </p>
                  Your email application should have opened. If it didn't, please email us directly at {{ b?.emails?.[0] || 'info@sunnysideroofing.com' }}.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="phone || hours || address" class="py-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-if="category" class="group bg-white border border-slate-100 rounded-2xl overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 text-lg font-bold text-slate-900 cursor-pointer list-none">
                What roofing services do you provide?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                As a specialized {{ category }}, we focus on asphalt roofing installations, general contracting for roofing projects, and comprehensive repairs throughout {{ city }}.
              </div>
            </details>

            <details v-if="address" class="group bg-white border border-slate-100 rounded-2xl overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 text-lg font-bold text-slate-900 cursor-pointer list-none">
                Where is Sunnyside Roofing Co located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are located at {{ address }} in {{ city }}, {{ region }}. We primarily serve the local community and surrounding neighborhoods with professional roofing solutions.
              </div>
            </details>

            <details v-if="hours" class="group bg-white border border-slate-100 rounded-2xl overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 text-lg font-bold text-slate-900 cursor-pointer list-none">
                When are you open for consultations?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Our standard hours are Monday through Friday from 7 AM to 5 PM, and Saturday from 7 AM to 11 AM. We are closed on Sundays.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <span class="font-bold text-2xl tracking-tight">{{ title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm text-sm leading-relaxed mb-8">
              Sunnyside Roofing Co is your trusted partner for high-quality asphalt roofing and contracting services in {{ city }}, {{ region }}. 
              Built on reliability and dedicated service.
            </p>
            <div v-if="phone" class="flex gap-4">
              <a :href="`tel:${phone}`" class="size-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a v-if="directionsUrl" :href="directionsUrl" target="_blank" class="size-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 text-lg">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-white transition-colors text-sm font-medium">
                  {{ link.name }}
                </a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 text-lg">Business Details</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-500" />
                <span>{{ address || city + ', ' + region }}</span>
              </li>
              <li v-if="phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-slate-500" />
                <span>{{ phone }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0 text-slate-500" />
                <span>Mon-Fri: 7AM–5PM<br>Sat: 7AM–11AM</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium text-slate-500 uppercase tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>{{ category }}</span>
            <span>{{ city }}, {{ region }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] px-4 py-3 pb-[env(safe-area-inset-bottom,12px)]">
      <div class="flex gap-3">
        <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="flex-1 bg-(--brand) text-white rounded-xl py-4">
          <UIcon name="i-lucide-phone-call" class="mr-2" />
          Call Now
        </UButton>
        <UButton v-if="directionsUrl" :href="directionsUrl" target="_blank" size="xl" variant="outline" class="flex-1 border-slate-200 text-slate-900 rounded-xl py-4">
          <UIcon name="i-lucide-map" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #1e1b4b;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
}

.text-pretty {
  text-wrap: pretty;
}

.text-balance {
  text-wrap: balance;
}

/* Hide scrollbar on mobile menu */
nav details summary::-webkit-details-marker {
  display: none;
}
</style>
</template>
</template>
