<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Embedded Fallback Business Data ---
const fallbackData = {
  longitude: 74.3095712,
  latitude: 31.5576092,
  longtitude: 74.3095712,
  input_id: "d3695c9f-ffe0-435f-a873-a1061fb7f38e",
  link: "https://www.google.com/maps/place/Property+Lawyer+Lahore/data=!4m7!3m6!1s0x391903b115a6c56b:0x1e24aeaba122f41b!8m2!3d31.5576092!4d74.3095712!16s%2Fg%2F11qf_yz0r2!19sChIJa8WmFbEDGTkRG_QioauuJB4?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "2172052972465484827",
  title: "Property Lawyer Lahore",
  categories: ["Education center", "Attorney", "Real estate attorney"],
  category: "Real estate attorney",
  address: "Office # 11, Ground Floor, Sadiq Centre, Lytton Road, Mozang Chungi, Lahore, 54000, Pakistan",
  open_hours: {
    Friday: ["9 AM–7 PM"],
    Monday: ["9 AM–7 PM"],
    Saturday: ["9 AM–7 PM"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–7 PM"],
    Tuesday: ["9 AM–7 PM"],
    Wednesday: ["9 AM–7 PM"]
  },
  web_site: "",
  phone: "+92 322 4894197",
  plus_code: "H855+2R Lahore, Pakistan",
  review_count: 16,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 15
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcB4hk0oFaqhgTGZwK2jFPAKKCEqFkouVthOveNcXa8jo2Fz2k8ExmZHmnMaeRICtPT-KLFSSjb1kSeN19MfDvvp2dfcsE__4xn-Zx-2tprhhTyXbIDP6RbyxZER-nfGgZ-4dM76_WR_i-Q=w430-h240-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJa8WmFbEDGTkRG_QioauuJB4",
  complete_address: {
    borough: "Mozang Chungi",
    street: "Office # 11, Ground Floor, Sadiq Centre, Lytton Road",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Ahmad Raza (Ropywal)",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXxyVKehngPW7gukU7DMJUMI7PzfIQw-d6gq3ovCGXxN4JOrEz-=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Working with Murtaza was a great experience from start to finish. He handled my mortgage agreement with extreme professionalism, kept me informed at every step, and always answered my questions clearly. I felt truly supported and relieved knowing I had such a dedicated advocate on my side. I highly recommend Advocate Murtaza / Property Lawyer Lahore to anyone needing reliable legal help!",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xCdlYwaGtkRlZrWDFsalpUWTJVV2N5WmpJMmFuYxAB",
      published_at: "2026-10-02T10:38:10.88365Z",
      text_original: "Working with Murtaza was a great experience from start to finish. He handled my mortgage agreement with extreme professionalism, kept me informed at every step, and always answered my questions clearly. I felt truly supported and relieved knowing I had such a dedicated advocate on my side. I highly recommend Advocate Murtaza / Property Lawyer Lahore to anyone needing reliable legal help!"
    },
    {
      Name: "Peshmina Maqsood",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIbYGdTrtcOcAwI5d0zptasdIv4EjkQAZQrbs8WGaS04yevpA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am trully amazed by your ability to navigate complex legal issues with such clarity and precision leading to achievement of outstanding outcomes. I would highly recommend your services to anyone in need of legal assistance as your commitment to excellence and genuine care for your clients are truly commendable qualities.",
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNycE5qSktnEAE",
      published_at: "2024-07-04T04:32:47.627185Z",
      text_original: "I am trully amazed by your ability to navigate complex legal issues with such clarity and precision leading to achievement of outstanding outcomes. I would highly recommend your services to anyone in need of legal assistance as your commitment to excellence and genuine care for your clients are truly commendable qualities."
    },
    {
      Name: "Jahanzeb Zaffar (Jay)",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWPG_255FQrNp51EgxOD5b_kiEOeR1ShA-7QCQNGEuSAk9USz7i=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Very professional and helpful. My whole property process was done smoothly. He was there to help at every stage.\nHighly recommended.",
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT210a2NIcE5aSEZXVjJoaFUwaHZNVUZqVVZwQmRuYxAB",
      published_at: "2025-07-16T09:30:28.574802Z",
      text_original: "Very professional and helpful. My whole property process was done smoothly. He was there to help at every stage.\nHighly recommended."
    },
    {
      Name: "Ayesha Jahan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXO0YMS0_cVjvpb_JJJ4zkboYJNt6QE84ILxtmGkEMcM0xSCnrM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am extremely satisfied with the services provided by him and would not hesitate to recommend them to anyone in need of a reliable and experienced lawyer.",
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUN6LTl2WnZ3RRAB",
      published_at: "2024-06-05T15:44:05.459808Z",
      text_original: "I am extremely satisfied with the services provided by him and would not hesitate to recommend them to anyone in need of a reliable and experienced lawyer."
    },
    {
      Name: "Bob The Minion",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVkp2Le5zqdO--gkUtLJSxoQwT_EqXYBMH21Ph1I4CV5l1KFQk=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I went for an opinion regarding my ancestral property and got some good guidance in a very friendly way, they also helped me in the process and also take care of my legal proceedings",
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNXeXI3M1lREAE",
      published_at: "2022-02-23T13:09:42.578873Z",
      text_original: "I went for an opinion regarding my ancestral property and got some good guidance in a very friendly way, they also helped me in the process and also take care of my legal proceedings"
    }
  ]
}

