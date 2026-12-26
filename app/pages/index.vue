<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a' || trimmed.toLowerCase() === 'null' || trimmed.toLowerCase() === 'undefined') {
    return ''
  }
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth with fallbacks
const b = computed(() => {
  const d = live.value || {}
  return {
    title: cleanString(d.title) || 'Sunnyside Roofing Co',
    category: cleanString(d.category) || 'Roofing contractor',
    categories: safeArray(d.categories).map(c => cleanString(c)).filter(Boolean),
    address: cleanString(d.address) || '2654 E Warner Ave, Fresno, CA 93710',
    complete_address: {
      street: cleanString(d.complete_address?.street),
      city: cleanString(d.complete_address?.city),
      state: cleanString(d.complete_address?.state),
      postal_code: cleanString(d.complete_address?.postal_code),
      country: cleanString(d.complete_address?.country)
    },
    phone: cleanString(d.phone),
    latitude: safeNumber(d.latitude),
    longitude: safeNumber(d.longitude ?? d.longtitude),
    timezone: cleanString(d.timezone) || 'America/Los_Angeles',
    open_hours: d.open_hours || {},
    review_count: safeNumber(d.review_count) || 0,
    review_rating: safeNumber(d.review_rating) || 0,
    thumbnail: cleanString(d.thumbnail),
    images: safeArray(d.images).map(i => cleanString(i)).filter(Boolean),
    user_reviews: safeArray(d.user_reviews || d.user_reviews_extended)
  }
})

// State
const isMenuOpen = ref(false)
const currentYear = new Date().getFullYear()
const mounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(new Date())
  } catch {
    todayDay.value = days[new Date().getDay()]
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && isMenuOpen.value) isMenuOpen.value = false
  })
})

// Derived business facts
const businessTitle = computed(() => b.value.title)
const phoneClean = computed(() => b.value.phone.replace(/\D/g, ''))
const hasImages = computed(() => b.value.images.length > 0 || b.value.thumbnail)
const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail && !imgs.includes(b.value.thumbnail)) imgs.unshift(b.value.thumbnail)
  // Also include review images if available
  const reviewImgs = b.value.user_reviews.flatMap(r => safeArray(r.Images)).map(i => cleanString(i)).filter(Boolean)
  return [...new Set([...imgs, ...reviewImgs])].slice(0, 9)
})

const mapsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const mapEmbedUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://maps.google.com/maps?q=${b.value.latitude},${b.value.longitude}&z=15&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(b.value.address)}&z=15&output=embed`
})

