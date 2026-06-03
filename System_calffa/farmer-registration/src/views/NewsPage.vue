<template>
  <div class="news-page">
    <section class="header-card">
      <div>
        <p class="eyebrow">CALFFA Bulletin</p>
        <h1>News Feed</h1>
        <p class="subtitle">Role-based posting and approval flow with live database data.</p>
      </div>

      <div class="header-actions">
        <span class="count-badge">{{ visiblePostCount }} post(s)</span>
        <button
          v-if="canCreateNews"
          class="btn primary header-btn"
          type="button"
          @click="openCreateModal = true"
        >
          Create News
        </button>
        <button
          v-if="isPresident"
          class="btn header-btn"
          type="button"
          @click="goToPendingApprovals"
        >
          Pending Approvals
        </button>
        <select v-model="quickFilter" class="control-select">
          <option value="all">All</option>
          <option v-if="isFarmer" value="my">My Posts</option>
          <option value="pending">Pending</option>
        </select>
        <select v-model="sortOrder" class="control-select">
          <option value="newest">Newest First</option>
          <option value="oldest">Oldest First</option>
        </select>
      </div>
    </section>

    <div v-if="toastMessage" class="toast" :class="toastType">{{ toastMessage }}</div>

    <section v-if="showPublishedSection" class="section">
      <div class="section-head">
        <h2>{{ isFarmer ? 'Published News (Community Feed)' : 'Published News' }}</h2>
        <span>{{ publishedNews.length }} item(s)</span>
      </div>

      <p v-if="loading" class="muted">Loading news...</p>
      <p v-else-if="publishedNews.length === 0" class="muted">No published news available.</p>

      <div class="feed-scroll">
        <div class="feed-grid">
          <article v-for="item in publishedNews" :key="item.id" class="ig-card" :class="{ 'no-image-card': !item.image }">
            <div class="ig-top">
              <div class="avatar">{{ authorInitials(item.author_name) }}</div>
              <div class="ig-top-meta">
                <strong class="author-name">{{ item.author_name || item.author_role }}</strong>
                <span class="meta-line">{{ formatDate(item.created_at) }}</span>
              </div>
              <div class="top-right-tags">
                <span class="role-pill">{{ item.author_role }}</span>
                <span class="status-pill" :class="`status-${item.status}`">{{ formatStatus(item.status) }}</span>
              </div>
            </div>

            <div class="ig-caption">
              <h3 class="news-title">{{ item.title }}</h3>
              <p class="news-content">{{ item.content }}</p>
              <button
                v-if="isLongContent(item.content)"
                class="read-more-btn"
                type="button"
                @click="openContentModal(item)"
              >
                Read more
              </button>
            </div>

            <div
              v-if="item.image"
              class="ig-image-wrap"
              @click.stop="openImagePreview(resolveImageUrl(item.image), item.title || 'News image')"
            >
              <img
                :src="resolveImageUrl(item.image)"
                alt="News image"
                class="ig-image"
              />
            </div>

            <div class="ig-actions">
              <span class="action-right">
                <button
                  v-if="canEditNewsItem(item)"
                  class="icon-btn edit-btn"
                  type="button"
                  title="Edit news"
                  @click="openEditModal(item)"
                >
                  &#9998;
                </button>
                <button
                  v-if="canDeleteNewsItem(item)"
                  class="icon-btn delete-btn"
                  type="button"
                  title="Delete news"
                  @click="openDeleteModal(item.id)"
                >
                  &#128465;
                </button>
              </span>
            </div>

          </article>
        </div>
      </div>
    </section>

    <section v-if="showMyPostsSection" class="section">
      <div class="section-head">
        <h2>My Submissions</h2>
        <span>{{ mySubmissions.length }} item(s)</span>
      </div>

      <p v-if="loading" class="muted">Loading news...</p>
      <p v-else-if="mySubmissions.length === 0" class="muted">You have no submissions yet.</p>

      <div class="feed-scroll">
        <div class="feed-grid">
          <article v-for="item in mySubmissions" :key="`mine-${item.id}`" class="ig-card" :class="{ 'no-image-card': !item.image }">
            <div class="ig-top">
              <div class="avatar">{{ authorInitials(item.author_name) }}</div>
              <div class="ig-top-meta">
                <strong class="author-name">{{ item.author_name || item.author_role }}</strong>
                <span class="meta-line">{{ formatDate(item.created_at) }}</span>
              </div>
              <div class="top-right-tags">
                <span class="role-pill">{{ item.author_role }}</span>
                <span class="status-pill" :class="`status-${item.status}`">{{ formatStatus(item.status) }}</span>
              </div>
            </div>

            <div class="ig-caption">
              <h3 class="news-title">{{ item.title }}</h3>
              <p class="news-content">{{ item.content }}</p>
              <button
                v-if="isLongContent(item.content)"
                class="read-more-btn"
                type="button"
                @click="openContentModal(item)"
              >
                Read more
              </button>
            </div>

            <div
              v-if="item.image"
              class="ig-image-wrap"
              @click.stop="openImagePreview(resolveImageUrl(item.image), item.title || 'News image')"
            >
              <img
                :src="resolveImageUrl(item.image)"
                alt="News image"
                class="ig-image"
              />
            </div>

            <div class="ig-actions">
              <span class="action-right">
                <button
                  v-if="canEditNewsItem(item)"
                  class="icon-btn edit-btn"
                  type="button"
                  title="Edit news"
                  @click="openEditModal(item)"
                >
                  &#9998;
                </button>
                <button
                  v-if="canDeleteNewsItem(item)"
                  class="icon-btn delete-btn"
                  type="button"
                  title="Delete news"
                  @click="openDeleteModal(item.id)"
                >
                  &#128465;
                </button>
              </span>
            </div>

          </article>
        </div>
      </div>
    </section>

    <section v-if="showMyPostsSection && rejectedSubmissions.length" class="section">
      <div class="rejected-bottom">
        <h3>Rejected ({{ rejectedSubmissions.length }})</h3>
        <ul class="rejected-list">
          <li v-for="item in rejectedSubmissions" :key="`rejected-${item.id}`">
            <strong>{{ item.title }}</strong>
            <span class="meta-line"> - {{ formatDate(item.updated_at || item.created_at) }}</span>
            <span v-if="item.rejection_reason" class="rejection-reason-inline"> | {{ item.rejection_reason }}</span>
            <button class="mini-link" type="button" @click="openEditModal(item)">Edit</button>
            <button class="mini-link danger-link" type="button" @click="openDeleteModal(item.id)">Delete</button>
          </li>
        </ul>
      </div>
    </section>

    <section v-if="showPendingSection" class="section">
      <div class="section-head">
        <h2>{{ isPresident ? 'Pending News (For Review)' : 'Pending News' }}</h2>
        <span>{{ pendingPosts.length }} item(s)</span>
      </div>

      <p v-if="loading" class="muted">Loading news...</p>
      <p v-else-if="pendingPosts.length === 0" class="muted">No pending posts.</p>

      <div class="feed-scroll">
        <div class="feed-grid">
          <article v-for="item in pendingPosts" :key="`pending-${item.id}`" class="ig-card" :class="{ 'no-image-card': !item.image }">
            <div class="ig-top">
              <div class="avatar">{{ authorInitials(item.author_name) }}</div>
              <div class="ig-top-meta">
                <strong class="author-name">{{ item.author_name || item.author_role }}</strong>
                <span class="meta-line">{{ formatDate(item.created_at) }}</span>
              </div>
              <div class="top-right-tags">
                <span class="role-pill">{{ item.author_role }}</span>
                <span class="status-pill" :class="`status-${item.status}`">{{ formatStatus(item.status) }}</span>
              </div>
            </div>

            <div class="ig-caption">
              <h3 class="news-title">{{ item.title }}</h3>
              <p class="news-content">{{ item.content }}</p>
              <button
                v-if="isLongContent(item.content)"
                class="read-more-btn"
                type="button"
                @click="openContentModal(item)"
              >
                Read more
              </button>
            </div>

            <div
              v-if="item.image"
              class="ig-image-wrap"
              @click.stop="openImagePreview(resolveImageUrl(item.image), item.title || 'News image')"
            >
              <img
                :src="resolveImageUrl(item.image)"
                alt="News image"
                class="ig-image"
              />
            </div>

            <div class="ig-actions">
              <span class="action-right">
                <button
                  v-if="canEditNewsItem(item)"
                  class="icon-btn edit-btn"
                  type="button"
                  title="Edit news"
                  @click="openEditModal(item)"
                >
                  &#9998;
                </button>
                <button
                  v-if="canDeleteNewsItem(item)"
                  class="icon-btn delete-btn"
                  type="button"
                  title="Delete news"
                  @click="openDeleteModal(item.id)"
                >
                  &#128465;
                </button>
              </span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <div v-if="openCreateModal" class="modal-backdrop" @click.self="closeCreateModal">
      <div class="modal">
        <h3>Create News</h3>

        <label>Title</label>
        <input v-model="createForm.title" type="text" maxlength="255" />

        <label>Content</label>
        <textarea v-model="createForm.content" rows="6"></textarea>

        <label>Attach Image (optional)</label>
        <input type="file" accept="image/*" @change="onImageSelected" />
        <p v-if="createForm.imageFileName" class="file-name">Selected: {{ createForm.imageFileName }}</p>

        <div class="modal-actions">
          <button class="btn" type="button" @click="closeCreateModal">Cancel</button>
          <button class="btn primary" type="button" :disabled="submitting" @click="submitCreateNews">
            {{ submitting ? 'Submitting...' : 'Submit' }}
          </button>
        </div>
      </div>
    </div>

    <div v-if="openEditNewsModal" class="modal-backdrop" @click.self="closeEditModal">
      <div class="modal">
        <h3>Edit News</h3>

        <label>Title</label>
        <input v-model="editForm.title" type="text" maxlength="255" />

        <label>Content</label>
        <textarea v-model="editForm.content" rows="6"></textarea>

        <label>Image Preview</label>
        <img v-if="editForm.imagePreview" :src="editForm.imagePreview" alt="Current image" class="preview-image" />
        <div v-else class="preview-empty">No image</div>

        <label>Replace Image (optional)</label>
        <input type="file" accept="image/*" @change="onEditImageSelected" />
        <p v-if="editForm.imageFileName" class="file-name">Selected: {{ editForm.imageFileName }}</p>

        <div class="modal-actions">
          <button class="btn" type="button" @click="closeEditModal">Cancel</button>
          <button class="btn primary" type="button" :disabled="submitting" @click="submitEditNews">
            {{ submitting ? 'Saving...' : 'Save Changes' }}
          </button>
        </div>
      </div>
    </div>

    <div v-if="openDeleteConfirmModal" class="modal-backdrop" @click.self="closeDeleteModal">
      <div class="modal delete-modal">
        <h3>Confirm Deletion</h3>
        <p>This action cannot be undone.</p>
        <div class="modal-actions">
          <button class="btn" type="button" @click="closeDeleteModal">Cancel</button>
          <button class="btn danger" type="button" @click="confirmDeleteNews">Delete</button>
        </div>
      </div>
    </div>

    <div v-if="openContentPreviewModal" class="modal-backdrop" @click.self="closeContentModal">
      <div class="modal">
        <h3>{{ contentPreviewItem.title }}</h3>
        <p class="full-content">{{ contentPreviewItem.content }}</p>
        <div class="modal-actions">
          <button class="btn primary" type="button" @click="closeContentModal">Close</button>
        </div>
      </div>
    </div>

    <div v-if="openImagePreviewModal" class="modal-backdrop image-preview-backdrop" @click.self="closeImagePreview">
      <div class="image-preview-modal">
        <button class="image-close-btn" type="button" aria-label="Close image preview" @click="closeImagePreview">&times;</button>
        <img :src="previewImageSrc" :alt="previewImageAlt" class="image-preview-full" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../stores/authStore'

