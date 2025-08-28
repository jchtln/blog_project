<template>
  <article 
    class="blog-post" 
    :class="layoutClass"
    @click="handleClick"
  >
    <!-- Image d'en-tête (si disponible) -->
    <div v-if="post.image && layout !== 'minimal'" class="post-image">
      <img :src="post.image" :alt="post.title" />
      <div class="image-overlay">
        <span class="category-badge">{{ post.category }}</span>
      </div>
    </div>

    <!-- Contenu de l'article -->
    <div class="post-content">
      <!-- Métadonnées -->
      <div class="post-meta">
        <span v-if="!post.image || layout === 'minimal'" class="category">
          {{ post.category }}
        </span>
        <span class="date">{{ formattedDate }}</span>
        <span v-if="showReadingTime" class="reading-time">
          {{ readingTime }} min
        </span>
      </div>

      <!-- Titre -->
      <h3 class="post-title">
        <router-link :to="`/blog/${post.slug}`" class="title-link">
          {{ post.title }}
        </router-link>
      </h3>

      <!-- Extrait -->
      <p v-if="showExcerpt" class="post-excerpt">
        {{ truncatedExcerpt }}
      </p>

      <!-- Auteur (si layout liste) -->
      <div v-if="layout === 'list' && post.author" class="post-author">
        <span>Par {{ post.author }}</span>
      </div>

      <!-- Tags -->
      <div v-if="showTags && post.tags && post.tags.length > 0" class="post-tags">
        <span 
          v-for="tag in visibleTags" 
          :key="tag" 
          class="tag"
          @click.stop="$emit('tag-click', tag)"
        >
          {{ tag }}
        </span>
        <span v-if="post.tags.length > maxTags" class="more-tags">
          +{{ post.tags.length - maxTags }}
        </span>
      </div>

      <!-- Actions -->
      <div class="post-actions">
        <router-link :to="`/blog/${post.slug}`" class="read-more">
          {{ readMoreText }}
        </router-link>
        
        <div v-if="showActions" class="action-buttons">
          <button 
            @click.stop="$emit('bookmark', post)"
            class="action-btn"
            :class="{ active: post.isBookmarked }"
            title="Ajouter aux favoris"
          >
            ♡
          </button>
          <button 
            @click.stop="$emit('share', post)"
            class="action-btn"
            title="Partager"
          >
            ↗
          </button>
        </div>
      </div>
    </div>
  </article>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'BlogPost',
  props: {
    post: {
      type: Object,
      required: true
    },
    layout: {
      type: String,
      default: 'grid', // 'grid', 'list', 'minimal'
      validator: (value) => ['grid', 'list', 'minimal'].includes(value)
    },
    showExcerpt: {
      type: Boolean,
      default: true
    },
    showTags: {
      type: Boolean,
      default: true
    },
    showActions: {
      type: Boolean,
      default: false
    },
    showReadingTime: {
      type: Boolean,
      default: false
    },
    maxTags: {
      type: Number,
      default: 3
    },
    excerptLength: {
      type: Number,
      default: 150
    },
    readMoreText: {
      type: String,
      default: 'Lire la suite →'
    }
  },
  emits: ['click', 'tag-click', 'bookmark', 'share'],
  setup(props, { emit }) {
    const layoutClass = computed(() => ({
      'grid-layout': props.layout === 'grid',
      'list-layout': props.layout === 'list',
      'minimal-layout': props.layout === 'minimal'
    }))

    const formattedDate = computed(() => {
      return new Date(props.post.date).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    })

    const truncatedExcerpt = computed(() => {
      if (!props.post.excerpt) return ''
      if (props.post.excerpt.length <= props.excerptLength) {
        return props.post.excerpt
      }
      return props.post.excerpt.substring(0, props.excerptLength) + '...'
    })

    const visibleTags = computed(() => {
      return props.post.tags ? props.post.tags.slice(0, props.maxTags) : []
    })

    const readingTime = computed(() => {
      if (!props.post.content) return 1
      const wordsPerMinute = 200
      const wordCount = props.post.content.split(/\s+/).length
      return Math.ceil(wordCount / wordsPerMinute)
    })

    const handleClick = () => {
      emit('click', props.post)
    }

    return {
      layoutClass,
      formattedDate,
      truncatedExcerpt,
      visibleTags,
      readingTime,
      handleClick
    }
  }
}
</script>

<style scoped>
.blog-post {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0,0,0,0.08);
  transition: all 0.3s ease;
  cursor: pointer;
  height: fit-content;
}

.blog-post:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.15);
}

/* Layout Grid */
.grid-layout {
  display: flex;
  flex-direction: column;
}

.grid-layout .post-content {
  padding: 1.5rem;
}

/* Layout List */
.list-layout {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  max-width: none;
}

.list-layout .post-image {
  width: 200px;
  height: 150px;
  flex-shrink: 0;
}

.list-layout .post-content {
  padding: 2rem;
  flex: 1;
}

/* Layout Minimal */
.minimal-layout {
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.minimal-layout:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
}

.minimal-layout .post-content {
  padding: 0;
}

/* Image */
.post-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.post-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.blog-post:hover .post-image img {
  transform: scale(1.05);
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(to bottom, rgba(0,0,0,0.3), transparent);
  padding: 1rem;
  display: flex;
  justify-content: flex-end;
  align-items: flex-start;
}

.category-badge {
  background: rgba(102, 126, 234, 0.9);
  color: white;
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

/* Métadonnées */
.post-meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
  font-size: 0.9rem;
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
}

.reading-time {
  color: #6c757d;
  font-size: 0.8rem;
}

.reading-time::before {
  content: "📖 ";
}

/* Titre */
.post-title {
  margin-bottom: 1rem;
  line-height: 1.3;
}

.title-link {
  color: #2c3e50;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.2rem;
}

.minimal-layout .title-link {
  font-size: 1.1rem;
}

.list-layout .title-link {
  font-size: 1.4rem;
}

.title-link:hover {
  color: #667eea;
}

/* Extrait */
.post-excerpt {
  color: #6c757d;
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.minimal-layout .post-excerpt {
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

/* Auteur */
.post-author {
  margin-bottom: 1rem;
  font-size: 0.9rem;
  color: #495057;
  font-weight: 500;
}

/* Tags */
.post-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tag {
  background: #e9ecef;
  color: #495057;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.tag:hover {
  background: #667eea;
  color: white;
}

.more-tags {
  color: #6c757d;
  font-size: 0.8rem;
  padding: 0.3rem 0.5rem;
}

/* Actions */
.post-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.read-more {
  color: #667eea;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.9rem;
  transition: color 0.3s ease;
}

.read-more:hover {
  color: #5a6fd8;
}

.action-buttons {
  display: flex;
  gap: 0.5rem;
}

.action-btn {
  background: none;
  border: none;
  color: #6c757d;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 50%;
  width: 35px;
  height: 35px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  font-size: 1.1rem;
}

.action-btn:hover {
  background: #f8f9fa;
  color: #667eea;
}

.action-btn.active {
  color: #dc3545;
}

/* Responsive */
@media (max-width: 768px) {
  .list-layout {
    flex-direction: column;
  }
  
  .list-layout .post-image {
    width: 100%;
    height: 200px;
  }
  
  .list-layout .post-content {
    padding: 1.5rem;
  }
  
  .post-meta {
    flex-wrap: wrap;
    gap: 0.5rem;
  }
}
</style>