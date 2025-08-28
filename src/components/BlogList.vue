<template>
  <div class="blog-list">
    <div v-if="posts.length === 0" class="empty-state">
      <h3>{{ emptyMessage }}</h3>
      <p>{{ emptyDescription }}</p>
    </div>
    
    <div v-else class="posts-container" :class="layoutClass">
      <BlogPost 
        v-for="post in posts" 
        :key="post.id"
        :post="post"
        :layout="layout"
        @click="handlePostClick"
      />
    </div>
    
    <!-- Pagination si nécessaire -->
    <div v-if="showPagination && totalPages > 1" class="pagination">
      <button 
        @click="$emit('page-change', currentPage - 1)"
        :disabled="currentPage <= 1"
        class="page-btn"
      >
        ← Précédent
      </button>
      
      <div class="page-numbers">
        <button
          v-for="page in visiblePages"
          :key="page"
          @click="$emit('page-change', page)"
          :class="{ active: page === currentPage }"
          class="page-number"
        >
          {{ page }}
        </button>
      </div>
      
      <button 
        @click="$emit('page-change', currentPage + 1)"
        :disabled="currentPage >= totalPages"
        class="page-btn"
      >
        Suivant →
      </button>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'
import BlogPost from './BlogPost.vue'

export default {
  name: 'BlogList',
  components: {
    BlogPost
  },
  props: {
    posts: {
      type: Array,
      default: () => []
    },
    layout: {
      type: String,
      default: 'grid', // 'grid', 'list', 'minimal'
      validator: (value) => ['grid', 'list', 'minimal'].includes(value)
    },
    emptyMessage: {
      type: String,
      default: 'Aucun article trouvé'
    },
    emptyDescription: {
      type: String,
      default: 'Il n\'y a pas d\'articles à afficher pour le moment.'
    },
    showPagination: {
      type: Boolean,
      default: false
    },
    currentPage: {
      type: Number,
      default: 1
    },
    totalPages: {
      type: Number,
      default: 1
    },
    maxVisiblePages: {
      type: Number,
      default: 5
    }
  },
  emits: ['post-click', 'page-change'],
  setup(props, { emit }) {
    const layoutClass = computed(() => {
      return {
        'grid-layout': props.layout === 'grid',
        'list-layout': props.layout === 'list',
        'minimal-layout': props.layout === 'minimal'
      }
    })

    // Calcul des pages visibles pour la pagination
    const visiblePages = computed(() => {
      const total = props.totalPages
      const current = props.currentPage
      const max = props.maxVisiblePages
      
      if (total <= max) {
        return Array.from({ length: total }, (_, i) => i + 1)
      }
      
      const half = Math.floor(max / 2)
      let start = Math.max(1, current - half)
      let end = Math.min(total, start + max - 1)
      
      if (end - start + 1 < max) {
        start = Math.max(1, end - max + 1)
      }
      
      return Array.from({ length: end - start + 1 }, (_, i) => start + i)
    })

    const handlePostClick = (post) => {
      emit('post-click', post)
    }

    return {
      layoutClass,
      visiblePages,
      handlePostClick
    }
  }
}
</script>

<style scoped>
.blog-list {
  width: 100%;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #6c757d;
}

.empty-state h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #495057;
}

.posts-container {
  width: 100%;
}

/* Layout Grid */
.grid-layout {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 2rem;
}

/* Layout Liste */
.list-layout {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

/* Layout Minimal */
.minimal-layout {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

/* Pagination */
.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-top: 3rem;
  padding: 2rem 0;
}

.page-btn {
  padding: 0.8rem 1.5rem;
  background: white;
  border: 2px solid #e9ecef;
  color: #495057;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s ease;
}

.page-btn:hover:not(:disabled) {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.page-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.page-numbers {
  display: flex;
  gap: 0.5rem;
}

.page-number {
  width: 45px;
  height: 45px;
  border: 2px solid #e9ecef;
  background: white;
  color: #495057;
  border-radius: 50%;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.page-number:hover {
  background: #f8f9fa;
  border-color: #667eea;
}

.page-number.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

/* Responsive */
@media (max-width: 768px) {
  .grid-layout {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .minimal-layout {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .pagination {
    flex-wrap: wrap;
    gap: 0.5rem;
  }
  
  .page-btn {
    padding: 0.6rem 1rem;
    font-size: 0.9rem;
  }
  
  .page-number {
    width: 40px;
    height: 40px;
    font-size: 0.9rem;
  }
}

@media (max-width: 480px) {
  .empty-state {
    padding: 2rem 1rem;
  }
  
  .page-numbers {
    display: none;
  }
}
</style>