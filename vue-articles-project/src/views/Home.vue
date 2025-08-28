<template>
  <div class="home">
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

    <section class="recent-posts">
      <div class="container">
        <h2>Articles récents</h2>
        <div class="posts-grid">
          <ArticleCard 
            v-for="post in recentPosts" 
            :key="post.id"
            :post="post"
          />
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import { computed } from 'vue'
import { posts } from '../data/posts.js'
import ArticleCard from '../components/ArticleCard.vue'

export default {
  name: 'Home',
  components: {
    ArticleCard
  },
  setup() {
    const recentPosts = computed(() => {
      return posts
        .sort((a, b) => new Date(b.date) - new Date(a.date))
        .slice(0, 3)
    })

    return {
      recentPosts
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
</style>