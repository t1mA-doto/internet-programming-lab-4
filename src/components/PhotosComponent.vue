<template>
  <div v-if="photos.length > 0" class="photo-gallery">
    <slot name="header">
      <h3>Фотографии альбома</h3>
    </slot>

    <div class="photos-grid">
      <div v-for="photo in photos" :key="photo.id" class="photo-card">
        <img :src="photo.thumbnailUrl" :alt="photo.title" />
        <p>{{ photo.title }}</p>
      </div>
    </div>
  </div>

  <div v-else-if="albumId && !loading" class="no-photos">
    <slot name="empty">
      <p>В этом альбоме нет фотографий</p>
    </slot>
  </div>

  <div v-if="albumId && loading" class="loading">
    <slot name="loading">
      <p>Загрузка фотографий...</p>
    </slot>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'

const props = defineProps<{ albumId: number | null }>()

const photos = ref<{ id: number; title: string; thumbnailUrl: string; albumId: number }[]>([])
const loading = ref(false)

watch(
  () => props.albumId,
  (newAlbumId) => {
    if (!newAlbumId) {
      photos.value = []
      loading.value = false
      return
    }

    loading.value = true

    fetch(`https://jsonplaceholder.typicode.com/photos?albumId=${newAlbumId}`)
      .then((res) => res.json())
      .then((data) => {
        photos.value = data
        loading.value = false
      })
      .catch(() => {
        loading.value = false
      })
  },
  { immediate: true },
)
</script>

<style scoped>
.photo-gallery {
  margin-top: 20px;
  padding: 15px;
  background: #f9f9f9;
  border-radius: 5px;
}
.photos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
  margin-top: 15px;
}
.photo-card {
  background: white;
  border-radius: 5px;
  padding: 10px;
  text-align: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}
.photo-card img {
  width: 100%;
  border-radius: 5px;
}
.photo-card p {
  font-size: 12px;
  margin-top: 8px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.loading,
.no-photos {
  text-align: center;
  padding: 20px;
  color: #666;
}
h3 {
  margin: 0 0 10px 0;
  color: #4caf50;
}
</style>
