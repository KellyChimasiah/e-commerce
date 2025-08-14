<!-- src/views/Login.vue -->
<template>
  <div class="flex justify-center items-center h-screen bg-gray-100">
    <div class="bg-white p-8 rounded shadow w-96">
      <h1 class="text-2xl font-bold mb-6 text-center">Login</h1>

      <form @submit.prevent="login">
        <div class="mb-4">
          <label class="block text-gray-700">Username</label>
          <input
            v-model="username"
            type="text"
            class="w-full p-2 border rounded"
            required
          />
        </div>

        <div class="mb-4">
          <label class="block text-gray-700">Password</label>
          <input
            v-model="password"
            type="password"
            class="w-full p-2 border rounded"
            required
          />
        </div>

        <button
          type="submit"
          class="w-full bg-blue-500 text-white py-2 rounded hover:bg-blue-600"
        >
          Login
        </button>
      </form>

      <p v-if="errorMessage" class="text-red-500 text-sm mt-4 text-center">
        {{ errorMessage }}
      </p>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "Login",
  data() {
    return {
      username: "",
      password: "",
      errorMessage: "",
    };
  },
  methods: {
    async login() {
      try {
        const res = await axios.post("http://127.0.0.1:8000/api/token/", {
          username: this.username,
          password: this.password,
        });

        localStorage.setItem("token", res.data.access);

        // Check if redirect query exists
        const redirect = this.$route.query.redirect;
        if (redirect === "cart") {
          this.$router.push({ name: "Cart" });
        } else {
          this.$router.push({ name: "Home" });
        }
      } catch (error) {
        console.error(error);
        this.errorMessage = "Invalid username or password.";
      }
    },
  },
};
</script>

<style scoped>
</style>
