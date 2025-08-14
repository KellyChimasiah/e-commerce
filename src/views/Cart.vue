<template>
  <div class="p-6">
    <h1 class="text-2xl font-bold mb-4">Your Cart</h1>

    <div v-if="cartItems.length === 0" class="text-gray-500">
      Your cart is empty.
    </div>

    <div v-else class="space-y-4">
      <div
        v-for="item in cartItems"
        :key="item.id"
        class="flex justify-between items-center border-b pb-2"
      >
        <span>{{ item.product.name }} (x{{ item.quantity }})</span>
        <span>Ksh {{ item.product.price * item.quantity }}</span>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "Cart",
  data() {
    return {
      cartItems: [],
    };
  },
  async mounted() {
    const token = localStorage.getItem("token");
    if (!token) {
      this.$router.push({
        path: "/login",
        query: { redirect: "/cart" },
      });
      return;
    }
    this.fetchCart();
  },
  methods: {
    async fetchCart() {
      try {
        const token = localStorage.getItem("token");
        const res = await axios.get("http://127.0.0.1:8000/api/cart/", {
          headers: { Authorization: `Bearer ${token}` },
        });
        this.cartItems = res.data;
      } catch (err) {
        console.error("Error fetching cart:", err);
      }
    },
  },
};
</script>
