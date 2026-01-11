<script setup lang="ts">
import { ref } from 'vue'
import type { Item } from './types/Item'
import ItemField from './components/ItemField.vue'

const userItems: Item[] = [
  { id: 1, name: 'Shoes 1' },
  { id: 2, name: 'Shoes 2' },
  { id: 3, name: 'Shoes 3' },
  { id: 4, name: 'Shoes 4' },
  { id: 5, name: 'T-shirt 1' },
  { id: 6, name: 'T-shirt 2' },
  { id: 7, name: 'T-shirt 3' },
  { id: 8, name: 'T-shirt 4' }
]

const shopItems: Item[] = [
  { id: 11, name: 'Jacket 1' },
  { id: 12, name: 'Jacket 2' },
  { id: 13, name: 'Jacket 3' },
  { id: 14, name: 'Jacket 4' },
  { id: 15, name: 'Hoodie 1' },
  { id: 16, name: 'Hoodie 2' },
  { id: 17, name: 'Hoodie 3' },
  { id: 18, name: 'Hoodie 4' }
]

const selectedUserItems = ref<Item[]>([])
const selectedShopItem = ref<Item | null>(null)

function toggleUserItem(item: Item) {
  const index = selectedUserItems.value.findIndex(i => i.id === item.id)

  if (index !== -1) {
    selectedUserItems.value.splice(index, 1)
    return
  }

  if (selectedUserItems.value.length < 6) {
    selectedUserItems.value.push(item)
  }
}

function selectShopItem(item: Item) {
  selectedShopItem.value = item
}
</script>

<template>
  <div class="page">
    <div class="top">
      <ItemField
        title="Selected user items"
        :items="selectedUserItems"
      />
      <ItemField
        title="Selected shop item"
        :items="selectedShopItem ? [selectedShopItem] : []"
      />
    </div>

    <div class="bottom">
      <ItemField
        title="User items"
        :items="userItems"
        selectable
        :selected-ids="selectedUserItems.map(i => i.id)"
        @item-click="toggleUserItem"
      />

      <ItemField
        title="Shop items"
        :items="shopItems"
        selectable
        :selected-ids="selectedShopItem ? [selectedShopItem.id] : []"
        @item-click="selectShopItem"
      />
    </div>
  </div>
</template>

<style scoped>
.page {
  display: grid;
  gap: 16px;
  padding: 16px;
}

.top,
.bottom {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}
</style>
