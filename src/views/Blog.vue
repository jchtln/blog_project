<template>
  <div class="blog-page">
    <!-- Header -->
    <section class="blog-header">
      <div class="container">
        <h1>Tous les articles</h1>
        <p>{{ posts.length }} article{{ posts.length > 1 ? 's' : '' }} publié{{ posts.length > 1 ? 's' : '' }}</p>
      </div>
    </section>

    <!-- Filtres -->
    <section class="filters">
      <div class="container">
        <div class="filter-bar">
          <div class="categories">
            <button 
              @click="selectedCategory = ''"
              :class="{ active: selectedCategory === '' }"
              class="filter-btn"
            >
              Toutes les catégories
            </button>
            <button 
              v-for="category in categories"
              :key="category"
              @click="selectedCategory = category"
              :class="{ active: selectedCategory === category }"
              class="filter-btn"
            >
              {{ category }}
            </button>
          </div>
          
          <div class="search-bar">
            <input 
              v-model="searchQuery"
              type="text" 
              placeholder="Rechercher un article..."
              class="search-input"
            >
          </div>
        </div>
      </div>
    </section>

    <!-- Liste des articles -->
    <section class="blog-content">
      <div class="container">
        <div v-if="filteredPosts.length === 0" class="no-posts">
          <h3>Aucun article trouvé</h3>
          <p>Essayez de modifier vos critères de recherche.</p>
        </div>
        
        <div v-else class="posts-list">
          <article 
            v-for="post in filteredPosts" 
            :key="post.id"
            class="post-item"
          >
            <div class="post-content">
              <div class="post-meta">
                <span class="category">{{ post.category }}</span>
                <span class="date">{{ formatDate(post.date) }}</span>
              </div>
              
              <h2>
                <router-link :to="`/blog/${post.slug}`">
                  {{ post.title }}
                </router-link>
              </h2>
              
              <p class="excerpt">{{ post.excerpt }}</p>
              
              <div class="post-footer">
                <div class="tags">
                  <span v-for="tag in post.tags" :key="tag" class="tag">
                    {{ tag }}
                  </span>
                </div>
                
                <router-link :to="`/blog/${post.slug}`" class="read-more">
                  Lire la suite →
                </router-link>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import { posts } from '../data/posts.js'

export default {
  name: 'Blog',
  setup() {
    const selectedCategory = ref('')
    const searchQuery = ref('')

    // Récupérer toutes les catégories uniques
    const categories = computed(() => {
      const allCategories = posts.map(post => post.category)
      return [...new Set(allCategories)]
    })

    // Filtrer les articles selon la catégorie et la recherche
    const filteredPosts = computed(() => {
      let filtered = posts

      // Filtrer par catégorie
      if (selectedCategory.value) {
        filtered = filtered.filter(post => post.category === selectedCategory.value)
      }

      // Filtrer par recherche
      if (searchQuery.value) {
        const query = searchQuery.value.toLowerCase()
        filtered = filtered.filter(post => 
          post.title.toLowerCase().includes(query) ||
          post.excerpt.toLowerCase().includes(query) ||
          post.tags.some(tag => tag.toLowerCase().includes(query))
        )
      }

      // Trier par date (plus récent en premier)
      return filtered.sort((a, b) => new Date(b.date) - new Date(a.date))
    })

    const formatDate = (date) => {
      return new Date(date).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    }

    return {
      posts,
      categories,
      selectedCategory,
      searchQuery,
      filteredPosts,
      formatDate
    }
  }
}
</script>

<style scoped>
.blog-page {
  min-height: 100vh;
  background: #f8f9fa;
}

.blog-header {
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  color: white;
  padding: 80px 20px 60px;
  text-align: center;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.blog-header h1 {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1rem;
}

.blog-header p {
  font-size: 1.2rem;
  opacity: 0.8;
}

.filters {
  background: white;
  padding: 2rem 20px;
  border-bottom: 1px solid #e9ecef;
}

.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 2rem;
  flex-wrap: wrap;
}

.categories {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 0.6rem 1.2rem;
  border: 2px solid #e9ecef;
  background: white;
  color: #495057;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s ease;
}

.filter-btn:hover,
.filter-btn.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.search-bar {
  min-width: 300px;
}

.search-input {
  width: 100%;
  padding: 0.8rem 1rem;
  border: 2px solid #e9ecef;
  border-radius: 25px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s ease;
}

.search-input:focus {
  border-color: #667eea;
}

.blog-content {
  padding: 3rem 20px;
}

.no-posts {
  text-align: center;
  padding: 4rem 2rem;
  color: #6c757d;
}

.posts-list {
  display: grid;
  gap: 2rem;
}

.post-item {
  background: white;
  border-radius: 15px;
  padding: 2.5rem;
  box-shadow: 0 5px 15px rgba(0,0,0,0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.post-item:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.12);
}

.post-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.category {
  background: #667eea;
  color: white;
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
}

.date {
  color: #6c757d;
  font-size: 0.9rem;
}

.post-item h2 {
  margin-bottom: 1rem;
}

.post-item h2 a {
  color: #2c3e50;
  text-decoration: none;
  font-size: 1.8rem;
  font-weight: 600;
  line-height: 1.3;
}

.post-item h2 a:hover {
  color: #667eea;
}

.excerpt {
  color: #6c757d;
  line-height: 1.7;
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.post-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  background: #e9ecef;
  color: #495057;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.85rem;
}

.read-more {
  color: #667eea;
  text-decoration: none;
  font-weight: 600;
  font-size: 1rem;
  transition: color 0.3s ease;
}

.read-more:hover {
  color: #5a6fd8;
}

@media (max-width: 768px) {
  .blog-header h1 {
    font-size: 2.5rem;
  }
  
  .filter-bar {
    flex-direction: column;
    align-items: stretch;
  }
  
  .search-bar {
    min-width: auto;
  }
  
  .post-footer {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>