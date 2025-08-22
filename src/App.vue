<script setup>
import { ref,computed } from 'vue'

const data = [
  {
    "id": 1,
    "name": "珍珠奶茶",
    "description": "香濃奶茶搭配QQ珍珠",
    "price": 50
  },
  {
    "id": 2,
    "name": "冬瓜檸檬",
    "description": "清新冬瓜配上新鮮檸檬",
    "price": 45
  },
  {
    "id": 3,
    "name": "翡翠檸檬",
    "description": "綠茶與檸檬的完美結合",
    "price": 55
  },
  {
    "id": 4,
    "name": "四季春茶",
    "description": "香醇四季春茶，回甘無比",
    "price": 45
  },
  {
    "id": 5,
    "name": "阿薩姆奶茶",
    "description": "阿薩姆紅茶搭配香醇鮮奶",
    "price": 50
  },
  {
    "id": 6,
    "name": "檸檬冰茶",
    "description": "檸檬與冰茶的清新組合",
    "price": 45
  },
  {
    "id": 7,
    "name": "芒果綠茶",
    "description": "芒果與綠茶的獨特風味",
    "price": 55
  },
  {
    "id": 8,
    "name": "抹茶拿鐵",
    "description": "抹茶與鮮奶的絕配",
    "price": 60
  }
]

const dataArray = ref(data);
const CartList = ref([]);
const orderNote = ref("");
const order = ref({});
const addCart = (id) =>{
  const product = data.find(item => item.id === id);
  const exist = CartList.value.find(item => item.id === id);

  if(exist){
    alert('此商品已加入購物車');
  }else{
    CartList.value.push({
      id:product.id,
      name:product.name,
      price:product.price,
      description:product.description,
      count:1
    });
  }
}

const deleteCart = (id) =>{
  CartList.value = CartList.value.filter(cart=>cart.id !== id);
}

const totalPrice = computed(()=>{
  return CartList.value.reduce((sum,cart)=> sum+cart.price*cart.count,0);
})

const addOrder = ()=>{
   order.value = {
    cartList:CartList.value.map(cart => ({
      id: cart.id,
      name: cart.name,
      price: cart.price,
      count: cart.count,
      totalPrice:cart.price*cart.count
    })),
    totalPrice,
    orderNote:orderNote.value
  }
}

</script>

<template>
  <div id="root">
  <div class="container mt-5">
    <div class="row">
      <div class="col-md-4">
        <div class="list-group">
          <a href="#" class="list-group-item list-group-item-action" v-for="data in dataArray" :key="data.id" @click="addCart(data.id)">
            <div class="d-flex w-100 justify-content-between">
              <h5 class="mb-1">{{ data.name }}</h5>
              <small>{{ data.price }}</small>
            </div>
            <p class="mb-1">{{ data.description }}</p>
          </a>
        </div>
      </div>
      <div class="col-md-8">
        <table class="table">
          <thead>
            <tr>
              <th scope="col" width="50">操作</th>
              <th scope="col">品項</th>
              <th scope="col">描述</th>
              <th scope="col" width="90">數量</th>
              <th scope="col">單價</th>
              <th scope="col">小計</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="cart in CartList" :key="cart.id">
              <td><button type="button" class="btn btn-sm" @click="deleteCart(cart.id)">x</button></td>
              <td>{{ cart.name }}</td>
              <td><small>{{ cart.description }}</small></td>
              <td>
                <select class="form-select" v-model.number="cart.count">
                  <option v-for="n in 10" :key="n" :value="n">{{ n }}</option>
                </select>
              </td>
              <td>{{ cart.price }}</td>
              <td>{{ cart.price*cart.count }}</td>
            </tr>
          </tbody>
        </table>
        <div class="text-end mb-3">
          <h5>總計: <span>{{totalPrice}}</span></h5>
        </div>
        <textarea
          class="form-control mb-3"
          rows="3"
          placeholder="備註"
          v-model="orderNote"
        ></textarea>
        <div class="text-end">
          <button class="btn btn-primary" @click="addOrder">送出</button>
        </div>
      </div>
    </div>
    <hr />
    <div class="row justify-content-center">
      <div class="col-8">
        <div class="card">
          <div class="card-body">
            <div class="card-title">
              <h5>訂單</h5>
              <table class="table">
                <thead>
                  <tr>
                    <th scope="col">品項</th>
                    <th scope="col">數量</th>
                    <th scope="col">小計</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="cart in order.cartList" :key="cart.id">
                    <td>{{ cart.name }}</td>
                    <td>{{ cart.price }}</td>
                    <td>{{ cart.totalPrice }}</td>
                  </tr>
                </tbody>
              </table>
              <div class="text-end">備註: <span>{{order.orderNote}}</span></div>
              <div class="text-end">
                <h5>總計: <span>{{order.totalPrice}}</span></h5>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

</template>

<style scoped>

</style>
