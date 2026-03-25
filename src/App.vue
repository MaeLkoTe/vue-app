<template>
  <div class="app">
    <header class="app-header">
      <h1>📚 Book Manager</h1>
      <p>Manage your personal library</p>
    </header>

    <main class="app-main">
      <AddBookForm @add-book="addBook" />

      <BookFilters
        v-model:searchQuery="searchQuery"
        v-model:filter="currentFilter"
        :books="books"
      />

      <div v-if="filteredBooks.length === 0" class="empty-state">
        <div class="empty-state-content">
          <h3>No books found</h3>
          <p>Add your first book or adjust your search filters</p>
        </div>
      </div>

      <div v-else class="books-grid">
        <BookCard
          v-for="book in filteredBooks"
          :key="book.id"
          :book="book"
          @toggle="toggleBook(book.id)"
          @delete="deleteBook(book.id)"
          @rate="rateBook(book.id, $event)"
        />
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'
import type { Book } from './types/types'

// Reactive state
const books = ref<Book[]>([])
const searchQuery = ref('')
const currentFilter = ref<'all' | 'unread' | 'read'>('all')

// Load books from localStorage on mount
const savedBooks = localStorage.getItem('books')
if (savedBooks) {
  try {
    books.value = JSON.parse(savedBooks)
  } catch (error) {
    console.error('Error loading books from localStorage:', error)
  }
}

// Computed properties
const filteredBooks = computed(() => {
  let filtered = books.value

  // Apply search filter
  if (searchQuery.value.trim()) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(book =>
      book.title.toLowerCase().includes(query) ||
      book.author.toLowerCase().includes(query)
    )
  }

  // Apply status filter
  if (currentFilter.value === 'unread') {
    filtered = filtered.filter(book => !book.completed)
  } else if (currentFilter.value === 'read') {
    filtered = filtered.filter(book => book.completed)
  }

  return filtered
})

// Methods
const addBook = (bookData: Omit<Book, 'id' | 'completed' | 'rating'>) => {
  const newBook: Book = {
    id: Date.now().toString(),
    ...bookData,
    completed: false,
    rating: 0
  }
  books.value.push(newBook)
}

const toggleBook = (id: string) => {
  const book = books.value.find(b => b.id === id)
  if (book) {
    book.completed = !book.completed
    if (!book.completed) {
      book.rating = 0 // Reset rating when marking as unread
    }
  }
}

const deleteBook = (id: string) => {
  const index = books.value.findIndex(b => b.id === id)
  if (index > -1) {
    books.value.splice(index, 1)
  }
}

const rateBook = (id: string, rating: number) => {
  const book = books.value.find(b => b.id === id)
  if (book && book.completed) {
    book.rating = rating
  }
}

// Watch for changes and save to localStorage
watch(books, (newBooks) => {
  localStorage.setItem('books', JSON.stringify(newBooks))
}, { deep: true })
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-header {
  text-align: center;
  padding: 2rem 1rem;
  color: white;
}

.app-header h1 {
  margin: 0 0 0.5rem 0;
  font-size: 2.5rem;
  font-weight: 700;
}

.app-header p {
  margin: 0;
  opacity: 0.9;
  font-size: 1.1rem;
}

.app-main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem 2rem 1rem;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
}

.empty-state-content {
  background: white;
  border-radius: 12px;
  padding: 3rem 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  max-width: 400px;
  margin: 0 auto;
}

.empty-state-content h3 {
  margin: 0 0 1rem 0;
  color: #666;
  font-size: 1.5rem;
}

.empty-state-content p {
  margin: 0;
  color: #999;
  line-height: 1.5;
}

.books-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 1.5rem;
  margin-top: 2rem;
}

@media (max-width: 768px) {
  .books-grid {
    grid-template-columns: 1fr;
  }

  .app-header h1 {
    font-size: 2rem;
  }
}
</style>