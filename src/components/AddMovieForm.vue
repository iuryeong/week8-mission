<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-movie'])

const title = ref('')
const rating = ref('')
const isOpen = ref(false)

function submit() {
  if (!title.value.trim()) {
    alert('제목을 입력해주세요.')
    return
  }
  const ratingNum = Number(rating.value)
  if (rating.value === '' || isNaN(ratingNum) || ratingNum < 0 || ratingNum > 10) {
    alert('평점을 0~10 사이의 숫자로 입력해주세요.')
    return
  }
  emit('add-movie', { title: title.value.trim(), rating: ratingNum })
  title.value = ''
  rating.value = ''
  isOpen.value = false
}
</script>

<template>
  <div class="form-wrap">
    <button v-if="!isOpen" class="open-btn" @click="isOpen = true">
      + 새 영화 추가
    </button>

    <div v-else class="form-card">
      <div class="form-header">
        <h2>새 영화 등록</h2>
        <button class="close-btn" @click="isOpen = false">✕</button>
      </div>
      <div class="form-body">
        <div class="form-group">
          <label>제목</label>
          <input v-model="title" type="text" placeholder="영화 제목을 입력하세요" />
        </div>
        <div class="form-group">
          <label>평점 (0 ~ 10)</label>
          <input v-model="rating" type="number" min="0" max="10" step="0.1" placeholder="예) 8.5" />
        </div>
        <button class="submit-btn" @click="submit">등록하기</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.form-wrap {
  display: flex;
  justify-content: center;
  margin-bottom: 40px;
}

.open-btn {
  padding: 12px 32px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: white;
  border: none;
  border-radius: 12px;
  font-weight: 700;
  font-size: 0.95rem;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.15s;
  letter-spacing: 0.3px;
}
.open-btn:hover {
  opacity: 0.88;
  transform: translateY(-1px);
}

.form-card {
  width: 100%;
  max-width: 480px;
  background-color: #1f2937;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 16px;
  overflow: hidden;
}
.form-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px 16px;
  border-bottom: 1px solid rgba(255,255,255,0.07);
}
h2 {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 700;
  color: #f9fafb;
}
.close-btn {
  background: none;
  border: none;
  color: rgba(255,255,255,0.4);
  font-size: 1rem;
  cursor: pointer;
  padding: 4px;
  transition: color 0.2s;
}
.close-btn:hover { color: #f9fafb; }

.form-body {
  padding: 20px 24px 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
label {
  font-size: 0.85rem;
  font-weight: 600;
  color: rgba(255,255,255,0.5);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
input {
  padding: 11px 14px;
  background: #111827;
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 10px;
  color: #f9fafb;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s;
}
input::placeholder { color: rgba(255,255,255,0.25); }
input:focus { border-color: #6366f1; }

.submit-btn {
  padding: 12px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: white;
  border: none;
  border-radius: 10px;
  font-weight: 700;
  font-size: 0.95rem;
  cursor: pointer;
  transition: opacity 0.2s;
  margin-top: 4px;
}
.submit-btn:hover { opacity: 0.88; }
</style>
