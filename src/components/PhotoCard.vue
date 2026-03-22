<template>
    <div class="card h-100 shadow-sm">
        <img :src="photo.imageUrl" class="card-img-top" alt="Фото" style="height: 200px; object-fit: cover;">
        <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ photo.title }}</h5>
            <p class="card-text small text-muted" v-if="photo.description">{{ photo.description }}</p>
            <div class="mt-auto d-flex justify-content-between align-items-center">
                <button @click="$emit('toggle-favorite')" class="btn btn-sm"
                    :class="photo.favorite ? 'btn-danger' : 'btn-outline-danger'">
                    ♥ {{ photo.favorite ? 'В избранном' : 'В избранное' }}
                </button>
                <button @click="$emit('delete')" class="btn btn-sm btn-outline-secondary">
                    🗑 Удалить
                </button>
            </div>
            <small class="text-muted mt-2">Добавлено: {{ formatDate(photo.createdAt) }}</small>
        </div>
    </div>
</template>

<script setup>
defineProps(['photo'])
defineEmits(['toggle-favorite', 'delete'])

const formatDate = (timestamp) => {
    return new Date(timestamp).toLocaleDateString()
}
</script>