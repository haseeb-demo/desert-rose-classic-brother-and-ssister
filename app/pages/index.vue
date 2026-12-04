<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Desert Rose Classic Brother and SSister",
  category: "Wedding planner",
  address: "17 G9/2, E-9/4 E-9, Islamabad, 44000, Pakistan",
  phone: "+92 301 3024849",
  latitude: 33.7142219,
  longitude: 73.02110789999999,
  place_id: "ChIJW9iXE2W_3zgRp35-asQSJVg",
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  }
}

const theme = {
  brand: "#D97757",
  brandDark: "#B85D3F",
  brandSoft: "#FFF5F1",
  brandInk: "#9D4B31"
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional wedding planning services in Islamabad. Contact ${business.title} at ${business.phone} for your wedding event needs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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
  defineLocalBusiness({
    name: business.title,
    address: {
      addressLocality: business.address,
      addressCountry: 'PK'
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone
  })
])

const isMobileMenuOpen = ref(false)
const navLinks = [
  { label: 'Home', href: '#' },
  { label: 'Contact', href: '#contact' }
]

const telHref = computed(() => `tel:${business.phone.replace(/\s+/g, '')}`)
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-zinc-900 font-sans"
    :style="{ 
      '--brand': theme.brand, 
      '--brand-dark': theme.brandDark, 
      '--brand-soft': theme.brandSoft,
      '--brand-ink': theme.brandInk
    }"
  >
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-zinc-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <span class="font-bold text-lg truncate">{{ business.title }}</span>
        
        <div class="hidden md:flex items-center gap-6">
          <a v-for="link in navLinks" :key="link.label" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.label }}</a>
          <a :href="telHref" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-4 py-2 rounded-sm text-sm font-medium transition-colors motion-reduce:transition-none">Call Now</a>
        </div>

        <button 
          class="md:hidden p-2" 
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 p-4 bg-white flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.label" :href="link.href" class="text-lg font-medium" @click="isMobileMenuOpen = false">{{ link.label }}</a>
        <a :href="telHref" class="bg-(--brand) text-white text-center py-3 rounded-sm font-medium">Call Now</a>
      </div>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-16 md:py-24">
        <h1 class="text-4xl md:text-6xl font-serif font-bold text-balance">{{ business.title }}</h1>
        <p class="mt-6 text-xl text-zinc-600 max-w-2xl">Professional {{ business.category.toLowerCase() }} services located in Islamabad. We are here to help you plan your special day.</p>
        <div class="mt-10 flex flex-wrap gap-4">
          <a :href="telHref" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-sm font-semibold transition-colors motion-reduce:transition-none">Call to Discuss</a>
          <a href="#contact" class="bg-zinc-100 hover:bg-zinc-200 text-zinc-900 px-8 py-4 rounded-sm font-semibold transition-colors motion-reduce:transition-none">Get Directions</a>
        </div>
      </section>

      <section id="contact" class="bg-(--brand-soft) py-16">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-serif font-bold text-(--brand-ink)">Contact & Visit Us</h2>
          <div class="mt-8 grid md:grid-cols-2 gap-12">
            <div class="space-y-6">
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0" />
                <div>
                  <h3 class="font-bold">Address</h3>
                  <p class="text-zinc-600">{{ business.address }}</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0" />
                <div>
                  <h3 class="font-bold">Phone</h3>
                  <a :href="telHref" class="text-(--brand-ink) hover:underline">{{ business.phone }}</a>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand) shrink-0" />
                <div>
                  <h3 class="font-bold">Hours</h3>
                  <p class="text-zinc-600">Open 24 hours, 7 days a week</p>
                </div>
              </div>
            </div>
            
            <div class="aspect-video w-full rounded-sm overflow-hidden border border-zinc-200">
              <iframe 
                class="w-full h-full"
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                title="Map showing Desert Rose Classic Brother and SSister"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-zinc-200 mt-16 py-8">
      <div class="max-w-7xl mx-auto px-4 text-center text-sm text-zinc-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
