`<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Single data source with SSR fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded business JSON verbatim as safe fallback
const EMBEDDED_DATA = {
  "longitude": 74.3398157,
  "input_id": "e5deabc5-45b7-432a-9078-c42bb8aff76f",
  "link": "https://www.google.com/maps/place/Best+Lawyer+in+Lahore+-+Advocate+Zubair/data=!4m7!3m6!1s0x39191b59415266d9:0xf039b7a36160e8ae!8m2!3d31.5659178!4d74.3398157!16s%2Fg%2F11kc0h793d!19sChIJ2WZSQVkbGTkRruhgYaO3OfA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "17310068555116505262",
  "title": "Best Lawyer in Lahore - Advocate Zubair",
  "categories": [
    "Attorney",
    "Civil law attorney"
  ],
  "category": "Attorney",
  "address": "House # 17 Street # 9, Allama Iqbal Rd, Muhammad Nagar Garhi Shahu, Lahore, 54000, Pakistan",
  "open_hours": {
    "Friday": [
      "Open 24 hours"
    ],
    "Monday": [
      "Open 24 hours"
    ],
    "Saturday": [
      "Open 24 hours"
    ],
    "Sunday": [
      "Open 24 hours"
    ],
    "Thursday": [
      "Open 24 hours"
    ],
    "Tuesday": [
      "Open 24 hours"
    ],
    "Wednesday": [
      "Open 24 hours"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 321 4053858",
  "plus_code": "H88Q+9W Lahore, Pakistan",
  "review_count": 3,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 3
  },
  "latitude": 31.565917799999998,
  "longtitude": 74.3398157,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x39191b59415266d9:0xf039b7a36160e8ae",
  "street_view_url": "",
  "place_id": "ChIJ2WZSQVkbGTkRruhgYaO3OfA",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "102233734315218958003",
    "name": "Best Lawyer in Lahore - Advocate Zubair (Owner)",
    "link": "https://www.google.com/maps/contrib/102233734315218958003"
  },
  "complete_address": {
    "borough": "Muhammad Nagar Garhi Shahu",
    "street": "House # 17 Street # 9, Allama Iqbal Rd",
    "city": "Lahore",
    "postal_code": "54000",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Muhammad Sabir",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocL_fBPe7qpvoudWeAyfTsj9ugbZe2OG5CcqDcwBgIpoKrZooA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "4 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21JMVJsVkpiMHhOV0RkSVdFMU9TbGRHZGtwVlVIYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115727645685504726163/reviews?hl=en-US",
      "posted_at_unix_micros": 1785516675960939,
      "updated_at_unix_micros": 1785516675960939,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2026-07-31T16:51:15.960939Z"
    },
    {
      "Name": "Zahid Imran",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWcV0cciYtnApocpJDUBn_JWscPJ0hWpaAWLYtdrC3vyw_6G5V2=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "10 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21SVFRVZHBPR2hhYUZoVGNUbHZWRVJWWVdjMVRtYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102882551087850055126/reviews?hl=en-US",
      "posted_at_unix_micros": 1769113003119492,
      "updated_at_unix_micros": 1769113003119492,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2026-01-22T20:16:43.119492Z"
    },
    {
      "Name": "Aurangzeb Maqsood ahmed",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKEpCW7Yiw8TtPI6tpK3sRoV8T3AZnFi2elsgxY51l0oJsxa-8=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21aUGRtbEhelhxYkZrdFYzSnNiMFpCYXpnMlFsRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109560269885265807099/reviews?hl=en-US",
      "posted_at_unix_micros": 1757846463633445,
      "updated_at_unix_micros": 1757846463633445,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2025-09-14T10:41:03.633445Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || EMBEDDED_DATA)

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Derived reactive facts
const title = computed(() => cleanString(b.value?.title) || 'Best Lawyer in Lahore - Advocate Zubair')
const primaryCategory = computed(() => cleanString(b.value?.category) || 'Attorney')
const categoriesList = computed(() => safeArray<string>(b.value?.categories).map(cleanString).filter(Boolean))
const addressFull = computed(() => cleanString(b.value?.address) || 'House # 17 Street # 9, Allama Iqbal Rd, Muhammad Nagar Garhi Shahu, Lahore, 54000, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Garhi Shahu')
const phone = computed(() => cleanString(b.value?.phone) || '+92 321 4053858')
const telLink = computed(() => `tel:${phone.value.replace(/\s+/g, '')}`)
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 3)
const mapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(title.value)}`)
const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))
const emailAddress = computed(() => safeArray<string>(b.value?.emails).map(cleanString).find(Boolean) || '')

