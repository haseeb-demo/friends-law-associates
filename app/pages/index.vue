<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// -- OG Tags --
useSeoMeta({
  title: `${b.value?.title || 'Friends Law Associates'} | Law Firm in Lahore`,
  description: `Friends Law Associates is a professional law firm located in Gold Palace Plaza, Walton Rd, Super Town, Lahore. Expert legal representation and consultation.`,
  ogTitle: `${b.value?.title || 'Friends Law Associates'} | Law Firm in Lahore`,
  ogDescription: `Professional legal services provided by Friends Law Associates in Lahore.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Friends Law Associates'}`,
  twitterDescription: `Professional legal services in Lahore.`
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

// -- State --
const mobileMenuOpen = ref(false)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: ''
})
const submissionStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// -- Utils --
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArray = (val: unknown) => (Array.isArray(val) ? val : [])

const businessName = computed(() => b.value?.title || 'Friends Law Associates')
const address = computed(() => b.value?.address || 'Gold Palace Plaza, Walton Rd, Lahore')

// -- Form Handling --
const submitForm = () => {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const recipient = b.value?.emails?.[0] || 'info@friendslawassociates.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  submissionStatus.value = 'success'
}

// -- Layout Constants --
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e293b; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <header class="fixed top-0 inset-x-0 z-40 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="text-xl font-bold text-(--brand)">{{ businessName }}</div>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark) transition">Get Consultation</a>
        </div>

        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2" aria-expanded="false" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100 p-4">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="mobileMenuOpen = false" class="block py-3 border-b border-gray-50">{{ link.name }}</a>
      </div>
    </header>

    <main id="main-content" class="pt-20">
      <section class="relative py-20 lg:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <UBadge color="blue" variant="soft" class="mb-4">Professional Legal Counsel</UBadge>
            <h1 class="text-4xl lg:text-6xl font-bold tracking-tight mb-6 text-gray-900">Your Trusted Legal Partner in Lahore</h1>
            <p class="text-lg text-gray-600 mb-8 max-w-lg">Providing expert legal representation and dedicated consultation services for businesses and individuals. Reach out for professional assistance today.</p>
            <div class="flex gap-4">
              <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark)">Request Legal Help</a>
              <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-white border border-gray-200 rounded-lg font-semibold hover:bg-gray-50">Call {{ b?.phone }}</a>
            </div>
          </div>
          <div class="relative h-64 lg:h-96 rounded-2xl overflow-hidden shadow-2xl">
            <img src="https://images.unsplash.com/photo-1589994965851-a8741915c3f5?auto=format&fit=crop&q=80&w=1200" alt="Law firm office" class="w-full h-full object-cover" referrerpolicy="no-referrer">
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-4xl mx-auto px-4 text-center">
        <h2 class="text-3xl font-bold mb-8">About Our Practice</h2>
        <p class="text-gray-600 mb-6 text-lg">Friends Law Associates is committed to providing thorough and professional legal services in Lahore. We understand that legal matters can be complex and stressful, which is why we approach every case with clarity, dedication, and expertise to ensure our clients receive the best possible guidance.</p>
        <p class="text-gray-600 text-lg">Whether you require assistance with contractual obligations, documentation, or legal representation, our team at Gold Palace Plaza is equipped to provide the professional support you need.</p>
      </section>

      <section id="contact" class="py-20 bg-gray-50">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8 text-gray-600">Have a legal concern? Contact us today to discuss your requirements. We are here to help you navigate your legal journey with professional advice.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <span>{{ b?.phone }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <span>{{ address }}</span>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
            <div class="space-y-4">
              <div class="hidden">
                <label for="website">Honeypot</label>
                <input id="website" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full p-2 border border-gray-200 rounded" placeholder="Your Name">
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full p-2 border border-gray-200 rounded" placeholder="you@example.com">
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required class="w-full p-2 border border-gray-200 rounded" rows="4" placeholder="How can we help?"></textarea>
              </div>
              <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
              <button type="submit" class="w-full py-3 bg-(--brand) text-white font-semibold rounded hover:bg-(--brand-dark)">Send Enquiry via Email</button>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-lg mb-2">{{ businessName }}</p>
        <p class="text-gray-400 text-sm max-w-md mx-auto mb-6">Professional legal associates based in Lahore, dedicated to providing ethical and reliable legal support for all our clients.</p>
        <p class="text-xs text-gray-600">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-(--brand) text-white font-bold rounded">Call</a>
      <a href="#contact" class="flex-1 text-center py-3 bg-gray-100 text-gray-900 font-bold rounded">Enquiry</a>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
