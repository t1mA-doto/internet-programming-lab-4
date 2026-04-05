<template>
  <div v-if="albums.length > 0" class="album-selector">
    <slot name="header">
      <h3>Альбомы пользователя</h3>
    </slot>

    <label>Выберите альбом: </label>
    <select
      :value="albumId"
      @change="
        $emit(
          'update:albumId',
          ($event.target as HTMLSelectElement).value
            ? Number(($event.target as HTMLSelectElement).value)
            : null,
        )
      "
    >
      <option :value="null">-- Выберите альбом --</option>
      <option v-for="album in albums" :key="album.id" :value="album.id">
        {{ album.title }} (ID: {{ album.id }})
      </option>
    </select>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'

const props = defineProps<{ userId: number | null; albumId?: number | null }>()
const emit = defineEmits<{ (e: 'update:albumId', value: number | null): void }>()

const albums = ref<{ id: number; title: string; userId: number }[]>([])

watch(
  () => props.userId,
  (newUserId) => {
    if (!newUserId) {
      albums.value = []
      emit('update:albumId', null)
      return
    }

    fetch(`https://jsonplaceholder.typicode.com/albums?userId=${newUserId}`)
      .then((res) => res.json())
      .then((data) => {
        albums.value = data
        emit('update:albumId', null)
      })
  },
  { immediate: true },
)
</script>

<style scoped>
.album-selector {
  margin-bottom: 20px;
  padding: 15px;
  background: #e8f4f8;
  border-radius: 5px;
  border-left: 4px solid #2196f3;
}
label {
  margin-right: 10px;
  font-weight: bold;
}
select {
  padding: 5px;
  font-size: 14px;
}
h3 {
  margin: 0 0 10px 0;
  color: #2196f3;
}
</style>
