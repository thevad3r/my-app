<template>
  <div class="container mt-4">
    <h1 class="text-center mb-4">📸 Мой фотоальбом</h1>

    <div class="row justify-content-center">
      <div class="col-md-8 col-lg-6">
        <form @submit.prevent="addPhoto" class="border p-4 rounded shadow-sm bg-light">
          <div class="mb-3">
            <input v-model="newPhoto.title" type="text" class="form-control" placeholder="Название" required>
          </div>
          <div class="mb-3">
            <textarea v-model="newPhoto.description" class="form-control" rows="2"
              placeholder="Описание (необязательно)"></textarea>
          </div>
          <div class="mb-3">
            <label class="form-label">Загрузить фото</label>
            <input type="file" class="form-control" accept="image/*" @change="handleFileUpload">
          </div>
          <button type="submit" class="btn btn-primary w-100">Добавить фото</button>
        </form>
      </div>
    </div>

    <div class="row mt-4 mb-3">
      <div class="col-md-6 offset-md-6">
        <select v-model="sortBy" class="form-select">
          <option value="createdAt">По дате добавления (новые сначала)</option>
          <option value="title">По названию (А–Я)</option>
          <option value="favorite">Сначала избранные</option>
        </select>
      </div>
    </div>

    <div class="row">
      <div v-for="photo in sortedPhotos" :key="photo.id" class="col-md-6 col-lg-4 mb-4">
        <PhotoCard :photo="photo" @toggle-favorite="toggleFavorite(photo.id)" @delete="deletePhoto(photo.id)" />
      </div>
    </div>

    <div v-if="photos.length === 0" class="alert alert-info text-center mt-4">
      Пока нет фотографий. Добавьте первую!
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import PhotoCard from './components/PhotoCard.vue'

const photos = ref([])
const newPhoto = ref({
  title: '',
  description: '',
  imageUrl: ''
})
const sortBy = ref('createdAt')

const loadPhotos = () => {
  const saved = localStorage.getItem('photo-album')
  if (saved) {
    photos.value = JSON.parse(saved)
  }
}

const savePhotos = () => {
  localStorage.setItem('photo-album', JSON.stringify(photos.value))
}

const addPhoto = () => {
  if (!newPhoto.value.title) return
  if (!newPhoto.value.imageUrl) {
    alert('Загрузите фото или введите URL')
    return
  }

  const photo = {
    id: Date.now(),
    title: newPhoto.value.title,
    description: newPhoto.value.description || '',
    imageUrl: newPhoto.value.imageUrl,
    favorite: false,
    createdAt: Date.now()
  }
  photos.value.unshift(photo)
  savePhotos()

  newPhoto.value = { title: '', description: '', imageUrl: '' }

  const fileInput = document.querySelector('input[type="file"]')
  if (fileInput) fileInput.value = ''
}

const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (!file) return
  if (!file.type.startsWith('image/')) {
    alert('Пожалуйста, выберите изображение')
    return
  }
  const reader = new FileReader()
  reader.onload = (e) => {
    newPhoto.value.imageUrl = e.target.result
  }
  reader.readAsDataURL(file)
}

const toggleFavorite = (id) => {
  const photo = photos.value.find(p => p.id === id)
  if (photo) {
    photo.favorite = !photo.favorite
    savePhotos()
  }
}

const deletePhoto = (id) => {
  if (confirm('Удалить фото?')) {
    photos.value = photos.value.filter(p => p.id !== id)
    savePhotos()
  }
}

const sortedPhotos = computed(() => {
  const list = [...photos.value]
  switch (sortBy.value) {
    case 'title':
      return list.sort((a, b) => a.title.localeCompare(b.title))
    case 'favorite':
      return list.sort((a, b) => (b.favorite ? 1 : 0) - (a.favorite ? 1 : 0))
    case 'createdAt':
    default:
      return list.sort((a, b) => b.createdAt - a.createdAt)
  }
})

onMounted(loadPhotos)

watch(photos, savePhotos, { deep: true })
</script>

<style scoped>

</style>