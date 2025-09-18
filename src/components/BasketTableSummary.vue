<script setup>
import { inject } from 'vue';


const basket = inject('basket')
const totalTax=inject('totalTax')
const totalPrice=inject('totalPrice')
</script>

<template>
        <tr v-if="basket.length > 0">
          <td colspan="5">
            <div class="basket-table__summary">
              <p class="basket-table__total">Total <b>$ {{ totalPrice }}</b></p>
              <p>Tax $ {{ totalTax }} </p>
            </div>
          </td>
        </tr>
</template>

<style></style>
