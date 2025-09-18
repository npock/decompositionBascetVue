<script setup>
import BasketTableSummary from './BasketTableSummary.vue';

import { inject } from 'vue';
import BasketTableItem from './BasketTableItem.vue';

const basket=inject('basket')
const emit=defineEmits(['descrease-item-quantity','increase-item-quantity','delete-item'])
const decrease=(item)=>{
  emit('descrease-item-quantity',item)
}
const increase=(item)=>{
  emit('increase-item-quantity',item)
}
const remove=(id)=>{
  emit('delete-item',id)
}

</script>

<template>
  <table class="basket-table">
      <thead class="basket-table__header">
        <tr>
          <th>Product Details</th>
          <th>Price</th>
          <th>Quantity</th>
          <th>Subtotal</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody class="basket-table__body">

           <BasketTableItem  v-for="item in basket" :key="item.id" v-bind="item"
           @descrease-item-quantity="decrease(item)"
           @increase-item-quantity="increase(item)"
           @delete-item="remove(item.id)"
           />

        <tr v-if="basket.length === 0">
          <td colspan="5">
            <p class="basket-table__empty">No items</p>
          </td>
         </tr>

      </tbody>
    </table>
    <BasketTableSummary/>
</template>

<style></style>
