<script setup lang="ts">
import { ref } from 'vue';

// Reactive state for form inputs
const email = ref<string>('');
const password = ref<string>('');
const error = ref<string | null>(null);

// Form submission handler
const handleSubmit = () => {
  error.value = null;
  // Basic validation to check if fields are not empty
  if (!email.value || !password.value) {
    error.value = 'Please fill in both email and password.';
    return;
  }
  // Simple email format validation
  if (!/\S+@\S+\.\S+/.test(email.value)) {
    error.value = 'Please enter a valid email address.';
    return;
  }

  // Simulate a successful login attempt
  console.log('Attempting to log in with:', { email: email.value, password: password.value });
  // In a real application, this is where you would make an API call.
  // On success, you would redirect the user. On failure, you'd set the error message.
  alert(`Login successful for ${email.value}`);
};
</script>

<template>
  <div class="flex flex-col min-h-screen bg-white font-sans">
    <!-- Header -->
    <header class="bg-[#188440] border-b-[3px] border-[#facc15]">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex h-20 items-center">
          <h1 class="text-4xl text-white" style="font-family: 'Times New Roman', Times, serif;">
            SignCare.PH
          </h1>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main class="flex-grow flex items-center justify-center py-12 px-4 sm:px-6 lg:px-8">
      <div class="w-full max-w-xs">
        <form @submit.prevent="handleSubmit" novalidate>
          <div class="mb-5">
            <label for="email" class="block text-sm text-gray-800 mb-1">
              Email
            </label>
            <input
              id="email"
              name="email"
              type="email"
              v-model="email"
              autocomplete="email"
              required
              placeholder="Email"
              class="appearance-none rounded w-full py-2 px-3 text-gray-700 leading-tight border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#1cae5a] focus:border-transparent"
            />
          </div>

          <div class="mb-5">
            <label for="password" class="block text-sm text-gray-800 mb-1">
              Password
            </label>
            <input
              id="password"
              name="password"
              type="password"
              v-model="password"
              autocomplete="current-password"
              required
              placeholder="Password"
              class="appearance-none rounded w-full py-2 px-3 text-gray-700 leading-tight border border-gray-300 focus:outline-none focus:ring-2 focus:ring-[#1cae5a] focus:border-transparent"
            />
          </div>
          
          <!-- Error Message Display -->
          <p v-if="error" class="text-red-500 text-xs italic mb-4">{{ error }}</p>

          <div class="mb-3">
            <button
              type="submit"
              class="w-full bg-[#1cae5a] hover:bg-[#18994f] text-white py-2 px-4 rounded focus:outline-none focus:shadow-outline transition-colors duration-200"
            >
              Sign In
            </button>
          </div>
          
          <div>
            <a class="inline-block align-baseline text-sm text-gray-600 hover:text-gray-800 underline" href="#">
              Forgot password?
            </a>
          </div>
        </form>
      </div>
    </main>

    <!-- Footer -->
    <footer class="bg-[#facc15] h-[3px]"></footer>
  </div>
</template>

<style scoped>
/* Scoped styles can be added here if needed, but Tailwind CSS covers most cases. */
/* The font for the logo is set inline for simplicity, but could be defined here. */
</style>