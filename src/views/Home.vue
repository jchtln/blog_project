<template>
  <div class="home">
    <!-- Section Hero -->
    <section class="hero">
      <div class="hero-content">
        <h1>Bienvenue sur mon Blog</h1>
        <p class="hero-subtitle">
          Découvrez mes articles sur le développement web, Vue.js et bien plus encore
        </p>
        <router-link to="/blog" class="cta-button">
          Voir tous les articles
        </router-link>
      </div>
    </section>

    <!-- Articles récents -->
    <section class="recent-posts">
      <div class="container">
        <h2>Articles récents</h2>
        <div class="posts-grid">
          <article 
            v-for="post in recentPosts" 
            :key="post.id"
            class="post-card"
          >
            <div class="post-meta">
              <span class="category">{{ post.category }}</span>
              <span class="date">{{ formatDate(post.date) }}</span>
            </div>
            <h3>
              <router-link :to="`/blog/${post.slug}`">
                {{ post.title }}
              </router-link>
            </h3>
            <p class="excerpt">{{ post.excerpt }}</p>
            <div class="post-tags">
              <span v-for="tag in post.tags" :key="tag" class="tag">
                {{ tag }}
              </span>
            </div>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { computed } from 'vue'
import { posts } from '../data/posts.js'

export default {
  name: 'Home',
  setup() {
    // Récupérer les 3 articles les plus récents
    const recentPosts = computed(() => {
      return posts
        .sort((a, b) => new Date(b.date) - new Date(a.date))
        .slice(0, 3)
    })

    const formatDate = (date) => {
      return new Date(date).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    }

    return {
      recentPosts,
      formatDate
    }
  }
}
</script>

<style scoped>
.home {
  min-height: 100vh;
}

.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 120px 20px 80px;
  text-align: center;
}

.hero-content h1 {
  font-size: 3.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.3rem;
  margin-bottom: 2rem;
  opacity: 0.9;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.cta-button {
  display: inline-block;
  background: white;
  color: #667eea;
  padding: 15px 30px;
  border-radius: 50px;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.1rem;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

.recent-posts {
  padding: 80px 20px;
  background: #f8f9fa;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.recent-posts h2 {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  color: #2c3e50;
}

.posts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.post-card {
  background: white;
  border-radius: 15px;
  padding: 2rem;
  box-shadow: 0 5px 15px rgba(0,0,0,0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.post-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.15);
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
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.date {
  color: #6c757d;
  font-size: 0.9rem;
}

.post-card h3 {
  margin-bottom: 1rem;
}

.post-card h3 a {
  color: #2c3e50;
  text-decoration: none;
  font-size: 1.4rem;
  font-weight: 600;
  line-height: 1.3;
}

.post-card h3 a:hover {
  color: #667eea;
}

.excerpt {
  color: #6c757d;
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.post-tags {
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

@media (max-width: 768px) {
  .hero-content h1 {
    font-size: 2.5rem;
  }
  
  .posts-grid {
    grid-template-columns: 1fr;
  }
}
</style>