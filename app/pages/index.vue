<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: -119.7416025,
  title: 'Sunnyside Roofing Co',
  categories: ['Roofing contractor', 'Asphalt contractor'],
  category: 'Roofing contractor',
  address: '2654 E Warner Ave, Fresno, CA 93710',
  open_hours: {
    Friday: ['7 AM–5 PM'],
    Monday: ['7 AM–5 PM'],
    Saturday: ['7–11 AM'],
    Sunday: ['Closed'],
    Thursday: ['7 AM–5 PM'],
    Tuesday: ['7 AM–5 PM'],
    Wednesday: ['7 AM–5 PM']
  },
  phone: '(559) 281-2578',
  review_count: 1,
  review_rating: 1,
  latitude: 36.836259999999996,
  thumbnail: 'https://images.unsplash.com/photo-1632759145351-1d5959cbd673?auto=format&fit=crop&w=1200&q=80',
  timezone: 'America/Los_Angeles',
  complete_address: {
    street: '2654 E Warner Ave',
    city: 'Fresno',
    postal_code: '93710',
    state: 'California',
    country: 'US'
  },
  user_reviews: [
    {
      Name: 'SPlum1996 Gmail',
      Rating: 1,
      Description: 'Called on a weekday... It has been 7 months and I still haven\'t heard from him. Don\'t bother.',
      published_at: '2020-01-02T19:42:45.083333Z'
    }
  ]
})

