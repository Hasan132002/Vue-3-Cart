/* eslint-disable vue/multi-word-component-names */
<template>
  <div class="cart">
    <h2>Shopping Cart</h2>
    <div v-if="cart.length === 0">Cart is empty</div>
    <ul>
      <li v-for="item in cart" :key="item.id">
        {{ item.subject }} - £{{ item.price }}
        <button @click="$emit('remove-from-cart', item)">Remove</button>
      </li>
    </ul>
    <button v-if="cart.length > 0" @click="$emit('checkout')">Checkout</button>
  </div>
</template>

<script>
export default {

  name: "ShoppingCart",
  props: ["cart"]
};
</script>

<style>
.cart {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 10px;
  margin: 10px;
}
</style>
