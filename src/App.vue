<!-- <script setup lang="ts">
import { reactive, ref, watch } from 'vue'
import InputComponent from './components/InputComponent.vue'
import ButtonComponent from './components/ButtonComponent.vue'
import ListComponent from './components/ListComponent.vue'

const users = ref<{ id: number; email: string; name: string }[]>([])
fetch('https://jsonplaceholder.typicode.com/users')
  .then((res) => res.json())
  .then((data) => (users.value = data))

const form = reactive({
  text: 'Text',
  other: 'Other',
  check: false,
  radio: '',
})

// watch(form, (value, oldValue) => {
//   console.log(value, oldValue)
// })

watch(
  () => form.text + form.other,
  (value) => {
    console.log(value)
  },
)
</script>

<template>
  <div class="main">
    <h1>My app</h1>
    <ListComponent :items="users">
      <template v-slot="{ item }">
        <li>Item {{ item.id }} - {{ item.name }}: {{ item.email }}</li>
      </template>
      <template #name="props">
        <div>{{ props }}</div>
      </template>
    </ListComponent>
    <InputComponent v-model.trim="form.text" v-model:other="form.other" />
    <ButtonComponent @click="form.text = 'Text'"
      >Reset <span :style="{ color: 'red' }">ALL</span>
      <template v-slot:icon>icon</template>
    </ButtonComponent>
    <div>{{ form.text }} {{ form.other }}</div>
    <input :value="form.check" @change="form.check = !form.check" type="checkbox" />
    <input value="one" v-model="form.radio" type="radio" />
    <input value="two" v-model="form.radio" type="radio" />
    <input value="three" v-model="form.radio" type="radio" />
  </div>
</template>
<style scoped></style> -->

<script setup lang="ts">
import { ref, watch } from 'vue'
import UsersComponent from './components/UsersComponent.vue'
import AlbumsComponent from './components/AlbumsComponent.vue'
import PhotosComponent from './components/PhotosComponent.vue'

const selectedUserId = ref<number | null>(null)
const selectedAlbumId = ref<number | null>(null)

watch(selectedUserId, () => {
  selectedAlbumId.value = null
})

const currentStep = ref(1)
watch(selectedUserId, (val) => {
  if (val) currentStep.value = 2
  else currentStep.value = 1
})
watch(selectedAlbumId, (val) => {
  if (val) currentStep.value = 3
  else if (selectedUserId.value) currentStep.value = 2
})
</script>

<template>
  <div class="main">
    <h1>Фотоальбомы пользователей</h1>

    <div class="step" :class="{ active: currentStep >= 1 }">
      <div class="step-number">1</div>
      <div class="step-content">
        <UsersComponent v-model:userId="selectedUserId" />
      </div>
    </div>

    <div class="step" :class="{ active: currentStep >= 2, disabled: !selectedUserId }">
      <div class="step-number">2</div>
      <div class="step-content">
        <AlbumsComponent v-model:albumId="selectedAlbumId" :userId="selectedUserId">
          <template #header>
            <div class="custom-header">
              <h3>Альбомы пользователя №{{ selectedUserId }}</h3>
            </div>
          </template>
        </AlbumsComponent>
      </div>
    </div>

    <div class="step" :class="{ active: currentStep >= 3, disabled: !selectedAlbumId }">
      <div class="step-number">3</div>
      <div class="step-content">
        <PhotosComponent :albumId="selectedAlbumId">
          <template #header>
            <div class="gallery-header">
              <h3>Галерея фотографий</h3>
              <span v-if="selectedAlbumId" class="album-id">Альбом №{{ selectedAlbumId }}</span>
            </div>
          </template>
          <template #loading>
            <div class="custom-loading">
              <div class="spinner"></div>
              <p>Загрузка фотографий, подождите...</p>
            </div>
          </template>
          <template #empty>
            <div class="custom-empty">
              <p>В этом альбоме нет фотографий</p>
            </div>
          </template>
        </PhotosComponent>
      </div>
    </div>
  </div>
</template>

<style scoped>
.main {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 10px;
}

.step {
  display: flex;
  margin-bottom: 20px;
  padding: 15px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  transition: all 0.3s;
}

.step.active {
  border-left: 4px solid #4caf50;
  background: #f9fff9;
}

.step.disabled {
  opacity: 0.6;
  background: #f5f5f5;
}

.step-number {
  width: 40px;
  height: 40px;
  background: #ddd;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 20px;
  margin-right: 15px;
  flex-shrink: 0;
}

.step.active .step-number {
  background: #4caf50;
  color: white;
}

.step-content {
  flex: 1;
}

.custom-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 10px;
}

.custom-header h3 {
  margin: 0;
  color: #2196f3;
}

.gallery-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 15px;
}

.gallery-header h3 {
  margin: 0;
  color: #4caf50;
}

.album-id {
  background: #4caf50;
  color: white;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 12px;
}

.custom-loading {
  text-align: center;
  padding: 30px;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #f3f3f3;
  border-top: 3px solid #4caf50;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 10px;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.custom-empty {
  text-align: center;
  padding: 30px;
  color: #999;
}

.info-panel {
  margin-top: 30px;
  padding: 15px;
  background: #f0f0f0;
  border-radius: 5px;
  font-size: 14px;
}

.info-panel h4 {
  margin: 0 0 10px 0;
  color: #333;
}

.info-panel p {
  margin: 5px 0;
  color: #666;
}
</style>
