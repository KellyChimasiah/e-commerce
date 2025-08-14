<template>
  <div class="bg-gray-50 min-h-screen">
    <!-- Hero Section -->
    <section class="bg-gradient-to-r from-blue-500 to-indigo-600 text-white py-16 px-6 text-center">
      <h1 class="text-4xl md:text-5xl font-bold mb-4">Welcome to Shopify</h1>
      <p class="text-lg md:text-xl max-w-2xl mx-auto">
        Your one-stop shop for all Products.
      </p>
    </section>

    <!-- Top Bar -->
    <header class="bg-white shadow p-4 flex justify-between items-center">
      <h1 class="text-xl font-bold">Store</h1>
      <nav class="space-x-4 flex items-center">
        <RouterLink to="/login" class="hover:underline">Log in</RouterLink>

        <!-- Cart Button with Badge -->
        <RouterLink
          to="/cart"
          class="relative bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600 flex items-center"
        >
          🛒 View Cart
          <span
            v-if="cartCount > 0"
            class="absolute -top-2 -right-2 bg-red-500 text-white text-xs font-bold rounded-full w-5 h-5 flex items-center justify-center"
          >
            {{ cartCount }}
          </span>
        </RouterLink>
      </nav>
    </header>

    <!-- Categories Section -->
    <section class="py-12 px-6 max-w-6xl mx-auto">
      <h2 class="text-2xl font-bold mb-8 text-gray-800">Shop by Category</h2>
      <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
        <div
          v-for="category in categories"
          :key="category.id"
          class="bg-white rounded-xl shadow hover:shadow-lg p-4 text-center cursor-pointer transition"
        >
          <img :src="category.image" alt="" class="w-full h-32 object-cover rounded-lg mb-4" />
          <h3 class="text-lg font-semibold">{{ category.name }}</h3>
        </div>
      </div>
    </section>

    <!-- Featured Products Section -->
    <section class="py-12 px-6 max-w-6xl mx-auto">
      <h2 class="text-2xl font-bold mb-8 text-gray-800">Featured Products</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-6">
        <div
          v-for="product in products"
          :key="product.id"
          class="bg-white rounded-xl shadow hover:shadow-lg p-4 transition"
        >
          <img :src="product.image" alt="Product Image" class="w-full h-40 object-cover rounded-lg mb-4" />
          <h3 class="text-lg font-semibold">{{ product.name }}</h3>
          <p class="text-gray-600 mb-2">Ksh {{ product.price }}</p>

          <!-- View Details -->
          <RouterLink
            :to="`/product/${product.id}`"
            class="bg-gray-500 text-white px-3 py-1 rounded-lg hover:bg-gray-600 transition block text-center mb-2"
          >
            View Details
          </RouterLink>

          <!-- Add to Cart -->
          <button
            @click="addToCart(product.id)"
            class="bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600 transition w-full"
          >
            Add to Cart
          </button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import axios from "axios";

const router = useRouter();

const categories = ref([]);
const products = ref([]);
const cartCount = ref(0);

// Fetch categories
const fetchCategories = async () => {
  try {
    const { data } = await axios.get("http://127.0.0.1:8000/api/categories/");
    categories.value = data;
  } catch (error) {
    console.error("Error fetching categories:", error);
  }
};

// Fetch products
const fetchProducts = async () => {
  try {
    const { data } = await axios.get("http://127.0.0.1:8000/api/products/");
    products.value = data;
  } catch (error) {
    console.error("Error fetching products:", error);
  }
};

// Fetch cart count
const fetchCartCount = async () => {
  const token = localStorage.getItem("access");
  if (!token) return;
  try {
    const { data } = await axios.get("http://127.0.0.1:8000/api/cart/", {
      headers: { Authorization: `Bearer ${token}` },
    });
    cartCount.value = data.length;
  } catch (error) {
    console.error("Error fetching cart count:", error);
  }
};

// Add to cart logic
const addToCart = async (productId) => {
  const token = localStorage.getItem("access");
  if (!token) {
    localStorage.setItem("pendingProduct", productId);
    router.push({
      path: "/login",
      query: { redirect: "/" }, // after login, go back home
    });
    return;
  }

  try {
    await axios.post(
      "http://127.0.0.1:8000/api/cart/",
      { product: productId, quantity: 1 },
      {
        headers: { Authorization: `Bearer ${token}` },
      }
    );
    alert("✅ Product added to cart!");
    fetchCartCount();
  } catch (error) {
    console.error("Error adding to cart:", error.response?.data || error);
    alert("❌ Failed to add product to cart.");
  }
};

onMounted(() => {
  fetchCategories();
  fetchProducts();
  fetchCartCount();

  // If just logged in with a pending product, add it now
  const pending = localStorage.getItem("pendingProduct");
  if (pending) {
    addToCart(parseInt(pending));
    localStorage.removeItem("pendingProduct");
  }
});
</script>
