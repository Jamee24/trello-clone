<template>
  <main class="p-5 font-sans">
    <div class="flex gap-5 py-5 overflow-x-auto">
      <div v-for="(list, index) in lists" :key="list.id" class="bg-gray-100 p-3 rounded-lg min-w-62.5 flex flex-col">
        <h2 class="font-medium mb-2">{{ list.title }}</h2>
        <Draggable :list="list.cards" group="cards">
          <template #item="{ element }">
            <div @click="openModal(index, element)" class="bg-white p-2 my-2 rounded shadow cursor-pointer">
              <span class="text-sm font-medium">{{ element.title }}</span>
              <p class="text-xs text-gray-400">
                {{ element.description }}
              </p>
            </div>
          </template>
        </Draggable>
        <button @click="openModal(index)"
          class="w-full bg-transparent rounded hover:bg-white text-gray-500 p-2 text-left mt-2 text-sm font-medium">
          + Add Card
        </button>
      </div>
    </div>
    <ModalDialog v-if="isModalOpen" :card="editCard" :isOpen="isModalOpen" @save="saveData($event)"
      @close="closeModal" />
  </main>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue';
import Draggable from 'vuedraggable';
import type { Card, List } from './models/types';
import ModalDialog from './components/ModalDialog.vue';

const lists = reactive<List[]>([
  {
    id: 1,
    title: 'To Do',
    cards: [
      { id: 1766849004090, title: 'Task 1', description: 'Description for Task 1' },
      { id: 1766849004091, title: 'Task 2', description: 'Description for Task 2' }
    ]
  },
  {
    id: 2,
    title: 'In Progress',
    cards: [
      { id: 1766849004092, title: 'Task 3', description: 'Description for Task 3' },
      { id: 1766849004093, title: 'Task 4', description: 'Description for Task 4' }
    ]
  },
  {
    id: 3,
    title: 'Done',
    cards: [{ id: 1766849004094, title: 'Task 5', description: 'Description for Task 5' }]
  }
])
const isModalOpen = ref(false);
const editCard = ref<Card | null>(null)
const editIndex = ref<number | null>(null)
const openModal = (index: number, card?: Card) => {
  isModalOpen.value = true
  editIndex.value = index
  if (card) editCard.value = card
}
const closeModal = () => {
  isModalOpen.value = false
  editCard.value = null
  editIndex.value = null
}

const saveData = (card: Card | null) => {
  if (editIndex.value !== null) {
    if (editCard.value) {
      const cardIndex: any = lists[editIndex.value]?.cards.findIndex(c => c.id === editCard.value?.id)
      if (cardIndex !== -1 && card) {
        lists[editIndex.value]?.cards.splice(cardIndex, 1, card)
      }
    } else {
      if (card)
        lists[editIndex.value]?.cards.push(card)
    }
  }
  closeModal()
}
</script>