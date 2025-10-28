<template>
  <div class="flex flex-col min-h-screen w-full overflow-hidden bg-linear-to-b from-white to-blue-50 text-gray-800">
    <!-- Decorative Circle Top-Left -->
    <div class="absolute top-12 right-4 w-[180px] h-[180px] bg-amber-400 rounded-full opacity-50 blur-sm"></div>

    <!-- Decorative Circle Bottom-Right -->
    <div class="absolute -bottom-20 -right-20 w-[220px] h-[220px] bg-amber-100 rounded-full blur-2xl opacity-70"></div>

    <!-- Header -->
    <header class="w-full max-w-[1440px] mx-auto px-6 py-4 flex justify-between items-center">
      <h1 class="text-2xl font-bold text-blue-600">TicketEase</h1>
      <nav class="hidden md:flex gap-6 font-medium">
        <a href="#features" class="hover:text-blue-600 transition">Features</a>
        <a href="#about" class="hover:text-blue-600 transition">About</a>
        <RouterLink
          to="/auth/login"
          class="bg-blue-600 text-white px-4 py-2 rounded-xl hover:bg-blue-700 transition"
        >
          Login
        </RouterLink>
      </nav>
    </header>

    <!-- Hero Section -->
    <main class="grow flex flex-col justify-center items-center text-center px-6 md:px-12 relative">
      <motion.div
        :initial="{ opacity: 0, y: 20 }"
        :animate="{ opacity: 1, y: 0 }"
        :transition="{ duration: 0.8 }"
        class="max-w-[800px] mx-auto z-10"
      >
        <h2 class="text-4xl md:text-6xl font-extrabold text-gray-900 leading-tight mb-4">
          Manage Your Tickets with <span class="text-blue-600">Ease</span>
        </h2>
        <p class="text-lg md:text-xl text-gray-600 mb-8">
          Streamline your workflow. Create, track, and resolve tickets — all from one clean, intuitive dashboard.
        </p>

        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <RouterLink
            to="/auth/signup"
            class="bg-blue-600 text-white px-8 py-3 rounded-xl font-semibold hover:bg-blue-700 transition"
          >
            Get Started
          </RouterLink>
          <RouterLink
            to="/auth/login"
            class="flex items-center justify-center gap-2 px-8 py-3 border border-blue-600 text-blue-600 rounded-xl font-semibold hover:bg-blue-50 transition"
          >
            Login
            <ArrowRight :size="18" />
          </RouterLink>
        </div>
      </motion.div>

      <!-- Wavy Background -->
      <div class="max-w-[1440px] mx-auto fixed bottom-0 left-0 right-0 overflow-hidden pointer-events-none z-0">
        <svg
          id="wave"
          class="w-full rotate-0 transition-transform duration-300 z-0"
          viewBox="0 0 1440 490"
          xmlns="http://www.w3.org/2000/svg"
        >
          <defs>
            <linearGradient id="sw-gradient-0" x1="0" x2="0" y1="1" y2="0">
              <stop stop-color="rgba(122,107,102,1)" offset="0%" />
              <stop stop-color="rgba(255,179,11,1)" offset="100%" />
            </linearGradient>
          </defs>
          <path
            class="translate-y-0 opacity-100"
            fill="url(#sw-gradient-0)"
            d="M0,0L26.7,73.5C53.3,147,107,294,160,294C213.3,294,267,147,320,73.5C373.3,0,427,0,480,8.2C533.3,16,587,33,640,81.7C693.3,131,747,212,800,261.3C853.3,310,907,327,960,310.3C1013.3,294,1067,245,1120,245C1173.3,245,1227,294,1280,285.8C1333.3,278,1387,212,1440,163.3C1493.3,114,1547,82,1600,122.5C1653.3,163,1707,278,1760,285.8C1813.3,294,1867,196,1920,163.3C1973.3,131,2027,163,2080,179.7C2133.3,196,2187,196,2240,220.5C2293.3,245,2347,294,2400,310.3C2453.3,327,2507,310,2560,261.3C2613.3,212,2667,131,2720,98C2773.3,65,2827,82,2880,73.5C2933.3,65,2987,33,3040,40.8C3093.3,49,3147,98,3200,163.3C3253.3,229,3307,310,3360,310.3C3413.3,310,3467,229,3520,179.7C3573.3,131,3627,114,3680,89.8C3733.3,65,3787,33,3813,16.3L3840,0L3840,490L0,490Z"
          />
        </svg>
      </div>
    </main>

    <!-- Feature Boxes -->
    <section
      id="features"
      class="w-full max-w-[1440px] mx-auto py-16 px-6 grid md:grid-cols-3 gap-8 relative z-10"
    >
      <motion.div
        v-for="(feature, idx) in features"
        :key="idx"
        whileHover="{ scale: 1.03 }"
        class="bg-white shadow-lg rounded-2xl p-6 border border-blue-100"
      >
        <h3 class="text-xl font-semibold mb-2 text-blue-600">{{ feature.title }}</h3>
        <p class="text-gray-600">{{ feature.desc }}</p>
      </motion.div>
    </section>

    <!-- Footer -->
    <footer class="bg-blue-600 text-white py-6 mt-auto text-center">
      <p>&copy; {{ new Date().getFullYear() }} TicketEase — All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { motion } from "motion-v"
import { ArrowRight } from 'lucide-vue-next'

const features = ref([
{
    title: 'Fast Ticketing',
    desc: 'Create and manage support tickets effortlessly with real-time validation.',
},
{
    title: 'Smart Dashboard',
    desc: 'View open, in-progress, and closed tickets at a glance.',
},
{
    title: 'Secure Access',
    desc: 'Your session is protected and stored locally with mock authentication.',
},
])
</script>
