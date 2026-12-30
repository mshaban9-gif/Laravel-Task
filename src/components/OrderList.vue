<template>
  <div>
    <h2>الطلبات</h2>

    <label>تصفية حسب الحالة:</label>
    <select v-model="selectedStatus">
      <option value="قيد المراجعة">قيد المراجعة</option>
      <option value="قيد التجهيز">قيد التجهيز</option>
      <option value="جاهز للاستلام">جاهز للاستلام</option>
    </select>
    <br><br>

    <table border="1">
      <thead>
        <tr>
          
          <th>رقم الطلب</th>
          <th>اسم صاحب الطلب</th>
          <th>نوع المطبوع</th>
          <th>الكمية</th>
          <th>الجودة</th>
          <th>الحالة</th>
          <th>التغليف</th>
          <th>نوع التغليف</th>
          <th>المراجعة الاضافية</th>
          <th>الاجراءات</th>
        </tr>
      </thead>
      <tbody>
       
        <tr v-for="order in Orders" :key="order.id">
          <td>{{ order.id }}</td>
          <td>{{ order.coustmerName }}</td>
          <td>{{ order.optionOrder }}</td>
          <td>{{ order.Quntaty }}</td>
          <td>{{ order.Quality }}</td>
          <td>{{ order.status }}</td>

          <td>
            <span v-if="order.haspackaging === true">نعم</span>
            <span v-else>لا</span>
          </td>

          <td>
            <span v-if="order.haspackaging === true">{{ order.packagingType }}</span>
            <span v-else>لا يحتاج تغليف اضافي</span>
          </td>

          
          <td>
            <div v-if="order.Quntaty > 500">
              <input type="checkbox" v-model="order.extraReview">
              <span>تمت المراجعة</span>
            </div>
            <div v-else>
              لا يلزم
            </div>
          </td>

          
          <td>
            
            <button @click="selectedOrder = order">التفاصيل</button>
            
            <button @click="changeStatus(order, 'قيد التجهيز')">قيد التجهيز</button>
            
            <button @click="changeStatus(order, 'جاهز للاستلام')">جاهز للاستلام</button>
            
            <button @click="deleteOrder(order.id)">حذف</button>
          </td>
        </tr>
      </tbody>
    </table>

   
    <p v-if="errorMessage" style="color: red;">{{ errorMessage }}</p>

    <OrderCard v-if="selectedOrder" :order="selectedOrder" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import OrderCard from './orderCard.vue';

const props = defineProps(['orders']);

const emit = defineEmits(['delete-order']);

const selectedStatus = ref('قيد المراجعة');

const errorMessage = ref('');

const selectedOrder = ref(null);

const Orders = computed(() => {
  return props.orders.filter(order => order.status === selectedStatus.value);
});


function changeStatus(order, newStatus) {
  if (newStatus === 'جاهز للاستلام' && order.Quntaty > 500 && order.extraReview === false) {
    errorMessage.value = 'لا يمكن تحويل الطلب الى جاهز للاستلام لان الكمية اكبر من 500، يرجى تفعيل المراجعة الاضافية اولا';
  } else {
    order.status = newStatus;
    errorMessage.value = '';
  }
}


function deleteOrder(id) {
  if (confirm('هل انت متاكد من حذف هذا الطلب؟')) {
    if (selectedOrder.value && selectedOrder.value.id === id) {
      selectedOrder.value = null;
    }
    emit('delete-order', id);
  }
}
</script>

<style>
div {
  direction: rtl;
}

select {
  padding: 5px;
  border: none;
  background-color: #f0f0f0;
  margin-right: 5px;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  padding: 8px;
  text-align: center;
  border: 1px solid #ddd;
}

th {
  background-color: #f0f0f0;
}

td button {
  display: block;
  width: 110px;
  margin: 4px auto;
  padding: 5px;
  border: none;
  color: white;
  cursor: pointer;
}


td button:nth-child(1) {
  background-color: #3498db;
}

td button:nth-child(2) {
  background-color: #f0ad4e;
}
*/
td button:nth-child(3) {
  background-color: #5cb85c;
}

td button:nth-child(4) {
  background-color: #d9534f;
}
</style>