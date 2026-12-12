<script setup>
import { onUnmounted, ref } from 'vue'

defineProps({
  articles: { type: Array, required: true },
  highlightedId: { type: String, default: '' },
  emptyMessage: { type: String, required: true },
})

const copiedId = ref('')
const manualCopy = ref(null)
let copyTimer

async function shareArticle(id) {
  // 保留部署子目录，去掉当前页的检索参数和锚点。
  const link = new URL(window.location.href)
  link.search = ''
  link.hash = ''
  link.searchParams.set('article', id)
  clearTimeout(copyTimer)
  copiedId.value = ''
  manualCopy.value = null
  try {
    await navigator.clipboard.writeText(link.href)
    copiedId.value = id
    copyTimer = setTimeout(() => { copiedId.value = '' }, 2200)
  } catch {
    manualCopy.value = { id, link: link.href }
  }
}

onUnmounted(() => clearTimeout(copyTimer))
</script>

<template>
  <article
    v-for="article in articles"
    :key="article.id"
    class="article"
    :class="{ 'article--highlighted': article.id === highlightedId }"
    :aria-current="article.id === highlightedId ? 'true' : undefined"
  >
    <div class="article-fields">
      <h3>
        <a
          :href="article.pdfUrl"
          target="_blank"
          rel="noopener"
          :aria-label="article.title + '，在新标签页打开 PDF'"
        >{{ article.title }}</a>
      </h3>
      <p class="article-author">{{ article.author }}</p>
      <time class="article-date" :datetime="article.date">{{ article.date }}</time>
    </div>
    <div class="article-actions">
      <div class="article-share">
        <span role="status">{{ copiedId === article.id ? '链接已复制' : '' }}</span>
        <button
          type="button"
          title="复制分享链接"
          :aria-label="'分享《' + article.title + '》，复制链接'"
          @click="shareArticle(article.id)"
        >
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
            <circle cx="6" cy="12" r="3" />
            <circle cx="18" cy="5" r="3" />
            <circle cx="18" cy="19" r="3" />
            <path d="M8.6 10.5l6.8-4M8.6 13.5l6.8 4" />
          </svg>
        </button>
      </div>
      <details v-if="article.abstract">
        <summary>摘要</summary>
        <p class="abstract">{{ article.abstract }}</p>
      </details>
    </div>
    <label v-if="manualCopy?.id === article.id" class="d-block small mt-2">
      请手动复制分享链接
      <input
        type="text"
        readonly
        class="form-control form-control-sm mt-1"
        :value="manualCopy.link"
        @focus="$event.target.select()"
        @click="$event.target.select()"
      >
    </label>
  </article>
  <p v-if="!articles.length" class="note">{{ emptyMessage }}</p>
</template>