// Data fetching with safe runtime fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || fallbackData)

// --- Defensive Data Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Data extraction
const businessTitle = computed(() => cleanString(b.value?.title) || 'Property Lawyer Lahore')
const phoneRaw = computed(() => cleanString(b.value?.phone) || '+92 322 4894197')
const phoneHref = computed(() => `tel:${phoneRaw.value.replace(/\s+/g, '')}`)
const rawAddress = computed(() => cleanString(b.value?.address) || 'Office # 11, Ground Floor, Sadiq Centre, Lytton Road, Mozang Chungi, Lahore, 54000, Pakistan')
const mapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(rawAddress.value)}`)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 16)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const cityBorough = computed(() => {
  const borough = cleanString(b.value?.complete_address?.borough)
  const city = cleanString(b.value?.complete_address?.city) || 'Lahore'
  return borough ? `${borough}, ${city}` : city
})

// Verified reviews collection
const reviewsList = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.map(r => ({
    id: cleanString(r?.review_id) || Math.random().toString(),
    name: cleanString(r?.Name) || 'Verified Client',
    avatar: cleanString(r?.ProfilePicture) || '',
    rating: safeNumber(r?.Rating) || 5,
    text: cleanString(r?.text_original) || cleanString(r?.Description) || '',
    date: cleanString(r?.When) || 'Recent review'
  })).filter(r => r.text.length > 0)
})

// Operating Hours
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDayName = ref<string>('')

onMounted(() => {
  try {
    const today = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: cleanString(b.value?.timezone) || 'Asia/Karachi' })
    currentDayName.value = today
  } catch {
    currentDayName.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  if (import.meta.client) {
    window.removeEventListener('keydown', handleKeydown)
  }
})

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

const hoursList = computed(() => {
  const hoursMap = b.value?.open_hours || {}
  return daysOfWeek.map(day => {
    const rawVal = hoursMap[day]
    let statusStr = 'Closed'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      statusStr = rawVal.map(s => cleanString(s)).filter(Boolean).join(', ')
    } else if (typeof rawVal === 'string') {
      statusStr = cleanString(rawVal)
    }
    return {
      day,
      hours: statusStr || 'Closed',
      isToday: day.toLowerCase() === currentDayName.value.toLowerCase()
    }
  })
})

// Mobile menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Image handling
const imageErrorMap = ref<Record<string, boolean>>({})
function handleImageError(src: string) {
  imageErrorMap.value[src] = true
}

// Illustrative high-resolution photography for Legal Practice in Lahore
const heroStockImg = 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=1200&q=80'
const officeStockImg = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1000&q=80'
const consultationStockImg = 'https://images.unsplash.com/photo-1521791136364-798a7bc0d262?auto=format&fit=crop&w=1000&q=80'

// SEO & Structured Data
useSeoMeta({
  title: `${businessTitle.value} | Real Estate & Property Lawyer in ${cityBorough.value}`,
  description: `Professional property law services, legal advisory, mortgage documentation, title guidance & legal representation at Sadiq Centre, Lytton Road, Lahore. Rating ${reviewRating.value}/5.`,
  ogTitle: `${businessTitle.value} - Property Law Practice Lahore`,
  ogDescription: `Trusted advocate & property law advisory in Lahore. Specializing in mortgage contracts, property legal disputes, ancestral legal matters & deed review.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} - Property Lawyer in Lahore`,
  twitterDescription: `Expert property lawyer in Mozang Chungi, Lahore. Comprehensive legal support for real estate transactions, contracts & title verification.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Office # 11, Ground Floor, Sadiq Centre, Lytton Road',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Lahore',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54000',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    telephone: phoneRaw.value,
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) || 31.5576092,
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude) || 74.3095712
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mandatory Open Graph Declarations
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

