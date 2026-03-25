<template>
  <div class="book-filters">
    <div class="search-section">
      <div class="search-input">
        <span class="search-icon">🔍</span>
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Search by title or author..."
        />
      </div>
    </div>

    <div class="filters-section">
      <div class="filter-buttons">
        <button
          v-for="option in filterOptions"
          :key="option.value"
          @click="$emit('update:filter', option.value)"
          :class="['filter-btn', { active: filter === option.value }]"
        >
          {{ option.label }}
        </button>
      </div>

      <div class="stats">
        <div class="stat-item">
          <span class="stat-label">Total:</span>
          <span class="stat-value">{{ total }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">Read:</span>
          <span class="stat-value">{{ completed }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">Unread:</span>
          <span class="stat-value">{{ total - completed }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import type { Book } from '../types/types'

interface Props {
  filter: 'all' | 'unread' | 'read'
  books: Book[]
}

const props = defineProps<Props>()

defineEmits<{
  'update:filter': ['all' | 'unread' | 'read']
}>()

const searchQuery = defineModel<string>('searchQuery')

const filterOptions = [
  { value: 'all' as const, label: 'All Books' },
  { value: 'unread' as const, label: 'Unread' },
  { value: 'read' as const, label: 'Read' }
]

const total = computed(() => props.books.length)
const completed = computed(() => props.books.filter(b => b.completed).length)
</script>

<style scoped>
.book-filters {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.search-section {
  margin-bottom: 1.5rem;
}

.search-input {
  position: relative;
}

.search-icon {
  position: absolute;
  left: 1rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.2rem;
  color: #999;
}

.search-input input {
  width: 100%;
  padding: 0.875rem 0.875rem 0.875rem 3rem;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.search-input input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.filters-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.filter-buttons {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 0.5rem 1rem;
  border: 2px solid #e1e5e9;
  background: white;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.filter-btn:hover {
  border-color: #667eea;
  background: #f8f9ff;
}

.filter-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: #667eea;
}

.stats {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.stat-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.stat-label {
  font-weight: 500;
  color: #666;
  font-size: 0.9rem;
}

.stat-value {
  font-weight: 600;
  color: #333;
  background: #f5f7fa;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  min-width: 1.5rem;
  text-align: center;
}

@media (max-width: 768px) {
  .filters-section {
    flex-direction: column;
    align-items: stretch;
  }

  .filter-buttons {
    justify-content: center;
  }

  .stats {
    justify-content: center;
  }
}
</style>