useSeoMeta({
  title: 'Sunnyside Roofing Co | Roofing contractor in Fresno',
  description: 'Professional roofing and asphalt contracting services located at 2654 E Warner Ave, Fresno, CA 93710. Contact us for local roofing support.',
  ogTitle: 'Sunnyside Roofing Co | Roofing contractor in Fresno',
  ogDescription: 'Professional roofing and asphalt contracting services located at 2654 E Warner Ave, Fresno, CA 93710.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Sunnyside Roofing Co | Roofing contractor in Fresno',
  twitterDescription: 'Professional roofing and asphalt contracting services located at 2654 E Warner Ave, Fresno, CA 93710.'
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

useSchemaOrg([
  defineWebPage({
    name: 'Sunnyside Roofing Co Homepage'
  }),
  defineWebSite({
    name: 'Sunnyside Roofing Co'
  }),
  defineLocalBusiness({
    name: 'Sunnyside Roofing Co',
    address: {
      '@type': 'PostalAddress',
      streetAddress: '2654 E Warner Ave',
      addressLocality: 'Fresno',
      addressRegion: 'California',
      postalCode: '93710',
      addressCountry: 'US'
    },
    telephone: '(559) 281-2578',
    priceRange: '$$'
  })
])

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()] || ''
  } catch {
    todayName.value = ''
  }
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  if (formWebsite.value.trim() !== '') {
    formStatus.value = 'success'
    return
  }
  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (max 100 characters).'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formError.value = 'Please provide a valid email address.'
    return
  }
  if (phone && phone.length > 30) {
    formError.value = 'Phone number is too long (max 30 characters).'
    return
  }
  if (!message || message.length > 2000) {
    formError.value = 'Please enter a message (max 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  const recipient = 'support@sunnysideroofingco.local'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyContent = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${bodyContent}`
    formStatus.value = 'success'
  }, 200)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1d4ed8;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-black">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-zinc-900 flex items-center gap-2">
          <UIcon name="i-lucide-home" class="size-6 text-(--brand)" />
          <span>{{ b?.title || 'Sunnyside Roofing Co' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Offerings</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-lg shadow-xs transition-colors">
            Get in Touch
          </UButton>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 text-zinc-700 hover:text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Offerings</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">FAQ</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-base font-semibold text-zinc-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton as="a" href="#contact" block class="bg-(--brand) text-white py-2.5 rounded-lg text-center font-medium" @click="mobileMenuOpen = false">
            Get in Touch
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-zinc-50 py-20 lg:py-32 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Contractor' }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Sunnyside Roofing Co' }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl">
                Serving Fresno and surrounding areas with specialized roofing contractor and asphalt contracting services. Quality assessments and dependable local expertise.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton as="a" href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3.5 rounded-xl shadow-xs transition-colors">
                  Contact Us Now
                </UButton>
                <UButton as="a" href="#services" variant="outline" size="xl" class="border-zinc-300 text-zinc-700 hover:bg-zinc-100 font-medium px-6 py-3.5 rounded-xl transition-colors">
                  View Offerings
                </UButton>
              </div>

              <div v-if="b?.review_count" class="pt-6 flex items-center gap-4 border-t border-zinc-200/80 text-sm text-zinc-600">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <span><strong>{{ b.review_rating }} / 5</strong> rating based on {{ b.review_count }} verified review</span>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-zinc-200 aspect-4/3">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1632759145351-1d5959cbd673?auto=format&fit=crop&w=1200&q=80'" 
                  alt="Roofing services illustration"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent flex items-end p-6">
                  <div class="text-white">
                    <p class="text-sm font-medium tracking-wide opacity-90">Located in</p>
                    <p class="text-base font-semibold">{{ b?.complete_address?.city || 'Fresno' }}, {{ b?.complete_address?.state || 'California' }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-6 rounded-xl bg-zinc-50 border border-zinc-200 space-y-1">
              <div class="text-zinc-500 text-xs font-medium uppercase tracking-wider">Category</div>
              <div class="text-base font-bold text-zinc-900 truncate">{{ b?.category || 'Roofing Contractor' }}</div>
            </div>
            <div class="p-6 rounded-xl bg-zinc-50 border border-zinc-200 space-y-1">
              <div class="text-zinc-500 text-xs font-medium uppercase tracking-wider">Service Area</div>
              <div class="text-base font-bold text-zinc-900 truncate">{{ b?.complete_address?.city || 'Fresno' }}, {{ b?.complete_address?.state || 'CA' }}</div>
            </div>
            <div class="p-6 rounded-xl bg-zinc-50 border border-zinc-200 space-y-1">
              <div class="text-zinc-500 text-xs font-medium uppercase tracking-wider">Direct Phone</div>
              <div class="text-base font-bold text-zinc-900 truncate">{{ b?.phone || 'Available on request' }}</div>
            </div>
            <div class="p-6 rounded-xl bg-zinc-50 border border-zinc-200 space-y-1">
              <div class="text-zinc-500 text-xs font-medium uppercase tracking-wider">Today Status</div>
              <div class="text-base font-bold text-zinc-900 truncate">
                {{ todayName && b?.open_hours?.[todayName]?.[0] ? b.open_hours[todayName][0] : 'Check hours below' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-white border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>Company Background</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated Roofing and Asphalt Solutions in Fresno
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                Sunnyside Roofing Co operates as a dedicated local contractor specializing in comprehensive roofing and asphalt solutions. Situated at {{ b?.address || '2654 E Warner Ave, Fresno, CA 93710' }}, we handle local project inquiries and provide professional trade expertise directly to residential and commercial clients across the region.
              </p>
              <p class="text-base text-zinc-600 leading-relaxed">
                Whether you need routine roof maintenance, assessment of weather damage, or asphalt contracting support, our business is equipped to discuss your requirements and coordinate reliable scheduling.
              </p>
              <div class="pt-4 flex items-center gap-6">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Address</div>
                    <div class="text-sm font-semibold text-zinc-900">{{ b?.address || 'Fresno, CA' }}</div>
                  </div>
                </div>
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Call Us</div>
                    <div class="text-sm font-semibold text-zinc-900">{{ b.phone }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-200 space-y-6">
              <h3 class="text-xl font-bold text-zinc-900">Core Business Attributes</h3>
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900">Primary Industry:</strong>
                    <p class="text-sm text-zinc-600">Roofing Contractor &amp; Asphalt Contractor</p>
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900">Location Details:</strong>
                    <p class="text-sm text-zinc-600">Street: {{ b?.complete_address?.street || '2654 E Warner Ave' }}, City: {{ b?.complete_address?.city || 'Fresno' }}, State: {{ b?.complete_address?.state || 'California' }}</p>
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="text-zinc-900">Customer Communication:</strong>
                    <p class="text-sm text-zinc-600">Direct phone accessibility during business hours for scheduling site inspections and service requests.</p>
                  </div>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Offerings &amp; Specialties</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Professional Contractor Services
            </h2>
            <p class="text-lg text-zinc-600">
              Targeted solutions rooted in our certified categories, delivered directly across Fresno and nearby areas.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Roofing Contractor Services</h3>
              <p class="text-zinc-600 leading-relaxed">
                Comprehensive roof evaluation, repairs, maintenance coordination, and structural integrity assessments for residential and commercial properties.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-layers" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Asphalt Contractor Services</h3>
              <p class="text-zinc-600 leading-relaxed">
                Specialized asphalt solutions including surface evaluation, paving support, patch repairs, and driveway maintenance consultations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Why Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Local Expertise You Can Reach
            </h2>
            <p class="text-lg text-zinc-600">
              Grounded in transparent communication and physical local presence in Fresno.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Central Fresno Base</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Conveniently positioned at 2654 E Warner Ave, allowing direct dispatch and local understanding of regional roofing requirements.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Direct Telephone Access</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Call us directly at {{ b?.phone || '(559) 281-2578' }} to discuss your project specifics, ask questions, or schedule a site visit.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-clipboard-check" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Clear Scope Discussions</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                We review your specific property needs and provide honest availability timelines for all roofing and asphalt projects.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Need Roofing or Asphalt Support in Fresno?
          </h2>
          <p class="text-lg text-blue-100 max-w-2xl mx-auto text-pretty">
            Contact Sunnyside Roofing Co today via phone or our online form to discuss your inspection and repair requirements.
          </p>
          <div class="pt-4 flex flex-wrap justify-center gap-4">
            <UButton as="a" href="#contact" size="xl" class="bg-white text-(--brand) hover:bg-blue-50 font-semibold px-8 py-3.5 rounded-xl transition-colors shadow-md">
              Send an Enquiry
            </UButton>
            <UButton v-if="b?.phone" as="a" :href="`tel:${b.phone}`" variant="outline" size="xl" class="border-white text-white hover:bg-white/10 font-semibold px-8 py-3.5 rounded-xl transition-colors">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Customer Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-lg text-zinc-600">
              Honest feedback provided by verified clients regarding our communication and service delivery.
            </p>
          </div>

          <div v-if="b?.review_count" class="max-w-2xl mx-auto bg-zinc-50 border border-zinc-200 p-8 rounded-2xl mb-12 flex flex-col sm:flex-row items-center justify-between gap-6">
            <div class="text-center sm:text-left space-y-1">
              <div class="text-3xl font-extrabold text-zinc-900">{{ b.review_rating }} <span class="text-lg text-zinc-400 font-normal">/ 5</span></div>
              <div class="flex items-center justify-center sm:justify-start text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <p class="text-sm text-zinc-500">Based on {{ b.review_count }} public review record</p>
            </div>
            <div class="text-sm text-zinc-600 text-center sm:text-right max-w-xs">
              Reviewers highlight both positive and critical experiences to ensure complete transparency.
            </div>
          </div>

          <div v-if="Array.isArray(b?.user_reviews) && b.user_reviews.length > 0" class="grid grid-cols-1 md:grid-cols-1 gap-6 max-w-2xl mx-auto">
            <div v-for="(review, index) in b.user_reviews" :key="index" class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-zinc-200 font-bold text-zinc-700 flex items-center justify-center text-sm">
                    {{ review?.Name ? review.Name.charAt(0).toUpperCase() : 'U' }}
                  </div>
                  <div>
                    <div class="font-bold text-zinc-900 text-sm">{{ review?.Name || 'Anonymous Reviewer' }}</div>
                    <div class="text-xs text-zinc-500">{{ review?.published_at ? new Date(review.published_at).toLocaleDateString() : 'Verified Review' }}</div>
                  </div>
                </div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in (review?.Rating || 1)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
              </div>
              <p class="text-zinc-700 text-base leading-relaxed italic">
                "{{ review?.Description || review?.text_original || 'No text provided.' }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500">
            No customer reviews available at this time.
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Operating Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-lg text-zinc-600">
              Our weekly hours of availability for phone inquiries and contractor coordination.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="(hoursList, dayName) in (b?.open_hours || {})" 
                :key="dayName"
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayName === dayName}"
              >
                <div class="flex items-center gap-2 text-zinc-900">
                  <span>{{ dayName }}</span>
                  <UBadge v-if="todayName === dayName" size="xs" variant="subtle" class="bg-(--brand) text-white font-medium">Today</UBadge>
                </div>
                <div class="text-zinc-600">
                  <span v-if="Array.isArray(hoursList) && hoursList.length > 0">
                    {{ hoursList.join(', ') }}
                  </span>
                  <span v-else class="text-zinc-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location -->
      <section id="location" class="py-20 lg:py-28 bg-white border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Our Location</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Visit or Contact Us in Fresno
            </h2>
            <p class="text-lg text-zinc-600">
              Conveniently situated to serve residential and commercial clients across the local area.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Contact Details</h3>
                <div class="space-y-4 text-sm text-zinc-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block">Address</strong>
                      <span>{{ b?.address || '2654 E Warner Ave, Fresno, CA 93710' }}</span>
                    </div>
                  </div>
                  <div v-if="b?.phone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block">Phone</strong>
                      <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline font-semibold">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-globe" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block">Service Region</strong>
                      <span>Fresno, California and surrounding areas</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-zinc-200">
                  <UButton 
                    as="a" 
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '2654 E Warner Ave, Fresno, CA 93710')}`" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    block 
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl transition-colors"
                  >
                    Get Directions on Google Maps
                  </UButton>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-sm h-[400px] bg-zinc-100">
                <iframe
                  title="Sunnyside Roofing Co Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(b?.address || '2654 E Warner Ave, Fresno, CA 93710')}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Questions &amp; Answers</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-lg text-zinc-600">
              Clear information about our business location, hours, and contact procedures.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-zinc-200 shadow-xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What are your business opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Friday from 7 AM to 5 PM, and Saturdays from 7 AM to 11 AM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-zinc-200 shadow-xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>Where is Sunnyside Roofing Co located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Our business address is {{ b?.address || '2654 E Warner Ave, Fresno, CA 93710' }}. We serve Fresno and surrounding California communities.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-zinc-200 shadow-xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I contact the company directly?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can reach us by phone at {{ b?.phone || '(559) 281-2578' }} during our operating hours, or by submitting an enquiry through our contact form.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-zinc-200 shadow-xs open:ring-2 open:ring-(--brand)/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We specialize as a roofing contractor and asphalt contractor, providing professional assessments and trade services in the local area.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Sunnyside Roofing Co
            </h2>
            <p class="text-lg text-zinc-600">
              Send us a message or call us directly to discuss your roofing and asphalt project requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
                <div class="space-y-4 text-sm text-zinc-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block">Phone</strong>
                      <a :href="`tel:${b?.phone || '(559) 281-2578'}`" class="text-(--brand) hover:underline font-semibold">{{ b?.phone || '(559) 281-2578' }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-zinc-900 block">Address</strong>
                      <span>{{ b?.address || '2654 E Warner Ave, Fresno, CA 93710' }}</span>
                    </div>
                  </div>
                </div>

                <div class="pt-6 border-t border-zinc-200 space-y-2">
                  <div class="text-xs font-semibold text-zinc-900 uppercase tracking-wider">Business Hours Summary</div>
                  <div class="text-sm text-zinc-600">Monday – Friday: 7 AM – 5 PM</div>
                  <div class="text-sm text-zinc-600">Saturday: 7 AM – 11 AM</div>
                  <div class="text-sm text-zinc-600">Sunday: Closed</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-2xl border border-zinc-200">
                <form class="space-y-6" @submit.prevent="handleContactSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input id="website-hp" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" role="alert">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-green-50 text-green-700 text-sm font-medium" role="status" aria-live="polite">
                    Your email app should have opened with your message. If it did not, please call us directly at {{ b?.phone || '(559) 281-2578' }}.
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-name"
                        v-model="formName"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                        placeholder="John Smith"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-email"
                        v-model="formEmail"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      id="contact-phone"
                      v-model="formPhone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="(559) 000-0000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="contact-message"
                      v-model="formMessage"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Please describe your roofing or asphalt project needs..."
                    ></textarea>
                  </div>

                  <div class="space-y-4">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block
                      :disabled="formStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 rounded-xl transition-colors cursor-pointer"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                    </UButton>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-zinc-800">
          <div class="space-y-4">
            <div class="text-xl font-bold text-white flex items-center gap-2">
              <UIcon name="i-lucide-home" class="size-6 text-(--brand)" />
              <span>{{ b?.title || 'Sunnyside Roofing Co' }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional roofing contractor and asphalt contracting services based in Fresno, California.
            </p>
          </div>

          <div class="space-y-4">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Offerings</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</div>
            <div class="space-y-2 text-sm">
              <p>{{ b?.address || '2654 E Warner Ave, Fresno, CA 93710' }}</p>
              <p v-if="b?.phone"><a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} Sunnyside Roofing Co. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#contact" class="hover:text-zinc-400 transition-colors">Privacy Policy</a>
            <a href="#contact" class="hover:text-zinc-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-zinc-200 px-4 py-3 flex items-center justify-between gap-4 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <UButton v-if="b?.phone" as="a" :href="`tel:${b.phone}`" variant="outline" block class="flex-1 border-zinc-300 text-zinc-900 font-medium py-2.5 rounded-xl text-center">
        <UIcon name="i-lucide-phone" class="size-4 mr-1 text-(--brand)" />
        Call Us
      </UButton>
      <UButton as="a" href="#contact" block class="flex-1 bg-(--brand) text-white font-medium py-2.5 rounded-xl text-center shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4 mr-1" />
        Enquire
      </UButton>
    </div>
  </div>
</template>
