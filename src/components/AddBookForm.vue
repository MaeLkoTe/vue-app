<template>
  <div class="add-book-form">
    <h2>Add New Book</h2>
    <form @submit.prevent="handleSubmit" class="form">
      <div class="form-row">
        <div class="form-group">
          <label for="title">Title</label>
          <input
            id="title"
            v-model="formData.title"
            type="text"
            placeholder="Enter book title"
            required
          />
        </div>

        <div class="form-group">
          <label for="author">Author</label>
          <input
            id="author"
            v-model="formData.author"
            type="text"
            placeholder="Enter author name"
            required
          />
        </div>
      </div>

      <div class="form-group">
        <label for="genre">Genre</label>
        <select id="genre" v-model="formData.genre" required>
          <option value="">Select a genre</option>
          <option value="Fiction">Fiction</option>
          <option value="Non-Fiction">Non-Fiction</option>
          <option value="Mystery">Mystery</option>
          <option value="Romance">Romance</option>
          <option value="Science Fiction">Science Fiction</option>
          <option value="Fantasy">Fantasy</option>
          <option value="Biography">Biography</option>
          <option value="History">History</option>
          <option value="Self-Help">Self-Help</option>
          <option value="Poetry">Poetry</option>
          <option value="Other">Other</option>
        </select>
      </div>

      <button type="submit" class="submit-btn" :disabled="!isFormValid">
        <span class="btn-icon">📚</span>
        Add Book
      </button>
    </form>
  </div>
</template>

<script setup lang="ts">
import { reactive, computed } from 'vue'

const emit = defineEmits<{
  'add-book': [book: { title: string; author: string; genre: string }]
}>()

const formData = reactive({
  title: '',
  author: '',
  genre: ''
})

const isFormValid = computed(() => {
  return formData.title.trim() && formData.author.trim() && formData.genre
})

const handleSubmit = () => {
  if (isFormValid.value) {
    emit('add-book', {
      title: formData.title.trim(),
      author: formData.author.trim(),
      genre: formData.genre
    })

    // Reset form
    formData.title = ''
    formData.author = ''
    formData.genre = ''
  }
}
</script>

<style scoped>
.add-book-form {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.add-book-form h2 {
  margin: 0 0 1.5rem 0;
  color: #333;
  font-size: 1.5rem;
  font-weight: 600;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #555;
  font-size: 0.9rem;
}

.form-group input,
.form-group select {
  padding: 0.75rem;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.submit-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 0.875rem 1.5rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  align-self: flex-start;
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.btn-icon {
  font-size: 1.2rem;
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .add-book-form {
    padding: 1.5rem;
  }
}
</style>