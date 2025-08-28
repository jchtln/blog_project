<template>
  <div class="post-page">
    <!-- Article non trouvé -->
    <div v-if="!post" class="not-found">
      <div class="container">
        <h1>Article non trouvé</h1>
        <p>L'article que vous recherchez n'existe pas.</p>
        <router-link to="/blog" class="back-btn">
          ← Retour au blog
        </router-link>
      </div>
    </div>

    <!-- Article -->
    <article v-else class="post-article">
      <!-- Header de l'article -->
      <header class="post-header">
        <div class="container">
          <nav class="breadcrumb">
            <router-link to="/">Accueil</router-link>
            <span>/</span>
            <router-link to="/blog">Blog</router-link>
            <span>/</span>
            <span>{{ post.title }}</span>
          </nav>

          <div class="post-meta">
            <span class="category">{{ post.category }}</span>
            <span class="date">{{ formatDate(post.date) }}</span>
          </div>

          <h1>{{ post.title }}</h1>
          
          <div class="post-info">
            <span class="author">Par {{ post.author }}</span>
            <span class="reading-time">{{ readingTime }} min de lecture</span>
          </div>

          <div class="post-tags">
            <span v-for="tag in post.tags" :key="tag" class="tag">
              {{ tag }}
            </span>
          </div>
        </div>
      </header>

      <!-- Contenu de l'article -->
      <section class="post-content">
        <div class="container">
          <div class="content" v-html="formattedContent"></div>
        </div>
      </section>

      <!-- Navigation entre articles -->
      <nav class="post-navigation">
        <div class="container">
          <div class="nav-links">
            <router-link 
              v-if="previousPost"
              :to="`/blog/${previousPost.slug}`" 
              class="nav-link prev"
            >
              <span class="nav-label">Article précédent</span>
              <span class="nav-title">{{ previousPost.title }}</span>
            </router-link>

            <router-link 
              v-if="nextPost"
              :to="`/blog/${nextPost.slug}`" 
              class="nav-link next"
            >
              <span class="nav-label">Article suivant</span>
              <span class="nav-title">{{ nextPost.title }}</span>
            </router-link>
          </div>
        </div>
      </nav>

      <!-- Retour au blog -->
      <section class="back-to-blog">
        <div class="container">
          <router-link to="/blog" class="back-btn">
            ← Retour au blog
          </router-link>
        </div>
      </section>
    </article>
  </div>
</template>

<script>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { posts } from '../data/posts.js'