const API_ORIGIN = 'http://localhost:3000'

const authStore = useAuthStore()
const router = useRouter()

const userRole = computed(() => (authStore.currentUser?.role || '').toLowerCase())
const currentUserId = computed(() => Number(authStore.currentUser?.id || 0))
const token = computed(() => authStore.token)

const isFarmer = computed(() => userRole.value === 'farmer')
const isPresident = computed(() => userRole.value === 'president')
const canCreateNews = computed(() => ['farmer', 'president'].includes(userRole.value))

const loading = ref(false)
const submitting = ref(false)
const errorMessage = ref('')
const successMessage = ref('')
const toastMessage = ref('')
const toastType = ref('success')
let toastTimer = null
const newsItems = ref([])

const openCreateModal = ref(false)
const openEditNewsModal = ref(false)
const openDeleteConfirmModal = ref(false)
const openContentPreviewModal = ref(false)
const openImagePreviewModal = ref(false)
const pendingDeleteNewsId = ref(null)
const contentPreviewItem = ref({ title: '', content: '' })
const previewImageSrc = ref('')
const previewImageAlt = ref('News image')
const quickFilter = ref('all')
const sortOrder = ref('newest')
const createForm = ref({
  title: '',
  content: '',
  imageFile: null,
  imageFileName: ''
})
const editForm = ref({
  id: null,
  title: '',
  content: '',
  imageFile: null,
  imageFileName: '',
  imagePreview: ''
})

