<template>
  <div class="min-h-screen flex flex-col bg-linear-to-b from-blue-50 to-white text-gray-800">
    <!-- Navbar -->
    <header class="w-full bg-white shadow-sm">
      <div class="max-w-[1440px] mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold text-blue-600">TicketEase Dashboard</h1>
        <nav class="flex items-center gap-4">
          <RouterLink
            to="/tickets"
            class="text-blue-600 font-medium hover:underline"
          >
            Manage Tickets
          </RouterLink>
          <button
            @click="handleLogout"
            class="bg-red-500 text-white px-4 py-2 rounded-lg hover:bg-red-600 transition"
          >
            Logout
          </button>
        </nav>
      </div>
    </header>

    <!-- Content -->
    <main class="grow w-full max-w-[1440px] mx-auto px-6 py-12">
      <h2 class="text-3xl font-bold mb-8 text-center">Overview</h2>

      <!-- Stats Grid -->
      <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
        <div class="bg-white shadow-md rounded-2xl p-6 border-l-4 border-blue-500">
          <h3 class="text-gray-500 font-medium mb-2">Total Tickets</h3>
          <p class="text-4xl font-bold">{{ total }}</p>
        </div>

        <div class="bg-white shadow-md rounded-2xl p-6 border-l-4 border-green-500">
          <h3 class="text-gray-500 font-medium mb-2">Open</h3>
          <p class="text-4xl font-bold">{{ open }}</p>
        </div>

        <div class="bg-white shadow-md rounded-2xl p-6 border-l-4 border-amber-500">
          <h3 class="text-gray-500 font-medium mb-2">In Progress</h3>
          <p class="text-4xl font-bold">{{ inProgress }}</p>
        </div>

        <div class="bg-white shadow-md rounded-2xl p-6 border-l-4 border-gray-500">
          <h3 class="text-gray-500 font-medium mb-2">Closed</h3>
          <p class="text-4xl font-bold">{{ closed }}</p>
        </div>
      </div>

      <!-- Decorative Section -->
      <section class="mt-16 bg-blue-100 rounded-2xl p-8 text-center shadow-inner">
        <h3 class="text-2xl font-semibold text-blue-700 mb-2">
          Ready to manage your tickets?
        </h3>
        <p class="text-gray-700 mb-6">
          Jump into the ticket management board to create, edit, or close tickets easily.
        </p>
        <RouterLink
          to="/tickets"
          class="inline-block bg-blue-600 text-white px-8 py-3 rounded-xl font-semibold hover:bg-blue-700 transition"
        >
          Go to Ticket Board
        </RouterLink>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-blue-600 text-white py-6 text-center mt-auto">
      <p>&copy; {{ currentYear }} TicketEase — Manage with Confidence.</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { isAuthenticated, logoutUser } from '@/utils/auth'

const router = useRouter()
const tickets = ref([])

onMounted(() => {
  // Redirect if not logged in
  if (!isAuthenticated()) {
    router.push('/auth/login')
  }

  // Load simulated ticket data
  const stored = JSON.parse(localStorage.getItem('tickets') || '[]')
  tickets.value = stored
})

const total = computed(() => tickets.value.length)
const open = computed(() => tickets.value.filter(t => t.status === 'open').length)
const inProgress = computed(() => tickets.value.filter(t => t.status === 'in_progress').length)
const closed = computed(() => tickets.value.filter(t => t.status === 'closed').length)
const currentYear = new Date().getFullYear()

const handleLogout = () => {
  logoutUser()
  router.push('/')
}
</script>
