<template>
  <footer class="bg-black text-white pt-16 pb-8  mt-2">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
        
        <!-- Supplement -->
        <div>
          <h3 class="font-semibold text-sm tracking-wider mb-4">SUPPLEMENT</h3>
          <ul class="space-y-2">
            <li v-for="item in supplementLinks" :key="item">
              <a href="#" class="text-gray-400 hover:text-white text-sm transition">{{ item }}</a>
            </li>
          </ul>
        </div>

        <!-- LYMA Laser -->
        <div>
          <h3 class="font-semibold text-sm tracking-wider mb-4">LYMA LASER</h3>
          <ul class="space-y-2">
            <li v-for="item in laserLinks" :key="item">
              <a href="#" class="text-gray-400 hover:text-white text-sm transition">{{ item }}</a>
            </li>
          </ul>
        </div>

        <!-- About -->
        <div>
          <h3 class="font-semibold text-sm tracking-wider mb-4">ABOUT</h3>
          <ul class="space-y-2">
            <li v-for="item in aboutLinks" :key="item">
              <a href="#" class="text-gray-400 hover:text-white text-sm transition">{{ item }}</a>
            </li>
          </ul>
        </div>

        <!-- Account + Newsletter -->
        <div>
          <div class="mb-8">
            <h3 class="font-semibold text-sm tracking-wider mb-4">ACCOUNT</h3>
            <ul class="space-y-2">
              <li v-for="item in accountLinks" :key="item">
                <a href="#" class="text-gray-400 hover:text-white text-sm transition">{{ item }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-semibold text-sm tracking-wider mb-2">NEWSLETTER</h3>
            <p class="text-gray-400 text-sm mb-3">Subscribe to our newsletter.</p>
            <form @submit.prevent="handleSubscribe" class="flex flex-col sm:flex-row gap-2">
              <input 
                v-model="email"
                type="email" 
                placeholder="Your email address" 
                class="bg-gray-800 text-white px-4 py-2 text-sm flex-grow focus:outline-none focus:ring-1 focus:ring-gray-600"
                required
              >
              <button 
                type="submit" 
                class="bg-white text-black px-6 py-2 text-sm font-semibold hover:bg-gray-200 transition"
              >
                SIGN UP
              </button>
            </form>
            <p class="text-gray-500 text-xs mt-3">LYMA Newsletter</p>
          </div>
        </div>
      </div>

      <div class="border-t border-gray-800 pt-6 text-center">
        <p class="text-gray-500 text-xs">© LYMA Life Ltd. 2026</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')

const supplementLinks = ['Benefits', 'Formula', 'Immunity', 'Results', 'Reviews', 'Journal', 'Buy']
const laserLinks = ['Benefits', 'About', 'Technology', 'Results', 'Reviews', 'Journal', 'Buy']
const aboutLinks = ['About', 'Reviews', 'Journal', 'FAQs', 'Contact', 'Terms', 'Privacy', 'Warranty']
const accountLinks = ['Activate', 'My subscription', 'Add extras', 'My orders', 'Payment method', 'Login details']

const handleSubscribe = () => {
  console.log('Subscribed with:', email.value)
  email.value = ''
  alert('Thank you for subscribing!')
}
</script>