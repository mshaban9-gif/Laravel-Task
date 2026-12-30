<template>
  <div>
    <h1>نظام إدارة طلبات المطبوعات</h1>

    <OrderForm @add-order="addOrder" />
    <br>
    <OrderList :orders="orders" @delete-order="deleteOrder" />
  </div>
</template>

<script>
import OrderForm from './components/OrderForm.vue';
import OrderList from './components/OrderList.vue';

export default {
  components: {
    OrderForm,
    OrderList

  },
  data() {
    return {
      
      orders: [],
      orderId: 1
    };
  },
  methods: {
    
    addOrder(newOrder) {
      newOrder.id = this.orderId;
      newOrder.status = 'قيد المراجعة';
      newOrder.extraReview = false;

      this.orders.push(newOrder);
      this.orderId++;
    },
    
    deleteOrder(id) {
      this.orders = this.orders.filter(order => order.id !== id);
    }
  }
};
</script>

<style>
</style>