const sortItems = (items) => [...items].sort((a, b) => {
  const aTime = new Date(a.created_at).getTime()
  const bTime = new Date(b.created_at).getTime()
  return sortOrder.value === 'oldest' ? aTime - bTime : bTime - aTime
})

const publishedNews = computed(() => sortItems(newsItems.value.filter((item) => item.status === 'published')))
const myOwnedNews = computed(() =>
  sortItems(newsItems.value.filter((item) => item.author_id === currentUserId.value))
)
const mySubmissions = computed(() =>
  myOwnedNews.value.filter((item) => item.status !== 'rejected')
)
const rejectedSubmissions = computed(() =>
  myOwnedNews.value.filter((item) => item.status === 'rejected')
)
const pendingPosts = computed(() => {
  const source = isFarmer.value
    ? myOwnedNews.value
    : newsItems.value
  return sortItems(source.filter((item) => item.status === 'pending'))
})

const showPublishedSection = computed(() => quickFilter.value === 'all')
const showMyPostsSection = computed(() => isFarmer.value && (quickFilter.value === 'all' || quickFilter.value === 'my'))
const showPendingSection = computed(() => quickFilter.value === 'pending')
const visiblePostCount = computed(() => {
  if (quickFilter.value === 'my' && isFarmer.value) return myOwnedNews.value.length
  if (quickFilter.value === 'pending') return pendingPosts.value.length
  return publishedNews.value.length
})

