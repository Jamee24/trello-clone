<template>
    <div v-if="isOpen" class="fixed inset-0 bg-gray-100 bg-opacity-25 flex items-center justify-center" dialog
        aria-modal="true">
        <div class="bg-white p-5 rounded max-w-md w-full">
            <h2 class="text-xl font-bold mb-4">{{ card ? 'Edit' : 'Add New' }} Card</h2>
            <input type="text" v-model="title" placeholder="Card Title" aria-label="Card Title" ref="titleInput"
                class="w-full p-2 mb-4 border rounded" />
            <textarea v-model="description" class="w-full p-2 mb-4 border rounded" placeholder="Description"
                aria-label="Card Description"></textarea>

            <div class="flex justify-end gap-2">
                <button @click="emit('close')"
                    class="bg-gray-300 hover:bg-gray-200 text-black px-4 py-2 rounded">Cancel</button>
                <button @click="onSave" class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded">Save</button>
            </div>
        </div>
    </div>
</template>
<script setup lang="ts">
import type { Card } from '@/models/types';
import { ref, watch } from 'vue';

const props = defineProps<{
    isOpen: boolean,
    card: Card | null
}>()
const emit = defineEmits<{
    (e: 'close'): void
    (e: 'save', card: Card | null): void
}>()

const titleInput = ref<HTMLInputElement | null>(null)
const title = ref<string>(props.card ? props.card.title : '')
const description = ref<string>(props.card ? props.card.description : '')

const onSave = () => {
    const emittedData = {
        title: title.value,
        description: description.value,
        id: props.card ? props.card.id : Date.now()
    }
    emit('save', emittedData)
}

watch(() => props.isOpen, (isOpen) => {
    if (isOpen) {
        setTimeout(() => titleInput.value?.focus(), 0)
    }
})
</script>