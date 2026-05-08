<script setup>
import { ref, computed } from 'vue'
import MovieCard from './components/MovieCard.vue'
import AddMovieForm from './components/AddMovieForm.vue'

const sortBy = ref('rating')

const movies = ref([
  {
    id: 1,
    title: '인터스텔라',
    rating: 9.0,
    likes: 0,
    poster: 'https://image.tmdb.org/t/p/w500/evoEi8SBSvIIEveM3V6nCJ6vKj8.jpg',
  },
  {
    id: 2,
    title: '기생충',
    rating: 8.6,
    likes: 0,
    poster: 'https://image.tmdb.org/t/p/w500/7IiTTgloJzvGI1TAYymCfbfl3vT.jpg',
  },
  {
    id: 3,
    title: '올드보이',
    rating: 8.4,
    likes: 0,
    poster: 'https://image.tmdb.org/t/p/w500/pWDtjs568ZfOTMbURQBYuT4Qxka.jpg',
  },
])

const sortedMovies = computed(() => {
  return [...movies.value].sort((a, b) => b[sortBy.value] - a[sortBy.value])
})

let nextId = 4

function addMovie({ title, rating }) {
  movies.value.push({
    id: nextId++,
    title,
    rating,
    likes: 0,
    poster: 'https://placehold.co/500x750/1a1a2e/ffffff?text=' + encodeURIComponent(title),
  })
}

function likeMovie(id) {
  const movie = movies.value.find(m => m.id === id)
  if (movie) movie.likes++
}

function updateMovie({ id, title, rating }) {
  const movie = movies.value.find(m => m.id === id)
  if (movie) {
    movie.title = title
    movie.rating = rating
  }
}

function deleteMovie(id) {
  movies.value = movies.value.filter(m => m.id !== id)
}
</script>

<template>
  <div class="page">
    <header class="hero">
      <div class="hero-inner">
        <div class="logo">🎬</div>
        <h1>My Movie List</h1>
        <p class="subtitle">당신만의 영화 컬렉션을 관리하세요</p>
      </div>
    </header>

    <main class="content">
      <AddMovieForm @add-movie="addMovie" />

      <div class="toolbar">
        <span class="movie-count">{{ movies.length }}편의 영화</span>
        <div class="sort-bar">
          <button
            class="sort-btn"
            :class="{ active: sortBy === 'rating' }"
            @click="sortBy = 'rating'"
          >
            ⭐ 평점 높은 순
          </button>
          <button
            class="sort-btn"
            :class="{ active: sortBy === 'likes' }"
            @click="sortBy = 'likes'"
          >
            ❤️ 좋아요 많은 순
          </button>
        </div>
      </div>

      <div class="grid">
        <MovieCard
          v-for="movie in sortedMovies"
          :key="movie.id"
          :movie="movie"
          @like-movie="likeMovie"
          @update-movie="updateMovie"
          @delete-movie="deleteMovie"
        />
      </div>
    </main>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #111827;
}

.hero {
  background: linear-gradient(135deg, #1e1b4b 0%, #312e81 50%, #1e3a5f 100%);
  padding: 56px 24px;
  text-align: center;
  border-bottom: 1px solid rgba(255,255,255,0.08);
}
.hero-inner {
  max-width: 600px;
  margin: 0 auto;
}
.logo {
  font-size: 3rem;
  margin-bottom: 12px;
}
h1 {
  font-size: 2.4rem;
  font-weight: 800;
  color: #ffffff;
  letter-spacing: -0.5px;
  margin-bottom: 8px;
}
.subtitle {
  color: rgba(255,255,255,0.6);
  font-size: 1rem;
}

.content {
  max-width: 1100px;
  margin: 0 auto;
  padding: 48px 24px 80px;
}

.toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 28px;
}
.movie-count {
  color: rgba(255,255,255,0.45);
  font-size: 0.9rem;
}
.sort-bar {
  display: flex;
  gap: 8px;
}
.sort-btn {
  padding: 8px 18px;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 20px;
  background-color: transparent;
  color: rgba(255,255,255,0.6);
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}
.sort-btn:hover {
  border-color: rgba(255,255,255,0.5);
  color: #fff;
}
.sort-btn.active {
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border-color: transparent;
  color: #ffffff;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}
</style>