const clearMessages = () => {
  errorMessage.value = ''
  successMessage.value = ''
}

const showToast = (message, type = 'success') => {
  toastMessage.value = message
  toastType.value = type
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMessage.value = ''
  }, 2400)
}
watch(errorMessage, (value) => {
  if (value) showToast(value, 'error')
})
watch(successMessage, (value) => {
  if (value) showToast(value, 'success')
})

const authHeaders = () => ({
  Authorization: `Bearer ${token.value}`
})

const handleUnauthorized = (message) => {
  authStore.logout()
  errorMessage.value = message || 'Session expired. Please log in again.'
  setTimeout(() => {
    router.push('/login')
  }, 250)
}

const fetchNews = async () => {
  clearMessages()
  if (!token.value) {
    errorMessage.value = 'Please log in first.'
    return
  }

  loading.value = true
  try {
    const response = await fetch('/api/news', { headers: authHeaders() })
    const data = await response.json()

    if (response.status === 401) {
      handleUnauthorized(data.message || 'Session expired. Please log in again.')
      return
    }

    if (!response.ok || !data.success) {
      throw new Error(data.message || 'Failed to fetch news')
    }

    newsItems.value = data.data || []
  } catch (err) {
    errorMessage.value = err.message || 'Failed to fetch news'
  } finally {
    loading.value = false
  }
}

const onImageSelected = (event) => {
  const file = event.target.files?.[0] || null
  createForm.value.imageFile = file
  createForm.value.imageFileName = file ? file.name : ''
}

const submitCreateNews = async () => {
  clearMessages()
  if (!canCreateNews.value) {
    errorMessage.value = 'You are not allowed to create news.'
    return
  }

  const title = createForm.value.title.trim()
  const content = createForm.value.content.trim()

  if (!title || !content) {
    errorMessage.value = 'Title and content are required.'
    return
  }

  const formData = new FormData()
  formData.append('title', title)
  formData.append('content', content)
  if (createForm.value.imageFile) {
    formData.append('image', createForm.value.imageFile)
  }

  submitting.value = true
  try {
    const response = await fetch('/api/news', {
      method: 'POST',
      headers: authHeaders(),
      body: formData
    })
    const data = await response.json()

    if (response.status === 401) {
      handleUnauthorized(data.message || 'Session expired. Please log in again.')
      return
    }

    if (!response.ok || !data.success) {
      throw new Error(data.message || 'Failed to create news')
    }

    successMessage.value = data.message || 'News submitted successfully.'
    closeCreateModal()
    await fetchNews()
  } catch (err) {
    errorMessage.value = err.message || 'Failed to create news'
  } finally {
    submitting.value = false
  }
}

