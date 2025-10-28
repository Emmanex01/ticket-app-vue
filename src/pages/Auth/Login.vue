<template>
  <div class="min-h-screen flex flex-col justify-center items-center bg-linear-to-br from-blue-50 to-blue-100">
    <div class="bg-white p-8 rounded-2xl shadow-lg w-full max-w-md">
      <h2 class="text-3xl font-bold text-center text-blue-600 mb-6">
        Login
      </h2>

      <form @submit.prevent="handleSubmit" class="space-y-4">
        <div>
          <label class="block mb-1 font-medium text-gray-700">Email</label>
          <input
            v-model="form.email"
            type="email"
            name="email"
            class="w-full border rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-400 focus:outline-none"
            placeholder="you@example.com"
            required
          />
        </div>

        <div>
          <label class="block mb-1 font-medium text-gray-700">Password</label>
          <input
            v-model="form.password"
            type="password"
            name="password"
            class="w-full border rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-400 focus:outline-none"
            placeholder="••••••••"
            required
          />
        </div>

        <button
          type="submit"
          class="w-full bg-blue-600 text-white py-2 rounded-lg font-semibold hover:bg-blue-700 transition"
        >
          Login
        </button>
      </form>

      <p class="text-center text-gray-600 text-sm mt-4">
        Don’t have an account?
        <RouterLink to="/auth/signup" class="text-blue-600 font-medium">
          Sign up
        </RouterLink>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useToast } from 'vue-toastification'
import { loginUser } from '@/utils/auth' // same auth util from your React version

const router = useRouter()
const toast = useToast()

const form = ref({
  email: '',
  password: '',
})

const handleSubmit = () => {
  if (!form.value.email || !form.value.password) {
    toast.error('Please fill in all fields')
    return
  }

  const success = loginUser(form.value.email, form.value.password)
  console.log(success)

  if (success) {
    toast.success('Login successful!')
    setTimeout(() => router.push('/dashboard'), 1000)
  } else {
    toast.error('Invalid credentials')
  }
}
</script>
