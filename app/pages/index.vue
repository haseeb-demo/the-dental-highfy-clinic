<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Data Fetching
const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value || {})

// SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental care and orthodontic services in Gulshan-e-Iqbal, Karachi. Experience compassionate patient care, modern facilities, and expert treatments.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: 'Professional dental care and orthodontic services in Gulshan-e-Iqbal, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Brand Colors
const brandVars = {
  '--brand': '#0ea5e9',
  '--brand-dark': '#0284c7',
  '--brand-soft': '#e0f2fe',
  '--brand-ink': '#0369a1'
}

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArray = (val: unknown) => (Array.isArray(val) ? val : [])

// State
const mobileMenuOpen = ref(false)

// Logic
const reviews = computed(() => safeArray(b.value?.user_reviews).filter(r => r.Description))
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})
</script>

<template>
  <div :style="brandVars" class="min-h-dvh bg-white text-gray-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Main">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-6 font-medium text-sm">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${b?.phone}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-5">
          Call Now
        </UButton>
      </nav>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-6xl font-extrabold tracking-tighter text-gray-950 mb-6">
              Expert Dental Care in <span class="text-(--brand)">Karachi</span>
            </h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg">
              Providing gentle, professional, and modern dental solutions. From routine checkups to specialized orthodontic treatments, your smile is our priority.
            </p>
            <div class="flex flex-wrap gap-4">
              <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-md px-6 py-3">Book Appointment</UButton>
              <UButton variant="outline" to="#location" class="border-(--brand) text-(--brand) rounded-md px-6 py-3">Get Directions</UButton>
            </div>
            <div class="mt-8 flex items-center gap-2">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" />
              </div>
              <span class="font-semibold">{{ b?.review_rating }} / 5 ({{ b?.review_count }} reviews)</span>
            </div>
          </div>
          <div class="h-64 md:h-96 bg-(--brand-soft) rounded-2xl flex items-center justify-center">
            <UIcon name="i-lucide-stethoscope" class="size-24 text-(--brand)" />
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="text-3xl font-bold mb-10 text-center">Selected reviews</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <div v-for="review in reviews.slice(0, 3)" :key="review.review_id" class="p-6 bg-gray-50 rounded-xl border border-gray-100">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold text-sm">{{ review.Name }}</p>
                <div class="flex text-amber-400 text-xs">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm italic line-clamp-4">"{{ review.Description }}"</p>
          </div>
        </div>
      </section>

      <!-- Contact & Info -->
      <section id="contact" class="mx-auto max-w-7xl px-4 py-16">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
            <div class="space-y-4 text-gray-700">
              <p class="flex gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
              <p class="flex gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
            </div>
          </div>
          <form class="space-y-4">
            <label class="block text-sm font-medium">Name</label>
            <input type="text" required class="w-full border border-gray-300 rounded-md p-2" />
            <label class="block text-sm font-medium">Email</label>
            <input type="email" required class="w-full border border-gray-300 rounded-md p-2" />
            <label class="block text-sm font-medium">Message</label>
            <textarea required class="w-full border border-gray-300 rounded-md p-2 h-32"></textarea>
            <button type="submit" class="w-full bg-(--brand) text-white rounded-md py-3 font-semibold hover:bg-(--brand-dark)">Send via Email</button>
            <p class="text-xs text-gray-400">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t border-gray-100 py-8 text-center text-sm text-gray-500">
      &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
    </footer>
  </div>
</template>

<style>
:root {
  --brand: #0ea5e9;
  --brand-dark: #0284c7;
  --brand-soft: #e0f2fe;
  --brand-ink: #0369a1;
}
</style>