const closeCreateModal = () => {
  openCreateModal.value = false
  createForm.value = {
    title: '',
    content: '',
    imageFile: null,
    imageFileName: ''
  }
}

const canEditNewsItem = (item) => {
  if (isPresident.value) return true
  if (!isFarmer.value) return false
  return Number(item.author_id) === currentUserId.value
}

const openEditModal = (item) => {
  if (!canEditNewsItem(item)) return
  editForm.value = {
    id: item.id,
    title: item.title || '',
    content: item.content || '',
    imageFile: null,
    imageFileName: '',
    imagePreview: item.image ? resolveImageUrl(item.image) : ''
  }
  openEditNewsModal.value = true
}

const closeEditModal = () => {
  openEditNewsModal.value = false
  editForm.value = {
    id: null,
    title: '',
    content: '',
    imageFile: null,
    imageFileName: '',
    imagePreview: ''
  }
}

const onEditImageSelected = (event) => {
  const file = event.target.files?.[0] || null
  editForm.value.imageFile = file
  editForm.value.imageFileName = file ? file.name : ''
  if (file) {
    editForm.value.imagePreview = URL.createObjectURL(file)
  }
}

const submitEditNews = async () => {
  clearMessages()
  const title = editForm.value.title.trim()
  const content = editForm.value.content.trim()
  const id = Number(editForm.value.id)

  if (!id || !title || !content) {
    errorMessage.value = 'Title and content are required.'
    return
  }

  const formData = new FormData()
  formData.append('news_id', String(id))
  formData.append('title', title)
  formData.append('content', content)
  if (editForm.value.imageFile) {
    formData.append('image', editForm.value.imageFile)
  }

  submitting.value = true
  try {
    const response = await fetch('/api/news/update', {
      method: 'POST',
      headers: authHeaders(),
      body: formData
    })
    const data = await response.json()

    if (response.status === 401) {
      handleUnauthorized(data.message || 'Session expired. Please log in again.')
      return
    }

    if (!response.ok || !data.success) {
      throw new Error(data.message || 'Failed to update news')
    }

    closeEditModal()
    showToast('Post updated successfully.')
    await fetchNews()
  } catch (err) {
    errorMessage.value = err.message || 'Failed to update news'
  } finally {
    submitting.value = false
  }
}

const openDeleteModal = (id) => {
  pendingDeleteNewsId.value = id
  openDeleteConfirmModal.value = true
}

const closeDeleteModal = () => {
  openDeleteConfirmModal.value = false
  pendingDeleteNewsId.value = null
}

const isLongContent = (content) => String(content || '').trim().length > 130

const openContentModal = (item) => {
  contentPreviewItem.value = {
    title: item.title || '',
    content: item.content || ''
  }
  openContentPreviewModal.value = true
}

const closeContentModal = () => {
  openContentPreviewModal.value = false
  contentPreviewItem.value = { title: '', content: '' }
}

const openImagePreview = (src, alt = 'News image') => {
  previewImageSrc.value = src
  previewImageAlt.value = alt
  openImagePreviewModal.value = true
}

const closeImagePreview = () => {
  openImagePreviewModal.value = false
  previewImageSrc.value = ''
  previewImageAlt.value = 'News image'
}

const confirmDeleteNews = async () => {
  if (!pendingDeleteNewsId.value) return
  await deleteNews(pendingDeleteNewsId.value)
  closeDeleteModal()
}

const canDeleteNewsItem = (item) => {
  if (isPresident.value) return true
  if (!isFarmer.value) return false
  return Number(item.author_id) === currentUserId.value
}

const deleteNews = async (id) => {
  clearMessages()

  try {
    const response = await fetch('/api/news/delete', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        ...authHeaders()
      },
      body: JSON.stringify({ news_id: id })
    })
    const data = await response.json()

    if (response.status === 401) {
      handleUnauthorized(data.message || 'Session expired. Please log in again.')
      return
    }

    if (!response.ok || !data.success) {
      throw new Error(data.message || 'Failed to delete news')
    }

    showToast('Post deleted successfully.')
    await fetchNews()
  } catch (err) {
    errorMessage.value = err.message || 'Failed to delete news'
  }
}

