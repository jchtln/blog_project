<template>
  <div class="blog">
    <h1>Tous les Articles</h1>
    <div class="articles-grid">
      <article-card 
        v-for="post in posts" 
        :key="post.id" 
        :post="post"
      />
    </div>
  </div>
</template>

<script>
import { ref } from 'vue'
import { posts } from '../data/posts.js'
import ArticleCard from '../components/ArticleCard.vue'

export default {
  name: 'Blog',
  components: {
    ArticleCard
  },
  setup() {
    const postsList = ref(posts)

    return {
      posts: postsList
    }
  }
}
</script>

<style scoped>
.blog {
  padding: 80px 20px;
}

.articles-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}
</style>