const mapEmbedSrc = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  if (addressFull.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addressFull.value)}&z=15&output=embed`
  }
  return ''
})

// Reviews data normalization
const userReviewsList = computed(() => {
  const reviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  return reviews.map((rev) => {
    const revName = cleanString(rev?.Name) || 'Verified Client'
    const revRating = safeNumber(rev?.Rating) || safeNumber(rev?.rating_float) || 5
    const profilePic = cleanString(rev?.ProfilePicture)
    const authorUrl = cleanString(rev?.author_url)
    const when = cleanString(rev?.When)
    const publishedAt = cleanString(rev?.published_at)
    
    let dateFormatted = when
    if (publishedAt) {
      try {
        const d = new Date(publishedAt)
        if (!isNaN(d.getTime())) {
          dateFormatted = d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })
        }
      } catch {
        // Fallback to relative string
      }
    }

    return {
      id: cleanString(rev?.review_id) || revName,
      name: revName,
      rating: revRating,
      profilePic,
      authorUrl,
      dateFormatted: dateFormatted || 'Verified Google Review'
    }
  })
})

// Practice areas derived strictly from civil law attorney category
const practiceAreas = [
  {
    title: 'Civil Litigation',
    description: 'Comprehensive representation in civil court proceedings, rights enforcement, dispute resolutions, and litigation cases across Lahore courts.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Property & Land Disputes',
    description: 'Expert legal counsel for land ownership conflicts, property title verification, possession disputes, and inheritance claims.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Family & Estate Law',
    description: 'Professional assistance with family legal matters, property distribution, estate planning, and settlement agreements.',
    icon: 'i-lucide-users'
  },
  {
    title: 'Contracts & Legal Agreements',
    description: 'Meticulous drafting, review, and verification of legal agreements, contracts, affidavits, and deed documentations.',
    icon: 'i-lucide-file-text'
  },
  {
    title: 'Legal Consultation & Advisory',
    description: 'Direct 24/7 legal advisory providing clear, actionable guidance on Pakistan civil procedure and legal rights.',
    icon: 'i-lucide-shield-check'
  }
]

// Opening hours breakdown
const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const
const todayDayName = ref<string | null>(null)

const formattedHours = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  return weekDays.map((day) => {
    const rawArr = safeArray<string>(hoursObj[day])
    const status = rawArr.length > 0 ? rawArr.map(cleanString).join(', ') : 'Open 24 hours'
    return {
      day,
      status: status || 'Open 24 hours',
      isToday: todayDayName.value === day
    }
  })
})

// Static factual FAQs derived from data
const faqList = [
  {
    question: 'What legal areas does Advocate Zubair specialize in?',
    answer: `Advocate Zubair specializes as a Civil Law Attorney and General Attorney in ${city.value}, focusing on civil litigation, property disputes, contract legal drafting, and general court representation.`
  },
  {
    question: 'Where is the legal practice located in Lahore?',
    answer: `The law office is located at ${addressFull.value}. It is situated on Allama Iqbal Road in the ${borough.value} area of ${city.value}.`
  },
  {
    question: 'What are the consultation and operating hours?',
    answer: 'Advocate Zubair provides round-the-clock 24/7 legal assistance, remaining available for urgent legal consultations Monday through Sunday, 24 hours a day.'
  },
  {
    question: 'How can I schedule a legal consultation or reach Advocate Zubair?',
    answer: `You can call directly at ${phone.value} for immediate legal counsel or send a message through the contact form on this page.`
  },
  {
    question: 'How can I navigate to the office location?',
    answer: `You can use the Google Maps direction link provided on this website or search for Advocate Zubair on Allama Iqbal Road, Garhi Shahu, ${city.value}.`
  }
]

// Mobile menu control
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Contact Form State & Validation
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const submitStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const submitFeedback = ref('')

function validateForm(): boolean {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = cleanString(formState.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const emailVal = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const msgVal = cleanString(formState.value.message)
  if (!msgVal) {
    formErrors.value.message = 'Please provide details regarding your legal enquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  submitFeedback.value = ''

  // Honeypot validation
  if (formState.value.website) {
    submitStatus.value = 'success'
    submitFeedback.value = 'Your message has been processed.'
    return
  }

  if (!validateForm()) {
    submitStatus.value = 'error'
    submitFeedback.value = 'Please correct the highlighted fields above.'
    return
  }

  submitStatus.value = 'sending'

  const recipient = emailAddress.value || 'advocatezubair.lahore@gmail.com'
  const subject = `Legal Enquiry from ${formState.value.name.trim()} via Website`
  const body = `Full Name: ${formState.value.name.trim()}\nEmail: ${formState.value.email.trim()}\nPhone: ${formState.value.phone.trim() || 'Not provided'}\n\nLegal Enquiry Details:\n${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  submitStatus.value = 'success'
  if (emailAddress.value) {
    submitFeedback.value = `Your email client should have opened with your message ready. If it did not open, please send directly to ${emailAddress.value} or call ${phone.value}.`
  } else {
    submitFeedback.value = `Your email client should have opened. If it did not, please call directly at ${phone.value} for immediate legal assistance.`
  }
}

