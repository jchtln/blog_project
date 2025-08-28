<template>
  <div class="article">
    <article v-if="article">
      <h1>{{ article.title }}</h1>
      <div class="article-meta">
        <span class="category">{{ article.category }}</span>
        <span class="date">{{ formatDate(article.date) }}</span>
      </div>
      <div class="article-content" v-html="article.content"></div>
      <div class="article-tags">
        <span v-for="tag in article.tags" :key="tag" class="tag">{{ tag }}</span>
      </div>
    </article>
    <p v-else>Article non trouvé.</p>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import { posts } from '../data/posts.js'
import { useRoute } from 'vue-router'

export default {
  name: 'Article',
  setup() {
    const route = useRoute()
    const article = ref(null)

    const fetchArticle = () => {
      const slug = route.params.slug
      article.value = posts.find(post => post.slug === slug) || null
    }

    const formatDate = (date) => {
      return new Date(date).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    }

    onMounted(fetchArticle)

    return {
      article,
      formatDate
    }
  }
}
</script>

<style scoped>
.article {
  padding: 40px 20px;
}

.article h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.article-meta {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1.5rem;
}

.category {
  background: #667eea;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
}

.date {
  color: #6c757d;
  font-size: 0.9rem;
}

.article-content {
  margin-bottom: 2rem;
}

.article-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  background: #e9ecef;
  color: #495057;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.8rem;
}
</style>