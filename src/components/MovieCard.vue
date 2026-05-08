<script setup>
import { ref } from 'vue'

const props = defineProps({
  movie: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['like-movie', 'delete-movie', 'update-movie'])

const isEditing = ref(false)
const editTitle = ref('')
const editRating = ref('')

function startEdit() {
  editTitle.value = props.movie.title
  editRating.value = props.movie.rating
  isEditing.value = true
}

function saveEdit() {
  emit('update-movie', {
    id: props.movie.id,
    title: editTitle.value,
    rating: Number(editRating.value),
  })
  isEditing.value = false
}
</script>

<template>
  <div class="card">
    <div class="poster-wrap">
      <img :src="movie.poster" :alt="movie.title" class="poster" />
      <div class="poster-overlay" />
    </div>

    <div class="body">
      <template v-if="isEditing">
        <input class="edit-input" v-model="editTitle" type="text" placeholder="제목" />
        <input class="edit-input small" v-model="editRating" type="number" min="0" max="10" step="0.1" placeholder="평점" />
      </template>
      <template v-else>
        <h3 class="title">{{ movie.title }}</h3>
        <div class="meta">
          <span class="rating-badge">⭐ {{ movie.rating }}</span>
          <span class="likes-badge">❤️ {{ movie.likes }}</span>
        </div>
      </template>

      <div class="btn-group">
        <template v-if="isEditing">
          <button class="btn save-btn" @click="saveEdit">저장</button>
          <button class="btn cancel-btn" @click="isEditing = false">취소</button>
        </template>
        <template v-else>
          <button class="btn like-btn" @click="$emit('like-movie', movie.id)">추천</button>
          <button class="btn edit-btn" @click="startEdit">수정</button>
          <button class="btn del-btn" @click="$emit('delete-movie', movie.id)">삭제</button>
        </template>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background-color: #1f2937;
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.06);
  transition: transform 0.25s, box-shadow 0.25s;
  display: flex;
  flex-direction: column;
}
.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.5);
}

.poster-wrap {
  position: relative;
  width: 100%;
  height: 260px;
}
.poster {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.poster-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, transparent 50%, rgba(31,41,55,0.95) 100%);
}

.body {
  padding: 16px 18px 18px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex: 1;
}

.title {
  font-size: 1.05rem;
  font-weight: 700;
  color: #f9fafb;
  margin: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.meta {
  display: flex;
  gap: 10px;
}
.rating-badge {
  font-size: 0.82rem;
  font-weight: 600;
  color: #fbbf24;
  background: rgba(251,191,36,0.12);
  padding: 3px 10px;
  border-radius: 20px;
}
.likes-badge {
  font-size: 0.82rem;
  font-weight: 600;
  color: #f87171;
  background: rgba(248,113,113,0.12);
  padding: 3px 10px;
  border-radius: 20px;
}

.edit-input {
  width: 100%;
  padding: 9px 12px;
  background: #111827;
  border: 1px solid rgba(255,255,255,0.15);
  border-radius: 8px;
  color: #f9fafb;
  font-size: 0.95rem;
  outline: none;
  box-sizing: border-box;
  transition: border-color 0.2s;
}
.edit-input:focus {
  border-color: #6366f1;
}
.edit-input.small {
  margin-top: -4px;
}

.btn-group {
  display: flex;
  gap: 8px;
  margin-top: auto;
}
.btn {
  flex: 1;
  padding: 9px 0;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 700;
  font-size: 0.8rem;
  transition: opacity 0.2s, transform 0.1s;
}
.btn:hover { opacity: 0.85; }
.btn:active { transform: scale(0.97); }

.like-btn   { background: #3b82f6; color: #fff; }
.edit-btn   { background: #f59e0b; color: #fff; }
.del-btn    { background: #ef4444; color: #fff; }
.save-btn   { background: #10b981; color: #fff; }
.cancel-btn { background: #4b5563; color: #fff; }
</style>
