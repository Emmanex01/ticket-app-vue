<template>
  <div class="min-h-screen flex flex-col bg-linear-to-b from-blue-50 to-white text-gray-800">
    <!-- Header -->
    <header class="w-full bg-white shadow-sm">
      <div class="max-w-[1440px] mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold text-blue-600">Ticket Board</h1>
        <button
          @click="router.push('/dashboard')"
          class="text-blue-600 hover:underline"
        >
          ← Back to Dashboard
        </button>
      </div>
    </header>

    <!-- Main Content -->
    <main class="grow w-full max-w-[1440px] mx-auto px-6 py-12">
      <h2 class="text-3xl font-bold mb-6 text-center">
        {{ editing ? 'Edit Ticket' : 'Create New Ticket' }}
      </h2>

      <!-- Ticket Form -->
      <form @submit.prevent="handleSubmit" class="bg-white shadow-md rounded-2xl p-6 mb-10">
        <div class="grid md:grid-cols-2 gap-6 mb-4">
          <div>
            <label class="block mb-1 font-medium text-gray-700">Title *</label>
            <input
              v-model="form.title"
              type="text"
              class="w-full border rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-400 focus:outline-none"
              placeholder="Ticket title"
            />
          </div>

          <div>
            <label class="block mb-1 font-medium text-gray-700">Status *</label>
            <select
              v-model="form.status"
              class="w-full border rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-400 focus:outline-none"
            >
              <option value="open">Open</option>
              <option value="in_progress">In Progress</option>
              <option value="closed">Closed</option>
            </select>
          </div>
        </div>

        <div class="mb-4">
          <label class="block mb-1 font-medium text-gray-700">Description</label>
          <textarea
            v-model="form.description"
            class="w-full border rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-400 focus:outline-none"
            placeholder="Describe the issue..."
          ></textarea>
        </div>

        <div class="flex gap-3">
          <button
            type="submit"
            class="bg-blue-600 text-white px-6 py-2 rounded-lg font-semibold hover:bg-blue-700 transition"
          >
            {{ editing ? 'Update Ticket' : 'Create Ticket' }}
          </button>
          <button
            v-if="editing"
            type="button"
            @click="resetForm"
            class="border border-gray-300 text-gray-700 px-6 py-2 rounded-lg hover:bg-gray-100 transition"
          >
            Cancel
          </button>
        </div>
      </form>

      <!-- Ticket List -->
      <h3 class="text-2xl font-bold mb-4">Your Tickets</h3>

      <p v-if="tickets.length === 0" class="text-gray-600 italic">No tickets found.</p>

      <div v-else class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="t in tickets"
          :key="t.id"
          class="bg-white shadow-md rounded-2xl p-6 border border-gray-100 flex flex-col justify-between"
        >
          <div>
            <h4 class="text-xl font-semibold mb-1 text-gray-900">{{ t.title }}</h4>
            <p class="text-gray-600 text-sm mb-2">
              {{ t.description || 'No description provided.' }}
            </p>
            <span
              class="inline-block text-sm font-medium px-3 py-1 rounded-full"
              :class="STATUS_COLORS[t.status]"
            >
              {{ t.status.includes('_') ? t.status.replace('_', ' ').toUpperCase() : t.status.toUpperCase() }}
            </span>
          </div>

          <div class="flex gap-3 mt-4">
            <button @click="handleEdit(t)" class="text-blue-600 font-medium hover:underline">
              Edit
            </button>
            <button @click="handleDelete(t.id)" class="text-red-500 font-medium hover:underline">
              Delete
            </button>
          </div>
        </div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="bg-blue-600 text-white py-6 text-center mt-auto">
      <p>&copy; {{ new Date().getFullYear() }} TicketEase — All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useToast } from 'vue-toastification'
import { isAuthenticated } from '@/utils/auth'
import { getItem, setItem } from '@/utils/localStorage'

const router = useRouter()
const toast = useToast()

// --- Ticket Data Types ---
const STATUS_COLORS = {
  open: 'bg-green-100 text-green-700',
  in_progress: 'bg-amber-100 text-amber-700',
  closed: 'bg-gray-200 text-gray-700',
}

// --- State ---
const tickets = ref([])
const editing = ref(null)
const form = ref({
  title: '',
  description: '',
  status: 'open',
})

// --- Helpers ---
const sanitizeTicket = (t) => {
  const validStatuses = ['open', 'in_progress', 'closed']
  return {
    id: Number(t.id) || Date.now(),
    title: String(t.title || ''),
    description: String(t.description || ''),
    status: validStatuses.includes(t.status) ? t.status : 'open',
    priority: t.priority ? String(t.priority) : undefined,
    createdAt: String(t.createdAt || new Date().toISOString()),
  }
}

const resetForm = () => {
  form.value = { title: '', description: '', status: 'open' }
  editing.value = null
}

// --- Lifecycle ---
onMounted(() => {
  if (!isAuthenticated()) {
    router.push('/auth/login')
  }

  const stored = getItem('tickets')
  const sanitized = Array.isArray(stored) ? stored.map(sanitizeTicket) : []
  tickets.value = sanitized
})

// --- Watcher: persist tickets ---
watch(tickets, (val) => {
  setItem('tickets', val)
}, { deep: true })

// --- Actions ---
const handleSubmit = () => {
  if (!form.value.title.trim()) {
    toast.error('Title is required')
    return
  }

  if (!['open', 'in_progress', 'closed'].includes(form.value.status)) {
    toast.error('Invalid status value')
    return
  }

  if (editing.value) {
    tickets.value = tickets.value.map(t =>
      t.id === editing.value.id ? { ...t, ...form.value } : t
    )
    toast.success('Ticket updated!')
  } else {
    const newTicket = {
      id: Date.now(),
      title: form.value.title,
      description: form.value.description,
      status: form.value.status,
      createdAt: new Date().toISOString(),
    }
    tickets.value.push(newTicket)
    toast.success('Ticket created!')
  }

  resetForm()
}

const handleEdit = (t) => {
  editing.value = t
  form.value = { title: t.title, description: t.description, status: t.status }
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleDelete = (id) => {
  if (confirm('Are you sure you want to delete this ticket?')) {
    tickets.value = tickets.value.filter(t => t.id !== id)
    toast.success('Ticket deleted')
  }
}
</script>
