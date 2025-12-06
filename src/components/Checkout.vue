/* eslint-disable vue/multi-word-component-names */

<template>
  <div>
    <h2>Checkout</h2>
    <form @submit.prevent="validateForm">
      <input v-model="name" placeholder="Full Name" />
      <input v-model="phone" placeholder="Phone Number" />
      <button type="submit">Submit Order</button>
    </form>
    <p v-if="message">{{ message }}</p>
  </div>
</template>

<script>
export default {
   name: "CheckoutForm",
   data() {
    return { name: "", phone: "", message: "" };
  },
  methods: {
    validateForm() {
      const nameValid = /^[a-zA-Z\s]+$/.test(this.name);
      const phoneValid = /^[0-9]+$/.test(this.phone);
      if (!nameValid) {
        this.message = "Name must contain letters only.";
      } else if (!phoneValid) {
        this.message = "Phone must contain digits only.";
      } else {
        this.message = "Order placed successfully!";
        this.name = "";
        this.phone = "";
      }
    }
  }
};
</script>