const goToPendingApprovals = () => {
  router.push('/president-news-approvals')
}

const resolveImageUrl = (imagePath) => {
  if (!imagePath) return ''
  if (imagePath.startsWith('http://') || imagePath.startsWith('https://')) {
    return imagePath
  }
  const normalized = imagePath.startsWith('/') ? imagePath : `/${imagePath}`
  return `${API_ORIGIN}${normalized}`
}

const authorInitials = (name) => {
  const source = (name || 'User').trim()
  const parts = source.split(/\s+/).filter(Boolean)
  if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase()
  return (parts[0][0] + parts[1][0]).toUpperCase()
}

const formatDate = (date) => {
  if (!date) return ''
  return new Date(date).toLocaleString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const formatStatus = (status) => {
  const normalized = String(status || '').toLowerCase()
  if (normalized === 'pending') return 'Pending'
  if (normalized === 'published') return 'Published'
  if (normalized === 'rejected') return 'Rejected'
  return 'Unknown'
}

onMounted(fetchNews)
</script>

<style scoped>
.news-page {
  max-width: 1220px;
  margin: 0 auto;
  min-height: 100vh;
  padding: 24px;
  background: linear-gradient(180deg, #f8fafc 0%, #ffffff 100%);
  font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
  color: #0f172a;
}

.header-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 18px;
  padding: 24px;
  border-radius: 24px;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  box-shadow: 0 20px 50px rgba(15, 23, 42, 0.08);
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 12px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #64748b;
}

h1 {
  margin: 0;
  font-size: clamp(2rem, 2.2vw, 2.8rem);
  color: #0f172a;
}

.subtitle {
  margin: 10px 0 0;
  color: #475569;
  font-size: 0.96rem;
}

.header-actions {
  display: flex;
  gap: 12px;
  align-items: center;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.count-badge {
  background: #f8fafc;
  border: 1px solid #e5e7eb;
  color: #0f172a;
  border-radius: 999px;
  padding: 10px 14px;
  font-size: 0.9rem;
  font-weight: 700;
}

.control-select {
  border: 1px solid #cbd5e1;
  border-radius: 999px;
  padding: 11px 16px;
  background: #ffffff;
  color: #0f172a;
  font-weight: 700;
}

.control-select option {
  color: #0f172a;
}

.section {
  margin-top: 24px;
}

.section-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 16px;
}

.section-head h2 {
  margin: 0;
  font-size: clamp(1.35rem, 2vw, 1.95rem);
  color: #0f172a;
}

.section-head span {
  font-size: 1rem;
  color: #64748b;
  font-weight: 700;
}

.feed-scroll {
  max-height: 620px;
  overflow-y: auto;
  padding-right: 6px;
}

.feed-scroll::-webkit-scrollbar {
  width: 8px;
}

.feed-scroll::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 999px;
}

.feed-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(420px, 1fr));
  gap: 18px;
  justify-content: center;
}

.ig-card {
  border: 1px solid #e5e7eb;
  border-radius: 24px;
  background: #ffffff;
  min-height: 360px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.ig-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 45px rgba(15, 23, 42, 0.1);
}

.ig-top {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 18px 20px 0;
}