export default {
  name: 'Post',
  setup() {
    const route = useRoute()
    
    // Trouver l'article par son slug
    const post = computed(() => {
      return posts.find(p => p.slug === route.params.slug)
    })

    // Formater le contenu Markdown en HTML basique
    const formattedContent = computed(() => {
      if (!post.value) return ''
      
      return post.value.content
        .replace(/^# (.*$)/gm, '<h1>$1</h1>')
        .replace(/^## (.*$)/gm, '<h2>$1</h2>')
        .replace(/^### (.*$)/gm, '<h3>$1</h3>')
        .replace(/\*\*(.*)\*\*/g, '<strong>$1</strong>')
        .replace(/\*(.*)\*/g, '<em>$1</em>')
        .replace(/\n\n/g, '</p><p>')
        .replace(/^(.*)$/gm, '<p>$1</p>')
        .replace(/<p><h/g, '<h')
        .replace(/<\/h([1-6])><\/p>/g, '</h$1>')
    })

    // Calculer le temps de lecture estimé
    const readingTime = computed(() => {
      if (!post.value) return 0
      const wordsPerMinute = 200
      const wordCount = post.value.content.split(/\s+/).length
      return Math.ceil(wordCount / wordsPerMinute)
    })

    // Navigation entre articles
    const sortedPosts = computed(() => {
      return posts.sort((a, b) => new Date(b.date) - new Date(a.date))
    })

    const currentIndex = computed(() => {
      return sortedPosts.value.findIndex(p => p.slug === route.params.slug)
    })

    const previousPost = computed(() => {
      const index = currentIndex.value
      return index > 0 ? sortedPosts.value[index - 1] : null
    })

    const nextPost = computed(() => {
      const index = currentIndex.value
      return index < sortedPosts.value.length - 1 ? sortedPosts.value[index + 1] : null
    })

    const formatDate = (date) => {
      return new Date(date).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    }

    return {
      post,
      formattedContent,
      readingTime,
      previousPost,
      nextPost,
      formatDate
    }
  }
}
</script>

<style scoped>
.post-page {
  min-height: 100vh;
  background: #f8f9fa;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 0 20px;
}

.not-found {
  padding: 120px 20px;
  text-align: center;
}

.not-found h1 {
  font-size: 3rem;
  color: #2c3e50;
  margin-bottom: 1rem;
}

.not-found p {
  font-size: 1.2rem;
  color: #6c757d;
  margin-bottom: 2rem;
}

.post-header {
  background: white;
  padding: 2rem 0 3rem;
  border-bottom: 1px solid #e9ecef;
}

.breadcrumb {
  margin-bottom: 2rem;
  font-size: 0.9rem;
}

.breadcrumb a {
  color: #667eea;
  text-decoration: none;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.breadcrumb span {
  margin: 0 0.5rem;
  color: #6c757d;
}

.post-meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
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

.post-header h1 {
  font-size: 3rem;
  font-weight: 700;
  color: #2c3e50;
  line-height: 1.2;
  margin-bottom: 1.5rem;
}

.post-info {
  display: flex;
  align-items: center;
  gap: 2rem;
  margin-bottom: 2rem;
  color: #6c757d;
  font-size: 0.95rem;
}

.post-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  background: #e9ecef;
  color: #495057;
  padding: 0.4rem 0.8rem;
  border-radius: 15px;
  font-size: 0.85rem;
}

.post-content {
  background: white;
  padding: 3rem 0;
}

.content {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #2c3e50;
}

.post-navigation {
  background: white;
  border-top: 1px solid #e9ecef;
  padding: 2rem 0;
}

.nav-links {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.nav-link {
  display: block;
  padding: 1.5rem;
  background: #f8f9fa;
  border-radius: 10px;
  text-decoration: none;
  transition: background-color 0.3s ease;
}

.nav-link:hover {
  background: #e9ecef;
}

.nav-link.next {
  text-align: right;
}

.nav-label {
  display: block;
  font-size: 0.9rem;
  color: #6c757d;
  margin-bottom: 0.5rem;
}

.nav-title {
  display: block;
  font-weight: 600;
  color: #2c3e50;
  line-height: 1.3;
}

.back-to-blog {
  padding: 2rem 0;
  text-align: center;
}

.back-btn {
  display: inline-block;
  background: #667eea;
  color: white;
  padding: 1rem 2rem;
  border-radius: 25px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
}

.back-btn:hover {
  background: #5a6fd8;
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .post-header h1 {
    font-size: 2.2rem;
  }
  
  .post-info {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  
  .nav-links {
    grid-template-columns: 1fr;
  }
  
  .nav-link.next {
    text-align: left;
  }
}

/* Styles pour le contenu formaté */
:deep(.content h1) {
  font-size: 2.5rem;
  font-weight: 700;
  color: #2c3e50;
  margin: 2rem 0 1rem;
  line-height: 1.2;
}

:deep(.content h2) {
  font-size: 2rem;
  font-weight: 600;
  color: #2c3e50;
  margin: 2rem 0 1rem;
  line-height: 1.3;
}

:deep(.content h3) {
  font-size: 1.5rem;
  font-weight: 600;
  color: #2c3e50;
  margin: 1.5rem 0 1rem;
}

:deep(.content p) {
  margin-bottom: 1.5rem;
}

:deep(.content strong) {
  font-weight: 600;
  color: #2c3e50;
}

:deep(.content em) {
  font-style: italic;
}
</style>