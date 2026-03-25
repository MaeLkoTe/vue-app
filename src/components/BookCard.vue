<template>
  <div class="book-card" :class="{ completed: book.completed }">
    <div class="book-header">
      <div class="book-info">
        <h3 class="book-title">{{ book.title }}</h3>
        <p class="book-author">by {{ book.author }}</p>
        <span class="book-genre">{{ book.genre }}</span>
      </div>

      <div class="book-status">
        <span v-if="book.completed" class="status-badge completed">
          ✓ Read
        </span>
        <span v-else class="status-badge unread">
          📖 Unread
        </span>
      </div>
    </div>

    <div class="book-actions">
      <div v-if="book.completed" class="rating-section">
        <label class="rating-label">Rate this book:</label>
        <div class="rating-stars">
          <button
            v-for="star in 5"
            :key="star"
            @click="$emit('rate', star)"
            :class="['star-btn', { active: star <= book.rating }]"
            type="button"
          >
            {{ star <= book.rating ? '★' : '☆' }}
          </button>
        </div>
      </div>

      <div class="action-buttons">
        <button
          @click="$emit('toggle')"
          :class="['action-btn', book.completed ? 'btn-secondary' : 'btn-primary']"
        >
          {{ book.completed ? 'Mark Unread' : 'Mark Read' }}
        </button>

        <button @click="$emit('delete')" class="action-btn btn-danger">
          Delete
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { Book } from '../types/types'

interface Props {
  book: Book
}

defineProps<Props>()

defineEmits<{
  toggle: []
  delete: []
  rate: [rating: number]
}>()
</script>

<style scoped>
.book-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border: 2px solid transparent;
}

.book-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.book-card.completed {
  border-color: #4ade80;
  background: linear-gradient(135deg, #f0fdf4 0%, #ffffff 100%);
}

.book-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1.5rem;
}

.book-info {
  flex: 1;
}

.book-title {
  margin: 0 0 0.5rem 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: #333;
  line-height: 1.3;
}

.book-author {
  margin: 0 0 0.5rem 0;
  color: #666;
  font-style: italic;
}

.book-genre {
  display: inline-block;
  background: #e1e5e9;
  color: #555;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.book-status {
  margin-left: 1rem;
}

.status-badge {
  padding: 0.375rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.status-badge.completed {
  background: #dcfce7;
  color: #166534;
}

.status-badge.unread {
  background: #fef3c7;
  color: #92400e;
}

.book-actions {
  border-top: 1px solid #e1e5e9;
  padding-top: 1.5rem;
}

.rating-section {
  margin-bottom: 1rem;
}

.rating-label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #555;
  font-size: 0.9rem;
}

.rating-stars {
  display: flex;
  gap: 0.25rem;
}

.star-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #ddd;
  transition: color 0.2s ease;
  padding: 0.125rem;
}

.star-btn:hover,
.star-btn.active {
  color: #fbbf24;
}

.action-buttons {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.action-btn {
  padding: 0.625rem 1rem;
  border: none;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  flex: 1;
  min-width: 100px;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(102, 126, 234, 0.3);
}

.btn-secondary {
  background: #f3f4f6;
  color: #374151;
  border: 1px solid #d1d5db;
}

.btn-secondary:hover {
  background: #e5e7eb;
}

.btn-danger {
  background: #fee2e2;
  color: #dc2626;
  border: 1px solid #fecaca;
}

.btn-danger:hover {
  background: #fecaca;
  transform: translateY(-1px);
}

@media (max-width: 480px) {
  .book-header {
    flex-direction: column;
    gap: 1rem;
  }

  .book-status {
    margin-left: 0;
    align-self: flex-start;
  }

  .action-buttons {
    flex-direction: column;
  }

  .action-btn {
    flex: none;
  }
}
</style>