.ig-top-meta {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.author-name {
  font-size: 14px;
  font-weight: 800;
  color: #0f172a;
}

.meta-line {
  font-size: 12px;
  color: #64748b;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #10b981, #34d399);
  color: #ffffff;
  display: grid;
  place-items: center;
  font-weight: 700;
}

.role-pill {
  padding: 6px 12px;
  border-radius: 999px;
  background: #ecfdf5;
  color: #166534;
  font-size: 11px;
  font-weight: 700;
  border: 1px solid #bbf7d0;
}

.top-right-tags {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 8px;
}

.status-pill {
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.01em;
  border: 1px solid transparent;
}

.status-pending {
  background: #fef9c3;
  color: #ca8a04;
  border-color: #fcd34d;
}

.status-published {
  background: #dcfce7;
  color: #166534;
  border-color: #86efac;
}

.status-rejected {
  background: #fee2e2;
  color: #b91c1c;
  border-color: #fecaca;
}

.ig-image-wrap {
  width: 100%;
  cursor: zoom-in;
}

.ig-image {
  width: 100%;
  display: block;
  height: 220px;
  object-fit: cover;
  background: #f8fafc;
}

.ig-caption {
  padding: 18px 20px 16px;
  flex: 1;
}

.news-title {
  margin: 0 0 8px;
  font-size: 20px;
  font-weight: 800;
  color: #0f172a;
}

.news-content {
  margin: 0;
  color: #475569;
  font-size: 14px;
  line-height: 1.75;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.read-more-btn {
  margin-top: 12px;
  border: none;
  background: transparent;
  color: #0f172a;
  font-weight: 700;
  cursor: pointer;
  padding: 0;
}

.ig-actions {
  display: flex;
  gap: 10px;
  padding: 12px 18px 16px;
  font-size: 18px;
}

.action-right {
  margin-left: auto;
  display: inline-flex;
  gap: 10px;
  align-items: center;
}

.icon-btn {
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 18px;
  line-height: 1;
  padding: 0;
}

.delete-btn { color: #ef4444; }
.edit-btn { color: #059669; }

.btn {
  border: 1px solid #e5e7eb;
  border-radius: 999px;
  padding: 12px 18px;
  cursor: pointer;
  background: #ffffff;
  color: #0f172a;
  font-weight: 700;
  font-size: 0.94rem;
}

.btn.primary {
  background: #dcfce7;
  color: #166534;
  border-color: #86efac;
}

.header-btn {
  min-width: 160px;
  min-height: 48px;
  line-height: 1.1;
}

.error,
.success {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 16px;
  font-weight: 700;
}

.error {
  background: #fee2e2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

.success {
  background: #dcfce7;
  color: #14532d;
  border: 1px solid #bbf7d0;
}

.muted { color: #64748b; }

.rejected-bottom {
  margin-top: 16px;
  padding: 18px;
  border: 1px solid #fecaca;
  background: #fef2f2;
  border-radius: 18px;
}

.rejected-bottom h3 {
  margin: 0 0 10px;
  font-size: 14px;
  color: #b91c1c;
}

.rejected-list {
  margin: 0;
  padding-left: 18px;
}

.rejected-list li {
  margin-bottom: 8px;
  color: #475569;
  font-size: 13px;
}

.rejection-reason-inline {
  color: #dc2626;
}

.mini-link,
.danger-link {
  margin-left: 8px;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 12px;
  text-decoration: underline;
}

.mini-link { color: #2563eb; }
.danger-link { color: #dc2626; }

.modal-backdrop,
.image-preview-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.4);
  display: grid;
  place-items: center;
  padding: 18px;
}

.modal {
  width: min(600px, 100%);
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 24px;
  padding: 24px;
  box-shadow: 0 30px 80px rgba(15, 23, 42, 0.12);
}

.modal h3 { margin-top: 0; color: #0f172a; }

.modal label {
  display: block;
  margin-top: 18px;
  font-weight: 700;
  color: #475569;
}

.modal input,
.modal textarea,
.modal select {
  width: 100%;
  box-sizing: border-box;
  margin-top: 8px;
  padding: 14px 16px;
  border-radius: 16px;
  border: 1px solid #e5e7eb;
  background: #f8fafc;
  color: #0f172a;
}

.file-name {
  margin-top: 10px;
  color: #64748b;
  font-size: 13px;
}

.preview-image {
  margin-top: 12px;
  width: 100%;
  max-height: 240px;
  object-fit: cover;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
}

.preview-empty {
  margin-top: 12px;
  padding: 14px;
  border: 1px dashed #cbd5e1;
  border-radius: 16px;
  color: #64748b;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}

.image-preview-modal {
  position: relative;
  width: min(780px, 92vw);
  height: min(540px, 78vh);
  display: grid;
  place-items: center;
}

.image-preview-full {
  width: 100%;
  height: 100%;
  object-fit: contain;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
}

.image-close-btn {
  position: absolute;
  top: -10px;
  right: -6px;
  width: 38px;
  height: 38px;
  border-radius: 999px;
  border: 1px solid #d1d5db;
  background: #ffffff;
  color: #0f172a;
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
}

@media (max-width: 1024px) {
  .feed-grid { grid-template-columns: repeat(auto-fill, minmax(360px, 1fr)); }
}

@media (max-width: 640px) {
  .news-page { padding: 16px; }
  .feed-grid { grid-template-columns: 1fr; }
  .ig-card { min-height: 340px; }
  .ig-image { height: 180px; }
  .header-card { flex-direction: column; align-items: flex-start; }
}
</style>