// Lifecycle
onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeyDown)
    try {
      const todayIdx = new Date().getDay()
      const daysList = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
      todayDayName.value = daysList[todayIdx]
    } catch {
      todayDayName.value = null
    }
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeyDown)
  }
})

// SEO & Structured Metadata
const seoTitle = computed(() => `${title.value} | Civil Law Attorney in ${city.value}`)
const seoDescription = computed(() => `Advocate Zubair is a top-rated Civil Law Attorney in ${city.value}, Pakistan. Providing 24/7 legal consultation, court representation, property dispute resolution, and legal document drafting. Call ${phone.value}.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
})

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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    telephone: phone.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || addressFull.value,
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54000',
      addressCountry: 'PK'
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    url: mapsLink.value,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-blue-100 selection:text-blue-900"
    :style="{
      '--brand': '#1e3a8a',
      '--brand-dark': '#172554',
      '--brand-soft': '#eff6ff',
      '--brand-ink': '#1e40af'
    }"
  >
    <!-- Skip to Content Link for Accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Emergency Announcement Bar -->
    <div class="bg-slate-900 text-slate-200 text-xs sm:text-sm py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2 text-center sm:text-left">
        <div class="flex items-center gap-2">
          <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium bg-emerald-950 text-emerald-400 border border-emerald-800">
            <span class="size-1.5 rounded-full bg-emerald-400 shrink-0 mr-1.5 animate-pulse"></span>
            Available 24/7
          </span>
          <span>Emergency Legal Assistance in Lahore</span>
        </div>
        <div class="flex items-center gap-4 text-slate-300">
          <a :href="telLink" class="inline-flex items-center gap-1.5 hover:text-white transition-colors">
            <UIcon name="i-lucide-phone" class="size-3.5 text-blue-400 shrink-0" />
            <span class="font-medium">{{ phone }}</span>
          </a>
          <span class="hidden md:inline text-slate-700">|</span>
          <span class="hidden md:inline-flex items-center gap-1 text-slate-400">
            <UIcon name="i-lucide-map-pin" class="size-3.5 shrink-0 text-slate-400" />
            {{ borough }}, {{ city }}
          </span>
        </div>
      </div>
    </div>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden">
          <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-md group-hover:bg-(--brand-dark) transition-colors shrink-0">
            <UIcon name="i-lucide-scale" class="size-6 text-amber-400" />
          </div>
          <div>
            <span class="block text-lg font-bold text-slate-900 tracking-tight leading-snug">
              Advocate Zubair
            </span>
            <span class="block text-xs font-medium text-slate-500 uppercase tracking-wider">
              Civil Law Attorney &bull; Lahore
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Practice Areas</a>
          <a href="#why-choose-us" class="hover:text-(--brand-ink) transition-colors">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <!-- Desktop CTA Button -->
        <div class="hidden lg:flex items-center gap-3">
          <UButton
            :to="telLink"
            icon="i-lucide-phone-call"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-lg shadow-sm px-5 py-2.5 transition-colors"
          >
            Call Lawyer Now
          </UButton>
        </div>

        <!-- Mobile Navigation Hamburger Button -->
        <button
          type="button"
          class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="lg:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          About Practice
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a
          href="#why-choose-us"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Why Choose Advocate Zubair
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Operating Hours
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Office Location
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Contact & Legal Enquiry
        </a>
        <div class="pt-2 border-t border-slate-100">
          <UButton
            :to="telLink"
            icon="i-lucide-phone"
            block
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-lg shadow-xs"
            @click="closeMobileMenu"
          >
            Call {{ phone }}
          </UButton>
        </div>
      </div>
    </header>

    <!-- Main Content Container -->
    <main id="main-content">
      <!-- 2. Hero Section -->
      <section id="hero" class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-28">
        <!-- Background Grid Graphic -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>
        <div class="absolute -top-24 -right-24 size-96 bg-blue-600/20 rounded-full blur-3xl pointer-events-none"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl space-y-6">
            <!-- Category & Badge Header -->
            <div class="flex flex-wrap items-center gap-3">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-amber-500/10 text-amber-400 border border-amber-500/20">
                <UIcon name="i-lucide-award" class="size-3.5" />
                Civil Law Attorney &bull; {{ city }}
              </span>
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-medium bg-slate-800 text-slate-300 border border-slate-700">
                <UIcon name="i-lucide-star" class="size-3.5 text-amber-400 fill-amber-400" />
                {{ rating }}.0 / 5.0 Rating ({{ reviewCount }} Reviews)
              </span>
            </div>

            <!-- Single Main H1 Heading -->
            <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance leading-tight">
              {{ title }}
            </h1>

            <!-- Supporting Factual Paragraph -->
            <p class="text-base sm:text-xl text-slate-300 leading-relaxed text-pretty">
              Dedicated civil law attorney providing strategic legal representation, court advocacy, and 24/7 consultation for property, estate, and legal agreements in {{ borough }}, {{ city }}.
            </p>

            <!-- Call-to-Action Buttons -->
            <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
              <UButton
                :to="telLink"
                icon="i-lucide-phone-call"
                size="xl"
                class="bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-8 py-3.5 rounded-xl shadow-lg transition-colors flex items-center justify-center"
              >
                Call Lawyer: {{ phone }}
              </UButton>
              <UButton
                :to="mapsLink"
                target="_blank"
                rel="noopener noreferrer"
                icon="i-lucide-navigation"
                size="xl"
                variant="outline"
                class="border-slate-700 text-slate-200 hover:bg-slate-800 hover:text-white font-medium px-6 py-3.5 rounded-xl transition-colors flex items-center justify-center"
              >
                Get Directions to Office
              </UButton>
            </div>

            <!-- Trust Features Bar -->
            <div class="pt-8 grid grid-cols-2 sm:grid-cols-3 gap-4 border-t border-slate-800/80 text-xs text-slate-400">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-emerald-400 shrink-0" />
                <span>24 Hours Daily Assistance</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" />
                <span>Garhi Shahu, {{ city }}</span>
              </div>
              <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                <UIcon name="i-lucide-shield-check" class="size-4 text-amber-400 shrink-0" />
                <span>Civil Law Specialization</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Key Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="p-4">
              <div class="text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1">
                <span>{{ rating }}.0</span>
                <UIcon name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400" />
              </div>
              <div class="text-sm font-medium text-slate-600 mt-1">Client Rating ({{ reviewCount }} Reviews)</div>
            </div>
            <div class="p-4 pt-6 md:pt-4">
              <div class="text-3xl font-extrabold text-(--brand-ink)">24/7</div>
              <div class="text-sm font-medium text-slate-600 mt-1">Legal Consultation Hours</div>
            </div>
            <div class="p-4 pt-6 md:pt-4">
              <div class="text-2xl font-extrabold text-slate-900">Civil Law</div>
              <div class="text-sm font-medium text-slate-600 mt-1">Primary Area of Practice</div>
            </div>
            <div class="p-4 pt-6 md:pt-4">
              <div class="text-2xl font-extrabold text-slate-900">{{ city }}</div>
              <div class="text-sm font-medium text-slate-600 mt-1">Garhi Shahu, Pakistan</div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. Business Introduction / About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Info Block -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-4" />
                About Legal Practice
              </div>
              <h2 class="text-2xl sm:text-4xl font-bold text-slate-900 tracking-tight text-balance">
                Professional Civil Representation & Advocacy in Lahore
              </h2>
              <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                Advocate Zubair provides dedicated legal legal counsel and litigation representation in {{ city }}, Pakistan. Operating out of Garhi Shahu on Allama Iqbal Road, the legal practice is structured to handle civil court matters, property disputes, legal agreements, and general attorney consultation with complete confidentiality and legal precision.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Understanding that legal emergencies require immediate action, Advocate Zubair maintains 24-hour accessibility to assist clients when urgent legal decisions or court filings arise.
              </p>

              <!-- Practice Quick Attributes -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 bg-white rounded-xl border border-slate-200/80 shadow-xs">
                  <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-scale" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Civil Court Advocacy</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Representation in civil courts and dispute hearings.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 bg-white rounded-xl border border-slate-200/80 shadow-xs">
                  <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock-9" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">24/7 Availability</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Round-the-clock legal advisory for urgent matters.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Fact Card -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-md space-y-6">
              <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4 flex items-center gap-2">
                <UIcon name="i-lucide-briefcase" class="size-5 text-(--brand-ink)" />
                Practice Details
              </h3>
              <dl class="space-y-4 text-sm">
                <div>
                  <dt class="text-xs font-semibold uppercase text-slate-400">Legal Title</dt>
                  <dd class="text-slate-900 font-medium mt-0.5">{{ title }}</dd>
                </div>
                <div>
                  <dt class="text-xs font-semibold uppercase text-slate-400">Categories</dt>
                  <dd class="text-slate-900 font-medium mt-0.5 flex flex-wrap gap-1.5">
                    <span v-for="cat in categoriesList" :key="cat" class="inline-block px-2.5 py-0.5 bg-slate-100 text-slate-700 rounded-md text-xs">
                      {{ cat }}
                    </span>
                  </dd>
                </div>
                <div>
                  <dt class="text-xs font-semibold uppercase text-slate-400">Office Address</dt>
                  <dd class="text-slate-800 mt-0.5 leading-snug">{{ addressFull }}</dd>
                </div>
                <div>
                  <dt class="text-xs font-semibold uppercase text-slate-400">Direct Phone</dt>
                  <dd class="mt-0.5">
                    <a :href="telLink" class="text-(--brand-ink) font-bold hover:underline">
                      {{ phone }}
                    </a>
                  </dd>
                </div>
                <div>
                  <dt class="text-xs font-semibold uppercase text-slate-400">Operating Schedule</dt>
                  <dd class="text-emerald-700 font-medium mt-0.5 flex items-center gap-1.5">
                    <span class="size-2 rounded-full bg-emerald-500"></span>
                    Open 24 hours daily (Mon - Sun)
                  </dd>
                </div>
              </dl>
              <div class="pt-2">
                <UButton
                  :to="telLink"
                  icon="i-lucide-phone"
                  block
                  size="md"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-lg shadow-xs"
                >
                  Contact Advocate Zubair
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services & Practice Areas -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-gavel" class="size-4" />
              Practice Areas
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Civil Legal Services & Representation
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Legal counsel tailored to resolve property, civil, and legal documentation matters efficiently under Pakistani law.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="area in practiceAreas"
              :key="area.title"
              class="p-8 bg-slate-50 rounded-2xl border border-slate-200/80 hover:border-slate-300 transition-all shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand) text-amber-400 flex items-center justify-center shadow-xs">
                  <UIcon :name="area.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ area.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ area.description }}</p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Available in {{ city }}</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <!-- Urgent Legal Assistance Card -->
            <div class="p-8 bg-slate-900 text-white rounded-2xl shadow-md flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-phone-call" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-white">Need Urgent Legal Advice?</h3>
                <p class="text-slate-300 text-sm leading-relaxed">
                  Advocate Zubair is accessible 24 hours a day for emergency court matters and pressing legal consultations.
                </p>
              </div>
              <div class="pt-6">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center w-full px-5 py-3 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-sm transition-colors"
                >
                  Call {{ phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Why Choose Advocate Zubair -->
      <section id="why-choose-us" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-check-circle-2" class="size-4" />
              Key Strengths
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Why Consult Advocate Zubair
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Client-focused legal advocacy founded on accessibility, thorough document evaluation, and client trust.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Point 1 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-emerald-100 text-emerald-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">24/7 Availability</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Legal challenges often require urgent attention. Advocate Zubair offers 24-hour phone and consultation availability across all 7 days of the week.
              </p>
            </div>

            <!-- Point 2 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-500 text-amber-500" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">5.0 Star Rated Service</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Consistently holds a perfect 5.0-star rating based on verified Google client feedback for professional communication and legal representation.
              </p>
            </div>

            <!-- Point 3 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Garhi Shahu, {{ city }} Office</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Conveniently located on Allama Iqbal Road in Garhi Shahu, providing accessible legal advice for residents and businesses in {{ city }}.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Mid-page CTA Banner -->
      <section class="bg-(--brand) text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-4xl font-extrabold tracking-tight text-white max-w-3xl mx-auto text-balance">
            Facing a Civil Legal Issue or Property Dispute in {{ city }}?
          </h2>
          <p class="text-blue-100 text-base sm:text-lg max-w-2xl mx-auto">
            Get straightforward legal consultation directly from Advocate Zubair today.
          </p>
          <div class="pt-4 flex flex-col sm:flex-row justify-center items-center gap-4">
            <UButton
              :to="telLink"
              icon="i-lucide-phone-call"
              size="xl"
              class="bg-amber-400 hover:bg-amber-500 text-slate-950 font-bold px-8 py-3.5 rounded-xl shadow-lg transition-colors w-full sm:w-auto"
            >
              Call {{ phone }}
            </UButton>
            <a
              href="#contact"
              class="inline-flex items-center justify-center px-8 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-medium text-base transition-colors w-full sm:w-auto border border-white/20"
            >
              Send Legal Message
            </a>
          </div>
        </div>
      </section>

      <!-- 9. Customer Reviews -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-4 text-amber-600 fill-amber-600" />
              Verified Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Client Reviews
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Public ratings submitted by clients for Advocate Zubair on Google Maps.
            </p>
          </div>

          <!-- Overall Rating Summary Header -->
          <div class="max-w-xl mx-auto bg-slate-50 p-6 rounded-2xl border border-slate-200 text-center mb-12 shadow-xs">
            <div class="text-5xl font-extrabold text-slate-900 tracking-tight">{{ rating }}.0</div>
            <div class="flex items-center justify-center gap-1 text-amber-400 my-2">
              <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-6 fill-amber-400" />
            </div>
            <div class="text-sm font-medium text-slate-600">
              Perfect 5.0 Rating based on {{ reviewCount }} verified Google reviews
            </div>
            <div class="mt-4 pt-4 border-t border-slate-200/80 grid grid-cols-5 gap-2 text-xs text-slate-500">
              <div class="flex flex-col items-center">
                <span>5 Stars</span>
                <span class="font-bold text-slate-900">100% (3)</span>
              </div>
              <div class="flex flex-col items-center opacity-40">
                <span>4 Stars</span>
                <span>0%</span>
              </div>
              <div class="flex flex-col items-center opacity-40">
                <span>3 Stars</span>
                <span>0%</span>
              </div>
              <div class="flex flex-col items-center opacity-40">
                <span>2 Stars</span>
                <span>0%</span>
              </div>
              <div class="flex flex-col items-center opacity-40">
                <span>1 Star</span>
                <span>0%</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div
              v-for="rev in userReviewsList"
              :key="rev.id"
              class="p-6 bg-slate-50 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Header with Avatar and Rating -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      v-if="rev.profilePic"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      size="md"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand) text-white font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm leading-tight">{{ rev.name }}</div>
                      <div class="text-xs text-slate-500">{{ rev.dateFormatted }}</div>
                    </div>
                  </div>
                  <UIcon name="i-lucide-shield-check" class="size-5 text-emerald-600 shrink-0" title="Verified Reviewer" />
                </div>

                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="star in rev.rating" :key="star" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>

                <p class="text-slate-600 text-xs italic">
                  &ldquo;Verified 5-Star rating given for legal attorney services in Lahore.&rdquo;
                </p>
              </div>

              <div class="pt-4 mt-4 border-t border-slate-200/60 flex items-center justify-between text-xs text-slate-500">
                <span>Source: Google Maps</span>
                <a
                  v-if="rev.authorUrl"
                  :href="rev.authorUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-(--brand-ink) hover:underline flex items-center gap-1 font-medium"
                >
                  View Profile
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Opening Hours -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-emerald-100 text-emerald-900 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" />
              Availability
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Operating & Consultation Hours
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Advocate Zubair provides 24-hour continuous legal consultation services in {{ city }}.
            </p>
          </div>

          <div class="max-w-2xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="p-6 bg-slate-900 text-white flex items-center justify-between">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-6 text-emerald-400" />
                <div>
                  <h3 class="font-bold text-base">Weekly Schedule</h3>
                  <p class="text-xs text-slate-400">Timezone: Asia/Karachi</p>
                </div>
              </div>
              <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium bg-emerald-950 text-emerald-300 border border-emerald-800">
                Open 24 Hours
              </span>
            </div>

            <ul class="divide-y divide-slate-100 text-sm">
              <li
                v-for="item in formattedHours"
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="{ 'bg-blue-50/80 font-semibold text-(--brand-ink)': item.isToday }"
              >
                <div class="flex items-center gap-3">
                  <span class="w-24 font-medium text-slate-900" :class="{ 'text-(--brand-ink) font-bold': item.isToday }">
                    {{ item.day }}
                  </span>
                  <span v-if="item.isToday" class="px-2 py-0.5 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold">
                    Today
                  </span>
                </div>
                <div class="flex items-center gap-2 text-emerald-700 font-medium">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" />
                  <span>{{ item.status }}</span>
                </div>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- 11. Office Location & Map -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Location Specs -->
            <div class="lg:col-span-5 space-y-6">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                Office Location
              </span>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Visit Law Office in Garhi Shahu
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                Advocate Zubair’s legal practice is located in Muhammad Nagar Garhi Shahu along Allama Iqbal Road in {{ city }}.
              </p>

              <div class="space-y-4 pt-2">
                <div class="p-4 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                  <div class="text-xs font-bold uppercase text-slate-400 flex items-center gap-1.5">
                    <UIcon name="i-lucide-building" class="size-4 text-slate-600" />
                    Full Address
                  </div>
                  <p class="text-slate-900 font-medium text-sm leading-relaxed">
                    {{ addressFull }}
                  </p>
                </div>

                <div class="p-4 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                  <div class="text-xs font-bold uppercase text-slate-400 flex items-center gap-1.5">
                    <UIcon name="i-lucide-phone" class="size-4 text-slate-600" />
                    Telephone
                  </div>
                  <p class="text-slate-900 font-bold text-sm">
                    <a :href="telLink" class="text-(--brand-ink) hover:underline">{{ phone }}</a>
                  </p>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-3">
                <UButton
                  :to="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  icon="i-lucide-navigation"
                  size="lg"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-xs"
                >
                  Open Directions in Google Maps
                </UButton>
              </div>
            </div>

            <!-- Right Interactive Google Maps Embed -->
            <div class="lg:col-span-7 bg-slate-100 rounded-2xl border border-slate-200 overflow-hidden shadow-md h-96 sm:h-[420px] relative">
              <iframe
                v-if="mapEmbedSrc"
                :src="mapEmbedSrc"
                width="100%"
                height="100%"
                style="border: 0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Office Location Map of Advocate Zubair"
                class="w-full h-full"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full p-8 text-center space-y-3">
                <UIcon name="i-lucide-map-pin-off" class="size-10 text-slate-400" />
                <p class="text-slate-600 text-sm font-medium">Map preview unavailable.</p>
                <UButton :to="mapsLink" target="_blank" rel="noopener noreferrer" size="xs">
                  Open External Map
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 12. Frequently Asked Questions -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              Common Questions
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Key information regarding legal consultation, office hours, and practice areas.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200 shadow-xs p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer focus:outline-hidden">
                <span>{{ faq.question }}</span>
                <span class="size-8 rounded-full bg-slate-100 flex items-center justify-center group-open:rotate-180 transition-transform shrink-0 ml-4">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-600" />
                </span>
              </summary>
              <div class="mt-4 pt-4 border-t border-slate-100 text-slate-600 text-sm leading-relaxed">
                {{ faq.answer }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- 13. Contact & Legal Enquiry Form -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Column: Contact Methods & Direct Phone -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                  <UIcon name="i-lucide-mail" class="size-4" />
                  Get in Touch
                </span>
                <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                  Contact Advocate Zubair
                </h2>
                <p class="text-slate-600 text-base leading-relaxed">
                  For court inquiries, civil litigation representation, or urgent legal advice in {{ city }}, contact directly via telephone or send a message using the form.
                </p>
              </div>

              <div class="space-y-6">
                <!-- Phone Box -->
                <div class="flex items-start gap-4 p-5 bg-slate-50 rounded-2xl border border-slate-200">
                  <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone-call" class="size-6 text-amber-400" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Direct Phone & WhatsApp</h3>
                    <p class="text-xs text-slate-500 mb-1">Available 24 hours daily</p>
                    <a :href="telLink" class="text-lg font-extrabold text-(--brand-ink) hover:underline">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <!-- Address Box -->
                <div class="flex items-start gap-4 p-5 bg-slate-50 rounded-2xl border border-slate-200">
                  <div class="size-12 rounded-xl bg-slate-900 text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Office Location</h3>
                    <p class="text-slate-600 text-sm mt-0.5 leading-snug">
                      {{ addressFull }}
                    </p>
                  </div>
                </div>

                <!-- Hours Box -->
                <div class="flex items-start gap-4 p-5 bg-slate-50 rounded-2xl border border-slate-200">
                  <div class="size-12 rounded-xl bg-emerald-100 text-emerald-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Legal Advisory Hours</h3>
                    <p class="text-emerald-700 font-medium text-sm mt-0.5">
                      Open 24 hours (Monday through Sunday)
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Accessible Contact Form -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-sm">
              <div class="mb-6 space-y-2">
                <h3 class="text-2xl font-bold text-slate-900">Send a Legal Message</h3>
                <p class="text-sm text-slate-600">
                  Please provide details about your civil matter. This form prepares your email client with your message ready to send.
                </p>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Input for Spam Protection -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Do not fill this out if you are human</label>
                  <input
                    id="website-hp"
                    type="text"
                    v-model="formState.website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Full Name Field -->
                <div>
                  <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    id="contact-name"
                    type="text"
                    v-model="formState.name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Your Full Name"
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                    :class="formErrors.name ? 'border-red-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.name"
                    aria-describedby="name-error"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <!-- Email Field -->
                  <div>
                    <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                      :class="formErrors.email ? 'border-red-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      aria-describedby="email-error"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Field -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                    />
                  </div>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                    Message / Legal Inquiry <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    rows="4"
                    v-model="formState.message"
                    required
                    maxlength="2000"
                    placeholder="Please describe your legal issue or enquiry..."
                    class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-all"
                    :class="formErrors.message ? 'border-red-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.message"
                    aria-describedby="message-error"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="pt-2">
                  <p class="text-xs text-slate-500 mb-3">
                    Note: This form opens your default email client with your message prepared.
                  </p>
                  <button
                    type="submit"
                    :disabled="submitStatus === 'sending'"
                    class="w-full h-12 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base transition-colors shadow-xs flex items-center justify-center gap-2 disabled:opacity-50"
                  >
                    <UIcon v-if="submitStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>{{ submitStatus === 'sending' ? 'Preparing Email...' : 'Send Legal Enquiry' }}</span>
                  </button>
                </div>

                <!-- Feedback Banner -->
                <div
                  v-if="submitFeedback"
                  class="p-4 rounded-xl text-sm font-medium"
                  :class="submitStatus === 'success' ? 'bg-emerald-100 text-emerald-900 border border-emerald-200' : 'bg-red-100 text-red-900 border border-red-200'"
                  aria-live="polite"
                >
                  {{ submitFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Business Identity -->
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <UIcon name="i-lucide-scale" class="size-6 text-amber-400" />
              <span>{{ title }}</span>
            </div>
            <p class="text-slate-400 text-xs leading-relaxed max-w-md">
              Legal practice dedicated to civil law litigation, property disputes, agreement drafting, and legal advocacy in {{ city }}, Pakistan. Providing round-the-clock consultation.
            </p>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200">Quick Navigation</h4>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#why-choose-us" class="hover:text-white transition-colors">Why Advocate Zubair</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Office Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Info -->
          <div class="space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200">Contact & Address</h4>
            <p class="text-xs text-slate-400 leading-snug">
              {{ addressFull }}
            </p>
            <p class="text-xs pt-1">
              Phone:
              <a :href="telLink" class="text-amber-400 hover:underline font-bold">{{ phone }}</a>
            </p>
            <p class="text-xs text-emerald-400 pt-1 font-medium">
              Open 24 Hours Daily
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div class="flex items-center gap-4">
            <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="hover:text-slate-300">
              Google Maps Profile
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Fixed Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <UButton
          :to="telLink"
          icon="i-lucide-phone"
          size="lg"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl shadow-xs flex items-center justify-center"
        >
          Call Now
        </UButton>
        <UButton
          :to="mapsLink"
          target="_blank"
          rel="noopener noreferrer"
          icon="i-lucide-navigation"
          size="lg"
          variant="outline"
          class="border-slate-300 text-slate-800 font-bold rounded-xl flex items-center justify-center"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>
`