// Contact Form Reactive Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  honeypot: '' // Spam prevention
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formSubmitted = ref(false)
const formStatusMessage = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your full name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name cannot exceed 100 characters.'
    valid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please provide a valid email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a properly formatted email (e.g. name@example.com).'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    valid = false
  }

  const trimmedMsg = formState.value.message.trim()
  if (!trimmedMsg) {
    formErrors.value.message = 'Please enter a description of your legal inquiry.'
    valid = false
  } else if (trimmedMsg.length > 2000) {
    formErrors.value.message = 'Message cannot exceed 2000 characters.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  if (formState.value.honeypot) {
    // Silently ignore bot submission
    formSubmitted.value = true
    formStatusMessage.value = 'Thank you. Your request has been prepared.'
    return
  }

  if (!validateForm()) return

  const recipient = 'info@propertylawyerlahore.pk'
  const subject = `Legal Inquiry from ${formState.value.name.trim()}`
  const bodyText = `Name: ${formState.value.name.trim()}\nEmail: ${formState.value.email.trim()}\nPhone: ${formState.value.phone.trim() || 'Not provided'}\n\nLegal Inquiry Details:\n${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  formSubmitted.value = true
  formStatusMessage.value = `Your email app should have opened. If it did not, you can call us directly at ${phoneRaw.value} or send an email.`

  if (import.meta.client) {
    window.location.href = mailtoUrl
  }
}

// Accordion FAQs
const faqItems = [
  {
    label: 'What property law services are offered at Property Lawyer Lahore?',
    content: 'Advocate Murtaza provides comprehensive property legal services in Lahore, including mortgage agreement drafting & review, ancestral property dispute guidance, property title verification, legal proceedings representation, and legal opinion on real estate matters.'
  },
  {
    label: 'Where is the legal practice office located in Lahore?',
    content: 'The office is located at Office # 11, Ground Floor, Sadiq Centre, Lytton Road, Mozang Chungi, Lahore, 54000, Pakistan. It offers convenient ground-floor client accessibility.'
  },
  {
    label: 'What are the consultation hours?',
    content: 'Consultation hours are Monday through Saturday from 9:00 AM to 7:00 PM. The office is closed on Sundays.'
  },
  {
    label: 'How can I schedule a legal consultation for property or mortgage matters?',
    content: 'You can contact the office directly by phone at +92 322 4894197 or submit your inquiry through the website contact form to prepare a consultation request.'
  },
  {
    label: 'What documents should I prepare for a property legal opinion?',
    content: 'It is helpful to bring all available property deeds, allotment letters, registry records, existing legal contracts, or mortgage documents related to your property query.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased brand-root selection:bg-blue-100 selection:text-blue-900">
    <!-- Skip to main content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 px-4 py-2 bg-(--brand) text-white rounded-lg shadow-md outline-hidden focus:ring-2 focus:ring-blue-400"
    >
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo & Brand Name -->
          <a href="#" class="flex items-center gap-3 text-slate-900 hover:opacity-95 transition-opacity">
            <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg shadow-xs shrink-0">
              <UIcon name="i-lucide-scale" class="size-6" aria-hidden="true" />
            </div>
            <div>
              <span class="block font-serif font-bold text-lg sm:text-xl tracking-tight text-slate-900 leading-none">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-slate-500 mt-0.5">
                Real Estate Legal Advocacy & Advisory • Lahore
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-(--brand-ink) transition-colors py-1">About Practice</a>
            <a href="#services" class="hover:text-(--brand-ink) transition-colors py-1">Legal Services</a>
            <a href="#why-us" class="hover:text-(--brand-ink) transition-colors py-1">Why Choose Us</a>
            <a href="#reviews" class="hover:text-(--brand-ink) transition-colors py-1">Client Feedback</a>
            <a href="#hours" class="hover:text-(--brand-ink) transition-colors py-1">Hours</a>
            <a href="#location" class="hover:text-(--brand-ink) transition-colors py-1">Location</a>
            <a href="#faq" class="hover:text-(--brand-ink) transition-colors py-1">FAQ</a>
            <a href="#contact" class="hover:text-(--brand-ink) transition-colors py-1">Contact</a>
          </nav>

          <!-- Desktop Header CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="phoneHref" 
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-all shadow-xs focus:outline-hidden focus:ring-2 focus:ring-blue-600 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call Advocate</span>
            </a>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <div class="flex md:hidden">
            <button
              type="button"
              @click="toggleMobileMenu"
              class="p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-t border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          About Practice
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          Legal Services
        </a>
        <a 
          href="#why-us" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          Why Choose Us
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          Client Feedback
        </a>
        <a 
          href="#hours" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu" 
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
        >
          Contact Office
        </a>

        <div class="pt-2">
          <a 
            :href="phoneHref" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-center shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phoneRaw }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-28">
        <!-- Background Overlay Image -->
        <div class="absolute inset-0 z-0 opacity-25 mix-blend-luminosity">
          <img 
            :src="heroStockImg" 
            alt="Law firm office and legal documentation" 
            class="w-full h-full object-cover" 
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
        </div>
        <div class="absolute inset-0 bg-linear-to-r from-slate-950 via-slate-900/95 to-slate-900/80 z-0"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-slate-200 text-xs font-medium backdrop-blur-xs">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span><strong class="text-white">{{ reviewRating }}</strong> rating from {{ reviewCount }} client reviews</span>
                <span class="text-slate-500">•</span>
                <span class="text-blue-300">Google Verified</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-serif font-bold tracking-tight text-white leading-tight text-balance">
                Dedicated Legal Guidance for Real Estate & Property Matters in Lahore
              </h1>

              <!-- Subheading & Value Proposition -->
              <p class="text-lg text-slate-300 max-w-2xl leading-relaxed text-pretty">
                Providing precise, trustworthy legal advisory for mortgage agreements, ancestral property matters, title verification, and complex real estate transactions at Sadiq Centre, Mozang Chungi.
              </p>

              <!-- CTA Buttons -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  :href="phoneHref" 
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-blue-700 hover:bg-blue-600 text-white font-medium text-base transition-all shadow-md focus:outline-hidden focus:ring-2 focus:ring-blue-400"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call Advocate Murtaza</span>
                </a>
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-100 font-medium text-base border border-slate-700 transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-mail" class="size-5" aria-hidden="true" />
                  <span>Send Consultation Message</span>
                </a>
              </div>

              <!-- Quick Key Facts -->
              <div class="pt-6 border-t border-slate-800/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-slate-300 text-xs sm:text-sm">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" />
                  <span>Sadiq Centre, Lytton Rd</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-blue-400 shrink-0" />
                  <span>Mon – Sat: 9 AM – 7 PM</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-blue-400 shrink-0" />
                  <span>Verified Legal Practice</span>
                </div>
              </div>
            </div>

            <!-- Hero Feature Image Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden border border-slate-700/60 shadow-2xl bg-slate-800">
                <img 
                  :src="consultationStockImg" 
                  alt="Legal consultation and contract signing" 
                  class="w-full h-80 sm:h-96 object-cover" 
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-950/40 to-transparent"></div>
                <div class="absolute bottom-0 left-0 right-0 p-6 space-y-2">
                  <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-blue-900/80 text-blue-200 text-xs font-semibold backdrop-blur-xs">
                    <UIcon name="i-lucide-check-circle-2" class="size-3.5" />
                    Client-Focused Advocacy
                  </div>
                  <p class="text-sm font-medium text-white">
                    "He handled my mortgage agreement with extreme professionalism and kept me informed at every step."
                  </p>
                  <p class="text-xs text-slate-400">— Ahmad Raza (Client Review)</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6 sm:py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold font-serif text-slate-900">4.9 / 5.0</div>
              <div class="text-xs sm:text-sm text-slate-600 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                <span>Google Review Rating</span>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold font-serif text-slate-900">Mozang Chungi</div>
              <div class="text-xs sm:text-sm text-slate-600 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-building" class="size-4 text-blue-600" />
                <span>Ground Floor, Sadiq Centre</span>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold font-serif text-slate-900">Mon – Sat</div>
              <div class="text-xs sm:text-sm text-slate-600 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-calendar" class="size-4 text-blue-600" />
                <span>9:00 AM to 7:00 PM</span>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold font-serif text-slate-900">Property Law</div>
              <div class="text-xs sm:text-sm text-slate-600 mt-1 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-file-text" class="size-4 text-blue-600" />
                <span>Real Estate Specialization</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Left Image Stack -->
            <div class="lg:col-span-5 relative">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 bg-white">
                <img 
                  :src="officeStockImg" 
                  alt="Property lawyer legal office in Lahore" 
                  class="w-full h-80 sm:h-96 object-cover" 
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError(officeStockImg)"
                />
              </div>
              <div class="hidden sm:block absolute -bottom-6 -right-6 p-4 rounded-xl bg-white border border-slate-200 shadow-xl max-w-xs">
                <div class="flex items-center gap-3">
                  <div class="p-2.5 rounded-lg bg-blue-50 text-blue-700">
                    <UIcon name="i-lucide-user-check" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-900">Advocate Murtaza</h4>
                    <p class="text-xs text-slate-600">Property & Real Estate Lawyer</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Editorial Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-800 text-xs font-semibold">
                <UIcon name="i-lucide-scale" class="size-3.5" />
                About Legal Practice
              </div>

              <h2 class="text-2xl sm:text-3xl lg:text-4xl font-serif font-bold text-slate-900 leading-tight">
                Clear Legal Solutions for Property Owners, Buyers, and Families in Lahore
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Property Lawyer Lahore, led by Advocate Murtaza, provides dedicated legal consultation and representation for real estate matters across Lahore. Located on the ground floor of Sadiq Centre on Lytton Road, the practice assists clients in navigating property documentation, mortgage contracts, ancestral property issues, and land title verifications.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Navigating real estate laws can be challenging. Our legal guidance focuses on providing clients with clear explanation of legal terms, straightforward risk assessment, and active advocacy during legal proceedings to ensure legal security in property transactions.
              </p>

              <!-- Highlight List -->
              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Mortgage & Contract Support</h3>
                    <p class="text-xs text-slate-600">Thorough drafting and legal review of mortgage agreements.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Ancestral Property Matters</h3>
                    <p class="text-xs text-slate-600">Structured guidance on family property legal proceedings.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Title & Deed Review</h3>
                    <p class="text-xs text-slate-600">Legal verification before completing property acquisitions.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Accessible Office</h3>
                    <p class="text-xs text-slate-600">Ground floor office in Mozang Chungi, Lytton Road.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-colors"
                >
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-800 text-xs font-semibold">
              <UIcon name="i-lucide-briefcase" class="size-3.5" />
              Real Estate Legal Practice
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Comprehensive Real Estate Legal Services
            </h2>
            <p class="text-base text-slate-600 text-pretty">
              Legal advisory tailored to property buyers, sellers, mortgage holders, and families dealing with real estate legal documentation in Lahore.
            </p>
          </div>

          <div class="mt-16 grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-blue-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                <UIcon name="i-lucide-file-signature" class="size-6" />
              </div>
              <h3 class="text-xl font-bold font-serif text-slate-900">Mortgage Agreements & Contracts</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Detailed legal review and drafting of mortgage documents, sale agreements, and real estate contracts to protect client interests during financing.
              </p>
              <ul class="text-xs text-slate-600 space-y-1.5 pt-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Contract drafting & review</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Mortgage terms legal audit</li>
              </ul>
            </div>

            <!-- Service Card 2 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-blue-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <h3 class="text-xl font-bold font-serif text-slate-900">Ancestral Property Matters</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Legal guidance for ancestral property matters, inheritance transfers, partition legal opinion, and dispute resolution for family estates.
              </p>
              <ul class="text-xs text-slate-600 space-y-1.5 pt-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Ancestral legal opinions</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Inheritance & partition legal support</li>
              </ul>
            </div>

            <!-- Service Card 3 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-blue-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="text-xl font-bold font-serif text-slate-900">Property Disputes & Proceedings</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Representation and legal support for property proceedings, court litigation guidance, and dispute management in real estate matters.
              </p>
              <ul class="text-xs text-slate-600 space-y-1.5 pt-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Legal proceedings representation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Litigation strategy & defense</li>
              </ul>
            </div>

            <!-- Service Card 4 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-blue-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                <UIcon name="i-lucide-search-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold font-serif text-slate-900">Title Verification & Deed Verification</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Verification of land ownership records, registry documents, sale deeds, and housing society documents prior to financial transactions.
              </p>
              <ul class="text-xs text-slate-600 space-y-1.5 pt-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Revenue record scrutiny</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Ownership chain verification</li>
              </ul>
            </div>

            <!-- Service Card 5 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-blue-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                <UIcon name="i-lucide-building-2" class="size-6" />
              </div>
              <h3 class="text-xl font-bold font-serif text-slate-900">Real Estate Transfer Guidance</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Step-by-step assistance through real estate transfers, gift deeds, power of attorney, and legal documentation at land registries.
              </p>
              <ul class="text-xs text-slate-600 space-y-1.5 pt-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Registry & transfer documentation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Power of attorney legal vetting</li>
              </ul>
            </div>

            <!-- Service Card 6 -->
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-blue-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-800 flex items-center justify-center">
                <UIcon name="i-lucide-messages-square" class="size-6" />
              </div>
              <h3 class="text-xl font-bold font-serif text-slate-900">Legal Opinions & Consultations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                One-on-one legal consultation to provide clear, actionable opinions regarding complex real estate legal matters and property laws.
              </p>
              <ul class="text-xs text-slate-600 space-y-1.5 pt-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> In-office legal advisory</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3.5 text-blue-600" /> Legal opinion letters</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-900/80 text-blue-300 text-xs font-semibold">
              <UIcon name="i-lucide-award" class="size-3.5" />
              Why Clients Recommend Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white">
              Trusted Advocates Supported by Client Feedback
            </h2>
            <p class="text-base text-slate-300">
              Our legal practice focuses on clear communication, thorough legal preparation, and client support throughout every real estate procedure.
            </p>
          </div>

          <div class="mt-12 grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-3">
              <div class="p-2.5 rounded-lg bg-blue-900/50 text-blue-400 w-fit">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Clarity & Precision</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Navigating complex property laws with clarity and precision to deliver legal understanding for every client.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-3">
              <div class="p-2.5 rounded-lg bg-blue-900/50 text-blue-400 w-fit">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Dedicated Representation</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Advocate Murtaza keeps clients informed at every stage of their legal contracts or property proceedings.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-3">
              <div class="p-2.5 rounded-lg bg-blue-900/50 text-blue-400 w-fit">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Accessible Office Location</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Convenient ground-floor office at Sadiq Centre, Lytton Road, Mozang Chungi for hassle-free in-person meetings.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call to Action Band -->
      <section class="py-14 bg-gradient-to-r from-blue-900 to-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-serif font-bold max-w-2xl mx-auto text-balance">
            Need Legal Advice on a Property or Mortgage Contract in Lahore?
          </h2>
          <p class="text-sm sm:text-base text-blue-100 max-w-xl mx-auto text-pretty">
            Speak directly with Advocate Murtaza or visit our ground-floor office at Sadiq Centre, Mozang Chungi.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a 
              :href="phoneHref" 
              class="px-6 py-3 rounded-xl bg-white text-blue-950 font-bold text-sm hover:bg-slate-100 transition-colors shadow-md"
            >
              Call {{ phoneRaw }}
            </a>
            <a 
              href="#contact" 
              class="px-6 py-3 rounded-xl bg-blue-800/80 hover:bg-blue-700 text-white font-medium text-sm border border-blue-600 transition-colors"
            >
              Send Legal Inquiry
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div class="space-y-3">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-800 text-xs font-semibold">
                <UIcon name="i-lucide-star" class="size-3.5 fill-blue-700" />
                Selected Client Reviews
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                What Our Clients Say
              </h2>
              <p class="text-sm text-slate-600 max-w-xl">
                Read original feedback from individuals and property owners who consulted Property Lawyer Lahore.
              </p>
            </div>

            <!-- Rating Summary Badge -->
            <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs flex items-center gap-4 shrink-0">
              <div class="text-center">
                <div class="text-3xl font-bold font-serif text-slate-900">{{ reviewRating }}</div>
                <div class="flex items-center text-amber-400 justify-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
              </div>
              <div class="text-xs text-slate-500 border-l border-slate-200 pl-4 space-y-1">
                <p class="font-medium text-slate-800">{{ reviewCount }} Google Reviews</p>
                <p>15 Five-Star Ratings</p>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id" 
              class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <!-- Star Display -->
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-600 font-medium">{{ rev.date }}</span>
                </div>

                <p class="text-sm text-slate-700 leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <UAvatar 
                  v-if="rev.avatar" 
                  :src="rev.avatar" 
                  :alt="rev.name" 
                  size="md"
                />
                <div v-else class="size-9 rounded-full bg-slate-200 text-slate-700 flex items-center justify-center font-bold text-xs">
                  {{ rev.name.charAt(0) }}
                </div>
                <div>
                  <h3 class="text-xs font-bold text-slate-900">{{ rev.name }}</h3>
                  <span class="text-[11px] text-slate-600">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-800 text-xs font-semibold">
                <UIcon name="i-lucide-clock" class="size-3.5" />
                Office Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
                Consultation & Opening Hours
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                Advocate Murtaza is available for property law consultations from Monday through Saturday. Visitors are encouraged to schedule an appointment or visit during active office hours.
              </p>
              <div class="p-4 rounded-xl bg-blue-50 border border-blue-100 text-xs sm:text-sm text-blue-900 flex items-start gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                <div>
                  <strong class="font-bold">Timezone:</strong> Asia/Karachi (PKT). Consultations outside standard hours can be requested via phone.
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 shadow-xs space-y-3">
                <h3 class="text-lg font-bold text-slate-900 pb-2 border-b border-slate-200">Weekly Schedule</h3>
                <div class="divide-y divide-slate-200/80">
                  <div 
                    v-for="item in hoursList" 
                    :key="item.day" 
                    class="py-3 flex items-center justify-between text-sm"
                    :class="{ 'font-bold text-blue-900 bg-blue-50/80 px-3 rounded-lg -mx-3': item.isToday }"
                  >
                    <span class="flex items-center gap-2">
                      <span class="text-slate-800">{{ item.day }}</span>
                      <UBadge v-if="item.isToday" size="xs" color="blue" variant="soft">Today</UBadge>
                    </span>
                    <span :class="item.hours === 'Closed' ? 'text-red-600 font-medium' : 'text-slate-700'">
                      {{ item.hours }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Directions Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="space-y-4 text-center max-w-3xl mx-auto mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-800 text-xs font-semibold">
              <UIcon name="i-lucide-map-pin" class="size-3.5" />
              Office Location
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Visit Our Office in Lahore
            </h2>
            <p class="text-slate-600 text-base">
              Located at Sadiq Centre on Lytton Road, Mozang Chungi. Easy ground-floor access for client consultations.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <!-- Office Address Card -->
            <div class="lg:col-span-5 p-8 rounded-2xl bg-white border border-slate-200 shadow-xs space-y-6">
              <div class="space-y-3">
                <h3 class="text-xl font-bold font-serif text-slate-900">Property Lawyer Lahore</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  {{ rawAddress }}
                </p>
              </div>

              <div class="space-y-3 text-sm text-slate-700 pt-4 border-t border-slate-100">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-blue-700 shrink-0" />
                  <a :href="phoneHref" class="font-medium hover:underline">{{ phoneRaw }}</a>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-building-2" class="size-5 text-blue-700 shrink-0" />
                  <span>Ground Floor, Office # 11</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-blue-700 shrink-0" />
                  <span>Plus Code: {{ b?.plus_code || 'H855+2R Lahore' }}</span>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-slate-200 shadow-xs h-96 bg-slate-200 relative">
              <iframe
                title="Property Lawyer Lahore Office Location Map"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                src="https://maps.google.com/maps?q=31.5576092,74.3095712&hl=en&z=16&output=embed"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-blue-800 text-xs font-semibold">
              <UIcon name="i-lucide-help-circle" class="size-3.5" />
              Frequently Asked Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">
              Questions About Property Legal Services
            </h2>
            <p class="text-slate-600 text-base">
              Common questions regarding real estate consultation, mortgage reviews, and office visits.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqItems" 
              :key="index" 
              class="group p-5 rounded-2xl bg-slate-50 border border-slate-200 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-base text-slate-900 focus:outline-hidden">
                <span>{{ faq.label }}</span>
                <span class="ml-4 shrink-0 transition-transform duration-200 group-open:rotate-180 text-blue-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed border-t border-slate-200/80 pt-3">
                {{ faq.content }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-900 text-white border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-900/80 text-blue-300 text-xs font-semibold">
                <UIcon name="i-lucide-mail" class="size-3.5" />
                Contact Office
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white">
                Request a Legal Consultation
              </h2>
              <p class="text-base text-slate-300 leading-relaxed">
                Reach out to Advocate Murtaza regarding property agreements, mortgage documentation, title verifications, or legal opinions.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-800/80 border border-slate-700">
                  <UIcon name="i-lucide-phone" class="size-6 text-blue-400 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-white">Telephone Consultation</h3>
                    <p class="text-xs text-slate-400 mt-0.5">Direct line for inquiries</p>
                    <a :href="phoneHref" class="text-base font-medium text-blue-300 hover:underline mt-1 block">{{ phoneRaw }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-800/80 border border-slate-700">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-white">Office Address</h3>
                    <p class="text-xs text-slate-300 mt-0.5">Office # 11, Ground Floor, Sadiq Centre, Lytton Road, Mozang Chungi, Lahore</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-800/80 border border-slate-700">
                  <UIcon name="i-lucide-clock" class="size-6 text-blue-400 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-white">Hours of Operation</h3>
                    <p class="text-xs text-slate-300 mt-0.5">Monday – Saturday: 9:00 AM – 7:00 PM (Closed Sunday)</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-white text-slate-900 p-8 rounded-2xl shadow-xl border border-slate-200">
              <h3 class="text-xl font-serif font-bold text-slate-900 mb-2">Send Consultation Message</h3>
              <p class="text-sm text-slate-600 mb-6">
                Fill out the form below to prepare your legal inquiry. This form will open your default email application with your message ready to send.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                <!-- Honeypot field for bot suppression -->
                <div class="sr-only" aria-hidden="true">
                  <label for="form-website">Website</label>
                  <input 
                    type="text" 
                    id="form-website" 
                    v-model="formState.honeypot" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <div>
                  <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input 
                    type="text" 
                    id="contact-name" 
                    v-model="formState.name" 
                    autocomplete="name"
                    maxlength="100"
                    required
                    class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:border-blue-700 focus:ring-2 focus:ring-blue-100 text-sm text-slate-900 outline-hidden transition-all"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    placeholder="Advocate / Client Name"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1" role="alert">
                    {{ formErrors.name }}
                  </p>
                </div>

                <div class="grid sm:grid-cols-2 gap-4">
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="formState.email" 
                      autocomplete="email"
                      maxlength="254"
                      required
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:border-blue-700 focus:ring-2 focus:ring-blue-100 text-sm text-slate-900 outline-hidden transition-all"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      placeholder="your.name@example.com"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1" role="alert">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number (Optional)
                    </label>
                    <input 
                      type="tel" 
                      id="contact-phone" 
                      v-model="formState.phone" 
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:border-blue-700 focus:ring-2 focus:ring-blue-100 text-sm text-slate-900 outline-hidden transition-all"
                      placeholder="+92 322 0000000"
                    />
                  </div>
                </div>

                <div>
                  <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                    Legal Inquiry Details <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message" 
                    v-model="formState.message" 
                    rows="4" 
                    maxlength="2000"
                    required
                    class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:border-blue-700 focus:ring-2 focus:ring-blue-100 text-sm text-slate-900 outline-hidden transition-all resize-y"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                    placeholder="Describe your property legal question, mortgage contract query, or title verification request..."
                  ></textarea>
                  <p v-if="formErrors.message" id="err-msg" class="text-xs text-red-600 mt-1" role="alert">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm transition-all shadow-md focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                  >
                    Open Email Application to Send
                  </button>
                </div>

                <p class="text-xs text-slate-500 text-center mt-2">
                  This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback area -->
                <div 
                  v-if="formSubmitted" 
                  class="p-4 rounded-xl bg-blue-50 border border-blue-200 text-xs text-blue-900 space-y-1" 
                  aria-live="polite"
                >
                  <p class="font-bold">Notice:</p>
                  <p>{{ formStatusMessage }}</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid md:grid-cols-12 gap-8 pb-8 border-b border-slate-800">
          <div class="md:col-span-5 space-y-3">
            <h3 class="text-lg font-bold font-serif text-white">{{ businessTitle }}</h3>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Real estate legal advocacy and legal opinions by Advocate Murtaza. Dedicated legal service for mortgage documentation, ancestral property matters, and property title verifications in Lahore.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2 text-xs">
            <h4 class="font-bold text-white text-sm">Quick Links</h4>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Legal Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Consultation Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Office Location</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-2 text-xs">
            <h4 class="font-bold text-white text-sm">Office Contact</h4>
            <p class="text-slate-400">{{ rawAddress }}</p>
            <p class="text-slate-300 font-medium pt-1">Phone: {{ phoneRaw }}</p>
            <p class="text-slate-400">Hours: Mon – Sat (9:00 AM – 7:00 PM)</p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-4">
            <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="hover:text-slate-300 transition-colors">Google Maps Listing</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="phoneHref" 
          class="flex items-center justify-center gap-2 py-2.5 rounded-xl bg-(--brand) text-white font-bold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Advocate</span>
        </a>
        <a 
          :href="mapsLink" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="flex items-center justify-center gap-2 py-2.5 rounded-xl bg-slate-900 text-white font-bold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Get Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* CSS Brand Variables for Property Lawyer Lahore */
.brand-root {
  --brand: #1e3a8a;
  --brand-dark: #1e293b;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}
</style>
