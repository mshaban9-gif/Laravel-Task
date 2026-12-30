<template>
  <div>
    <p>رقم الطلب: {{ order.id }}</p>
    <p>اسم العميل: {{ order.coustmerName }}</p>
    <p>نوع الطلب:{{ order.optionOrder }}</p>
    <p>عدد النسخ:{{ order.Quntaty }}</p>
    <p>مستوى الجودة:{{ order.Quality }}</p>

    <div v-if="order.optionOrder === 'كتيبات'">
      <p>عدد الصفحات:{{ order.pageCount }}</p>
    </div>
    <div v-else-if="order.optionOrder === 'ملصقات'">
      <p>نوع اللاصق:{{ order.desinType }}</p>
    </div>
    <div v-else-if="order.optionOrder === 'بطاقات'">
      <p>نوع الورق:{{ order.paperType }}</p>
    </div>

    <p v-if="order.haspackaging === true">
      التغليف: نعم ({{ order.packagingType }})
    </p>
    <p v-else>
      التغليف: لا يحتاج تغليف اضافي
    </p>

    <p>الحالة:  {{ order.status }}</p>
  </div>
</template>

<script>
export default {
  props: ['order']
};
</script>

<style>
.order-card {
  direction: rtl;
  width: 300px;
  padding: 15px;
  margin-top: 20px;
  background-color: #f5f5f5;
  border-right: 4px solid #3498db;
}

.order-card h3 {
  margin-top: 0;
  margin-bottom: 10px;
  font-size: 16px;
}

.order-card p {
  margin: 6px 0;
  font-size: 14px;
}

.status {
  margin-top: 10px;
  font-weight: bold;
  color: #3498db;
}
</style>