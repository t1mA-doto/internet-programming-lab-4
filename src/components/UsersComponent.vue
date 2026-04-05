<template>
  <div class="user-selector">
    <label>Выберите пользователя: </label>
    <select
      :value="userId"
      @change="
        $emit(
          'update:userId',
          ($event.target as HTMLSelectElement).value
            ? Number(($event.target as HTMLSelectElement).value)
            : null,
        )
      "
    >
      <option :value="null">-- Выберите пользователя --</option>
      <option v-for="user in users" :key="user.id" :value="user.id">
        {{ user.name }} (ID: {{ user.id }})
      </option>
    </select>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

defineProps<{ userId?: number | null }>()
defineEmits<{ (e: 'update:userId', value: number | null): void }>()

const users = ref<{ id: number; name: string; email: string }[]>([])

fetch('https://jsonplaceholder.typicode.com/users')
  .then((res) => res.json())
  .then((data) => (users.value = data))
</script>

<style scoped>
.user-selector {
  margin-bottom: 20px;
  padding: 15px;
  background: #f0f0f0;
  border-radius: 5px;
}
label {
  margin-right: 10px;
  font-weight: bold;
}
select {
  padding: 5px;
  font-size: 14px;
}
</style>
