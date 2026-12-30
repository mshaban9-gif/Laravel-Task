<template>
  <div>
    <form @submit.prevent="submitOrder">
      <label>اسم العميل</label><br>
      <input v-model="coustmerName" type="text" placeholder="ادخل الاسم هنا"><br><br>

      <label>نوع الطلب (ملصقات , كتيبات , بطاقات)</label><br>
      <input v-model="optionOrder" type="text" placeholder="ادخل نوع الطلب هنا"><br><br>

      <label>عدد النسخ</label><br>
      <input v-model="Quntaty" type="number" placeholder="ادخل عدد النسخ التي تريدها هنا"><br><br>

      <label>مستوى الجودة (عادي , ممتاز)</label><br>
      <input v-model="Quality" type="text" placeholder="ادخل نوع الجودة التي تريدها هنا"><br><br>

      <label>اضافة تغليف اضافي</label>
      <input v-model="haspackaging" type="checkbox"><br><br>

     
      <div v-if="optionOrder === 'كتيبات'">
        <label>ادخل عدد الصفحات</label><br>
        <input v-model="pageCount" type="number"><br><br>
      </div>

      <div v-else-if="optionOrder === 'ملصقات'">
        <label>ادخل نوع اللاصق</label><br>
        <input v-model="desinType" type="text"><br><br>
      </div>

      <div v-else-if="optionOrder === 'بطاقات'">
        <label>ادخل نوع الورق</label><br>
        <input v-model="paperType" type="text"><br><br>
      </div>

      <div v-if="haspackaging">
        <label>(علبة كرتون ,كيس ورقي) نوع التغليف</label><br>
        <input v-model="packagingType" type="text"><br><br>
      </div>

      <button type="submit">ارسال الطلب</button>
    </form>

  
    <p v-if="message" v-bind:style="{ color: color() }">{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      coustmerName: '', 
      optionOrder: '',
      Quntaty: 0, 
      Quality: '', 
      haspackaging: false, 
      pageCount: '',
      desinType: '', 
      paperType: '', 
      packagingType: '', 
      message: ''
    };
  },
  methods: {
    submitOrder() {
      
      if (this.coustmerName === '') {
        this.message = 'اسم العميل مطلوب';
      } else if (this.optionOrder === '') {
        this.message = ' نوع الطلب مطلوب';
      } else if (this.optionOrder !== 'ملصقات' && this.optionOrder !== 'كتيبات' && this.optionOrder !== 'بطاقات') {
        this.message = 'نوع الطلب غير صحيح';
      } else if (this.Quntaty === 0 || this.Quntaty <= 0 || this.Quntaty === '') {
        this.message = ' عدد النسخ مطلوب';
      } else if (this.Quality === '') {
        this.message = ' نوع الجودة مطلوب';
      } else if (this.Quality !== 'عادي' && this.Quality !== 'ممتاز') {
        this.message = 'نوع الجودة غير صحيح';
      } else if (this.optionOrder === 'كتيبات' && (this.pageCount === '' || this.pageCount <= 0)) {
        this.message = 'عدد الصفحات مطلوب';
      } else if (this.optionOrder === 'ملصقات' && this.desinType === '') {
        this.message = 'نوع اللاصق مطلوب';
      } else if (this.optionOrder === 'بطاقات' && this.paperType === '') {
        this.message = 'نوع الورق مطلوب';
      } else if (this.haspackaging === true && this.packagingType === '') {
        this.message = 'نوع التغليف مطلوب';
      } else if (this.haspackaging === true && this.packagingType !== 'علبة كرتون' && this.packagingType !== 'كيس ورقي') {
        this.message = 'نوع التغليف غير صحيح';
      } else {
       
        const newOrder = {
          coustmerName: this.coustmerName,
          optionOrder: this.optionOrder,
          Quntaty: Number(this.Quntaty),
          Quality: this.Quality,
          haspackaging: this.haspackaging,
          pageCount: this.pageCount,
          desinType: this.desinType,
          paperType: this.paperType,
          packagingType: this.packagingType
        };

    
        this.$emit('add-order', newOrder);
        this.message = 'تم ارسال الطلب';

       
        this.coustmerName = '';
        this.optionOrder = '';
        this.pageCount = '';
        this.desinType = '';
        this.paperType = '';
        this.Quntaty = 0;
        this.Quality = '';
        this.haspackaging = false;
        this.packagingType = '';
      }
    },
    color() {
      if (this.message === 'تم ارسال الطلب') {
        return 'green';
      } else {
        return 'red';
      }
    }
  }
};
</script>

<style>
div {
  direction: rtl;
}

form {
  width: 300px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 7px;
}

input[type="text"],
input[type="number"] {
  width: 100%;
  padding: 6px;
  border: none;
  background-color: #f0f0f0;
  box-sizing: border-box;
}

button[type="submit"] {
  display: block;
  width: 150px;
  margin: 15px auto 0;
  padding: 8px;
  border: none;
  background-color: #4caf50;
  color: white;
  cursor: pointer;
}
</style>