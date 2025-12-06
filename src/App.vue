<template>
  <div id="app">
    <h1>After School Lessons App</h1>
    <LessonList v-if="showLessons" @add-to-cart="addToCart" />
    <ShoppingCart v-if="showCart" :cart="cart" @remove-from-cart="removeFromCart" @checkout="goToCheckout" />
    <CheckoutForm v-if="showCheckout" />

    <button @click="showView('lessons')">Lessons</button>
    <button @click="showView('cart')">Cart</button>
  </div>
</template>

<script>
import LessonList from "./components/LessonList.vue";
import ShoppingCart from "./components/Cart.vue";
import CheckoutForm from "./components/Checkout.vue";

export default {
  name: "App",
  components: { LessonList, ShoppingCart, CheckoutForm },
  data() {
    return {
      cart: [],
      showLessons: true,
      showCart: false,
      showCheckout: false
    };
  },
  methods: {
    showView(view) {
      this.showLessons = view === "lessons";
      this.showCart = view === "cart";
      this.showCheckout = view === "checkout";
    },
    addToCart(lesson) {
      if (lesson.spaces > 0) {
        this.cart.push(lesson);
        lesson.spaces--;
      }
    },
    removeFromCart(lesson) {
      const index = this.cart.findIndex((l) => l.id === lesson.id);
      if (index !== -1) {
        this.cart.splice(index, 1);
        lesson.spaces++;
      }
    },
    goToCheckout() {
      this.showView("checkout");
    }
  }
};
</script>

<style>
#app {
  text-align: center;
  margin: 20px;
}
</style>
