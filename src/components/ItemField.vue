<script setup lang="ts">
import ItemCard from './ItemCard.vue'
import type { Item } from '../types/Item'

defineProps<{
  title: string
  items: Item[]
  selectable?: boolean
  selectedIds?: number[]
}>()

defineEmits<{
  (e: 'item-click', item: Item): void
}>()
</script>

<template>
  <div class="field">
    <h3>{{ title }}</h3>
    <div class="items">
      <ItemCard
        v-for="item in items"
        :key="item.id"
        :item="item"
        :selected="selectedIds?.includes(item.id)"
        :clickable="selectable"
        @click="$emit('item-click', item)"
      />
    </div>
  </div>
</template>

<style scoped>
.field {
  background: #f6f7f9;
  border: 1px solid #dcdfe4;
  border-radius: 6px;
  padding: 16px;
  min-height: 160px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}

h3 {
  margin: 0 0 12px;
  font-size: 14px;
  font-weight: 600;
  color: #333;
}

.items {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
</style>