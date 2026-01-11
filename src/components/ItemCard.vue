<script setup lang="ts">
import type { Item } from '../types/Item'

defineProps<{
  item: Item
  selected?: boolean
  clickable?: boolean
}>()
</script>

<template>
  <div class="card" :class="{ selected, clickable }">
    {{ item.name }}
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border: 1px solid #dcdfe4;
  border-radius: 4px;
  padding: 10px 14px;
  min-width: 90px;
  text-align: center;
  font-size: 14px;
  color: #333;
}

.selected {
  background: #2c2c2c;
  color: #fff;
  border-color: #2c2c2c;
}

.clickable {
  cursor: pointer;
}
</style>