// Contact Form
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.phone ? 'sunnysideroofingco@gmail.com' : 'contact@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// SEO
useSeoMeta({
  title: `${b.value.title} | ${b.value.category} in ${b.value.complete_address.city || 'Fresno'}`,
  description: `Professional ${b.value.category} services in ${b.value.address}. Sunnyside Roofing Co offers reliable roofing and asphalt solutions with a commitment to quality.`,
  ogTitle: b.value.title,
  ogDescription: `Expert ${b.value.category} serving ${b.value.complete_address.city}. High-quality roofing and asphalt services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address.street,
      addressLocality: b.value.complete_address.city,
      addressRegion: b.value.complete_address.state,
      postalCode: b.value.complete_address.postal_code,
      addressCountry: b.value.complete_address.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || undefined,
    priceRange: '$$'
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-stone-900 selection:bg-orange-100 selection:text-orange-900 scroll-smooth"
       :style="{ '--brand': '#ea580c', '--brand-dark': '#c2410c', '--brand-soft': '#fff7ed', '--brand-ink': '#9a3412' }">
    
    <!-- 1. Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-8 sm:size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-home" class="size-5 sm:size-6" />
          </div>
          <span class="text-lg sm:text-xl font-bold tracking-tight text-stone-900">{{ businessTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-stone-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold shadow-xs hover:bg-(--brand-dark) transition-all">
            Get a Quote
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 rounded-lg text-stone-600 hover:bg-stone-100 transition-colors"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle navigation menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 right-0 bg-white border-b border-stone-200 shadow-xl overflow-hidden">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
               @click="isMenuOpen = false"
               class="block px-4 py-3 rounded-xl text-base font-medium text-stone-900 hover:bg-stone-50 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
            <div class="pt-4 px-4">
              <a href="#contact" @click="isMenuOpen = false"
                 class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-bold shadow-sm active:scale-95 transition-all">
                Get a Quote
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative overflow-hidden pt-8 sm:pt-16 pb-20 sm:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge v-if="b.category" color="orange" variant="subtle" size="lg" class="mb-6 rounded-full px-4 py-1.5 uppercase tracking-widest text-[10px] font-bold">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-stone-900 tracking-tight text-balance leading-[1.1] mb-6">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 leading-relaxed text-pretty mb-10 max-w-2xl mx-auto lg:mx-0">
                Quality roofing and asphalt contractor services in {{ b.complete_address.city || 'Fresno' }}. We provide reliable protection for your home with professional expertise and dedicated local service.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 mb-10">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full bg-(--brand) text-white font-bold text-lg shadow-lg hover:bg-(--brand-dark) hover:-translate-y-0.5 transition-all">
                  Request a Free Inspection
                </a>
                <a v-if="b.phone" :href="`tel:${phoneClean}`" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full bg-white text-stone-900 border border-stone-200 font-bold text-lg shadow-sm hover:bg-stone-50 transition-all">
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                  {{ b.phone }}
                </a>
              </div>

              <div v-if="b.review_rating" class="flex items-center justify-center lg:justify-start gap-3">
                <div class="flex text-orange-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > b.review_rating ? 'text-stone-200 fill-transparent' : ''" />
                </div>
                <span class="text-sm font-semibold text-stone-900">{{ b.review_rating }} Rating</span>
                <span class="text-stone-300">|</span>
                <span class="text-sm text-stone-600">{{ b.review_count }} Verified Reviews</span>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-orange-100/50 rounded-[2.5rem] -rotate-2 group-hover:rotate-0 transition-transform duration-700"></div>
              <div class="relative aspect-4/3 rounded-[2rem] overflow-hidden shadow-2xl bg-stone-100 border border-white/50">
                <img v-if="b.thumbnail" :src="b.thumbnail" :alt="`${businessTitle} - ${b.category} services`" 
                     class="w-full h-full object-cover" fetchpriority="high" loading="eager" referrerpolicy="no-referrer"
                     @error="(e) => (e.target as HTMLImageElement).style.display = 'none'" />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-linear-to-br from-stone-100 to-stone-200 text-stone-400 p-8 text-center">
                  <UIcon name="i-lucide-home" class="size-20 mb-4 opacity-20" />
                  <p class="text-sm font-medium">Reliable Roofing & Asphalt Solutions</p>
                </div>
              </div>
              
              <!-- Floating Stats -->
              <div class="absolute -bottom-6 -left-6 bg-white p-5 rounded-2xl shadow-xl border border-stone-100 hidden sm:block max-w-[200px]">
                <div class="flex items-center gap-3 mb-1">
                  <div class="size-8 rounded-full bg-green-50 flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                  </div>
                  <span class="text-sm font-bold text-stone-900">Licensed</span>
                </div>
                <p class="text-[11px] text-stone-500 font-medium leading-tight">Fully insured and certified contractor serving the local area.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Highlights Bar -->
      <section class="bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-12">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-1">Category</p>
              <p class="font-bold text-stone-900">{{ b.category }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-1">Location</p>
              <p class="font-bold text-stone-900">{{ b.complete_address.city }}, {{ b.complete_address.state }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-1">Hours</p>
              <p class="font-bold text-stone-900" v-if="mounted && todayDay">
                {{ safeArray(b.open_hours[todayDay])[0] || 'Closed Today' }}
              </p>
              <p class="font-bold text-stone-900" v-else>Open Daily</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-1">Payments</p>
              <p class="font-bold text-stone-900">Check/Invoice</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="py-20 sm:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Quality & Trust</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-stone-900 mb-8 leading-tight">
                Your Local Experts for Reliable Home Protection
              </h3>
              <div class="space-y-6 text-stone-600 leading-relaxed text-pretty">
                <p>
                  Sunnyside Roofing Co is a dedicated professional contractor based in Fresno, California. We specialize in high-quality roofing and asphalt solutions tailored to meet the specific needs of residential and commercial properties in our community.
                </p>
                <p>
                  Our approach combines local knowledge with industry best practices. Whether you're dealing with a minor leak or need a complete asphalt installation, we prioritize structural integrity and customer communication. We take the time to assess every project thoroughly, ensuring that the final result provides lasting durability and value.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div v-for="item in ['Free Assessments', 'Local Expertise', 'Quality Materials', 'Dependable Service']" 
                     :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-orange-500" />
                  <span class="text-sm font-bold text-stone-900">{{ item }}</span>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <div class="relative">
                <div class="aspect-square rounded-[3rem] overflow-hidden shadow-2xl">
                   <img src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=800" 
                        alt="Quality roofing installation illustration" 
                        class="w-full h-full object-cover" loading="lazy" />
                </div>
                <div class="absolute -bottom-10 -right-10 bg-(--brand) text-white p-8 rounded-[2.5rem] hidden sm:block shadow-2xl">
                  <p class="text-4xl font-black mb-1">Fresno</p>
                  <p class="text-sm font-medium opacity-90 uppercase tracking-widest">Local Service Area</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services Section -->
      <section id="services" class="py-20 sm:py-32 bg-stone-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 sm:mb-20">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Our Services</h2>
            <h3 class="text-3xl sm:text-5xl font-extrabold text-stone-900 mb-6">Professional Solutions for Your Property</h3>
            <p class="text-lg text-stone-600">Expert installation and repair services from licensed roofing and asphalt specialists.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Roofing Installation', desc: 'Complete roof replacements using premium materials designed for long-term weather protection.', icon: 'i-lucide-layers' },
              { title: 'Asphalt Services', desc: 'Expert asphalt paving and contractor services for residential driveways and walkways.', icon: 'i-lucide-blocks' },
              { title: 'Roof Repair', desc: 'Detection and repair of leaks, damaged shingles, and structural weak points to extend roof life.', icon: 'i-lucide-wrench' },
              { title: 'Maintenance Inspections', desc: 'Comprehensive assessments to identify potential issues before they become costly repairs.', icon: 'i-lucide-search' },
              { title: 'Gutter & Drainage', desc: 'Ensuring proper water runoff to protect your foundation and roof structure.', icon: 'i-lucide-droplets' },
              { title: 'Storm Damage', desc: 'Reliable repair services following severe weather events to secure your property.', icon: 'i-lucide-cloud-lightning' }
            ]" :key="idx" class="bg-white p-8 rounded-3xl border border-stone-200 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold text-stone-900 mb-4">{{ service.title }}</h4>
              <p class="text-stone-600 leading-relaxed text-sm">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 sm:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Project Gallery</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-stone-900 leading-tight">Seeing is Believing</h3>
            </div>
            <a href="#contact" class="inline-flex items-center gap-2 text-(--brand-ink) font-bold hover:gap-3 transition-all">
              Start Your Project <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-4 sm:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="relative aspect-square sm:aspect-4/3 overflow-hidden rounded-2xl sm:rounded-3xl bg-stone-100 group shadow-sm">
              <img :src="img" :alt="`Service photo ${idx + 1}`" 
                   class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                   loading="lazy" referrerpolicy="no-referrer"
                   @error="(e) => (e.target as HTMLImageElement).parentElement?.remove()" />
              <div class="absolute inset-0 bg-stone-900/0 group-hover:bg-stone-900/20 transition-colors"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Reviews Section -->
      <section id="reviews" class="py-20 sm:py-32 bg-stone-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center sm:text-left">
          <div class="grid lg:grid-cols-3 gap-16 items-start">
            <div>
              <h2 class="text-sm font-bold text-orange-400 uppercase tracking-[0.2em] mb-4">Testimonials</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold mb-8 leading-tight">Customer Feedback</h3>
              
              <div class="bg-stone-800/50 p-8 rounded-3xl border border-stone-700">
                <p class="text-5xl font-black mb-2">{{ b.review_rating }}</p>
                <div class="flex justify-center sm:justify-start text-orange-400 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" :class="i > b.review_rating ? 'text-stone-700 fill-transparent' : ''" />
                </div>
                <p class="text-sm font-medium text-stone-400">Based on verified customer data in {{ b.complete_address.city }}.</p>
              </div>
            </div>

            <div class="lg:col-span-2">
              <div v-if="b.user_reviews.length > 0" class="grid sm:grid-cols-2 gap-8">
                <div v-for="(rev, idx) in b.user_reviews.slice(0, 4)" :key="idx" 
                     class="bg-stone-800/30 p-8 rounded-3xl border border-stone-700/50 hover:bg-stone-800/50 transition-colors flex flex-col h-full">
                  <div class="flex items-center gap-3 mb-6">
                    <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" class="bg-stone-700" />
                    <div class="text-left">
                      <p class="text-sm font-bold truncate max-w-[120px]">{{ rev.Name || 'Reviewer' }}</p>
                      <p class="text-[10px] text-stone-500 font-bold uppercase tracking-widest">{{ rev.When || 'Verified Customer' }}</p>
                    </div>
                  </div>
                  <div class="flex text-orange-400 mb-4">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > (rev.Rating || 5) ? 'text-stone-700 fill-transparent' : ''" />
                  </div>
                  <p class="text-sm text-stone-300 leading-relaxed italic line-clamp-6 shrink-0">
                    "{{ rev.text_original || rev.Description || 'Professional roofing and asphalt services provided with care.' }}"
                  </p>
                </div>
              </div>
              <div v-else class="text-center py-20 bg-stone-800/20 rounded-3xl border border-stone-700/50">
                <UIcon name="i-lucide-message-square" class="size-12 text-stone-700 mb-4" />
                <p class="text-stone-500 font-medium">Quality service speaking for itself.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Opening Hours -->
      <section class="py-20 sm:py-32 bg-stone-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[3rem] shadow-xl border border-stone-100 p-8 sm:p-16 flex flex-col lg:flex-row items-center gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Availability</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-stone-900 mb-6">We're Here to Help</h3>
              <p class="text-stone-600 mb-10 leading-relaxed">
                Reliable scheduling to fit your project timeline. We provide standard weekday hours and Saturday availability for inspections and emergency assessments.
              </p>
              <div v-if="b.phone" class="inline-flex items-center gap-4 p-4 rounded-2xl bg-(--brand-soft) border border-orange-100">
                <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <p class="text-[10px] font-bold text-orange-600 uppercase tracking-widest">Call Now</p>
                  <p class="text-lg font-bold text-stone-900">{{ b.phone }}</p>
                </div>
              </div>
            </div>
            
            <div class="lg:w-1/2 w-full">
              <div class="bg-stone-50 rounded-3xl p-6 sm:p-8 space-y-4">
                <div v-for="(hours, day) in b.open_hours" :key="day" 
                     class="flex items-center justify-between py-3 border-b border-stone-200 last:border-0"
                     :class="mounted && day === todayDay ? 'text-(--brand-ink) font-bold' : 'text-stone-600 font-medium'">
                  <div class="flex items-center gap-3">
                    <div class="size-2 rounded-full" :class="mounted && day === todayDay ? 'bg-orange-500' : 'bg-stone-300'"></div>
                    <span class="text-sm">{{ day }}</span>
                  </div>
                  <span class="text-sm">{{ safeArray(hours)[0] || 'Closed' }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. Location Section -->
      <section id="location" class="py-20 sm:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative rounded-[3rem] overflow-hidden shadow-2xl h-[400px] sm:h-[500px] bg-stone-100 border border-stone-200">
              <iframe
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="grayscale hover:grayscale-0 transition-all duration-700"
              ></iframe>
              <div class="absolute bottom-6 left-6 right-6">
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" 
                   class="flex items-center justify-center gap-2 w-full py-4 rounded-2xl bg-white/95 backdrop-blur shadow-lg text-stone-900 font-bold hover:bg-stone-900 hover:text-white transition-all">
                  <UIcon name="i-lucide-map" class="size-5" />
                  Open in Google Maps
                </a>
              </div>
            </div>
            
            <div class="space-y-10">
              <div>
                <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Location</h2>
                <h3 class="text-3xl sm:text-4xl font-extrabold text-stone-900 mb-6">Serving Fresno and Surrounding Areas</h3>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="size-10 shrink-0 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-stone-900 text-lg mb-1">Our Address</p>
                      <p class="text-stone-600 leading-relaxed">{{ b.address }}</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="size-10 shrink-0 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                      <UIcon name="i-lucide-navigation" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-stone-900 text-lg mb-1">Service Area</p>
                      <p class="text-stone-600 leading-relaxed">Local expertise throughout {{ b.complete_address.city || 'Fresno' }} and the surrounding California region.</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="p-8 rounded-3xl bg-linear-to-br from-stone-900 to-stone-800 text-white shadow-xl">
                <h4 class="text-xl font-bold mb-4">Ready to start?</h4>
                <p class="text-stone-400 text-sm mb-8 leading-relaxed">Contact us for a professional assessment of your roofing or asphalt needs today.</p>
                <div class="flex flex-col sm:flex-row gap-4">
                  <a href="#contact" class="flex-1 py-3 rounded-xl bg-white text-stone-900 font-bold text-center hover:bg-orange-400 hover:text-white transition-all">
                    Send Message
                  </a>
                  <a v-if="b.phone" :href="`tel:${phoneClean}`" class="flex-1 py-3 rounded-xl border border-stone-700 text-white font-bold text-center hover:bg-stone-700 transition-all">
                    Call Now
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 13. Contact Section -->
      <section id="contact" class="py-20 sm:py-32 bg-stone-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Get in Touch</h2>
              <h3 class="text-3xl sm:text-5xl font-extrabold text-stone-900 mb-8 leading-tight">Request a Quote or Ask a Question</h3>
              <p class="text-lg text-stone-600 mb-12">We provide free inspections and detailed project estimates. Reach out to discuss your specific needs.</p>
              
              <div class="space-y-8">
                <div v-for="info in [
                  { icon: 'i-lucide-phone', label: 'Phone', value: b.phone, href: b.phone ? `tel:${phoneClean}` : null },
                  { icon: 'i-lucide-mail', label: 'Email', value: 'sunnysideroofingco@gmail.com', href: 'mailto:sunnysideroofingco@gmail.com' },
                  { icon: 'i-lucide-clock', label: 'Working Hours', value: 'Mon - Fri, 7:00 AM - 5:00 PM', href: null }
                ]" :key="info.label" class="flex items-center gap-6 p-6 rounded-3xl bg-white border border-stone-100 shadow-sm transition-all hover:shadow-md">
                  <div class="size-14 rounded-2xl bg-stone-50 flex items-center justify-center text-(--brand-ink)">
                    <UIcon :name="info.icon" class="size-6" />
                  </div>
                  <div>
                    <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest">{{ info.label }}</p>
                    <component :is="info.href ? 'a' : 'p'" :href="info.href" 
                               class="text-lg font-bold text-stone-900" :class="info.href ? 'hover:text-(--brand-ink)' : ''">
                      {{ info.value || 'Contact us for details' }}
                    </component>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-12 rounded-[3rem] shadow-2xl border border-stone-100">
              <div v-if="formStatus === 'success'" class="text-center py-12" aria-live="polite">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-8">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h4 class="text-2xl font-bold text-stone-900 mb-4">Request Prepared</h4>
                <p class="text-stone-600 mb-8 max-w-sm mx-auto">Your email application should have opened. If it did not, please contact us directly at <span class="font-bold">sunnysideroofingco@gmail.com</span>.</p>
                <button @click="formStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline">Send another enquiry</button>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-stone-700 ml-1">Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" placeholder="Your full name"
                           class="w-full px-5 py-4 rounded-2xl bg-stone-50 border-0 ring-1 ring-stone-200 focus:ring-2 focus:ring-orange-500 transition-all outline-hidden text-stone-900" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-stone-700 ml-1">Email *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" placeholder="Your email address"
                           class="w-full px-5 py-4 rounded-2xl bg-stone-50 border-0 ring-1 ring-stone-200 focus:ring-2 focus:ring-orange-500 transition-all outline-hidden text-stone-900" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-stone-700 ml-1">Phone Number</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" placeholder="How can we call you back?"
                         class="w-full px-5 py-4 rounded-2xl bg-stone-50 border-0 ring-1 ring-stone-200 focus:ring-2 focus:ring-orange-500 transition-all outline-hidden text-stone-900" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-stone-700 ml-1">Message *</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="5" placeholder="Tell us about your roofing or asphalt project..."
                            class="w-full px-5 py-4 rounded-2xl bg-stone-50 border-0 ring-1 ring-stone-200 focus:ring-2 focus:ring-orange-500 transition-all outline-hidden text-stone-900 resize-none"></textarea>
                </div>

                <div class="pt-2">
                  <button type="submit" :disabled="formStatus === 'sending'"
                          class="w-full py-5 rounded-2xl bg-(--brand) text-white font-bold text-lg shadow-lg hover:bg-(--brand-dark) active:scale-[0.98] transition-all disabled:opacity-50 flex items-center justify-center gap-3">
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}</span>
                  </button>
                  <p class="mt-4 text-center text-[11px] text-stone-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 14. Footer -->
    <footer class="bg-stone-900 text-stone-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <a href="#" class="flex items-center gap-2">
              <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            </a>
            <p class="text-sm leading-relaxed">
              Professional roofing and asphalt contractor serving the Fresno community with reliable, high-quality workmanship.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact Details</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-orange-500" />
                <span>{{ b.address }}</span>
              </li>
              <li v-if="b.phone" class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-orange-500" />
                <a :href="`tel:${phoneClean}`" class="hover:text-white">{{ b.phone }}</a>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-orange-500" />
                <a href="mailto:sunnysideroofingco@gmail.com" class="hover:text-white">sunnysideroofingco@gmail.com</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Service Hours</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex justify-between">
                <span>Mon - Fri</span>
                <span>7 AM – 5 PM</span>
              </li>
              <li class="flex justify-between">
                <span>Sat</span>
                <span>7 AM – 11 AM</span>
              </li>
              <li class="flex justify-between text-orange-400">
                <span>Sun</span>
                <span>Closed</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col md:flex-row justify-between items-center gap-6 text-xs font-medium">
          <p>© {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Directions</a>
            <a href="#contact" class="hover:text-white transition-colors">Privacy Policy</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- 15. Mobile Sticky Bar -->
    <div v-if="mounted && (b.phone || mapsUrl)" class="md:hidden fixed bottom-0 left-0 right-0 z-40 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] bg-white/95 backdrop-blur-md border-t border-stone-200 shadow-[0_-8px_30px_rgba(0,0,0,0.08)] flex gap-3">
      <a v-if="b.phone" :href="`tel:${phoneClean}`" 
         class="flex-1 flex items-center justify-center gap-2 py-3.5 rounded-2xl bg-(--brand) text-white font-bold text-sm shadow-lg active:scale-95 transition-all">
        <UIcon name="i-lucide-phone" class="size-4" />
        Call Now
      </a>
      <a :href="mapsUrl" target="_blank" rel="noopener noreferrer"
         class="flex-1 flex items-center justify-center gap-2 py-3.5 rounded-2xl bg-stone-900 text-white font-bold text-sm active:scale-95 transition-all">
        <UIcon name="i-lucide-map" class="size-4" />
        Directions
      </a>
    </div>

  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
