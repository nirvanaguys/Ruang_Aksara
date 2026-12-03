<script setup>
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import booksData from '@/data/books.json'
import articlesData from '@/data/articles.json'
import clubsData from '@/data/clubs.json'
import threadsData from '@/data/threads.json'

const router = useRouter()
const isOpen = ref(false)
const searchQuery = ref('')
const selectedIndex = ref(0)
const inputRef = ref(null)

const open = async () => {
  isOpen.value = true
  searchQuery.value = ''
  selectedIndex.value = 0
  await nextTick()
  inputRef.value?.focus()
}

const close = () => {
  isOpen.value = false
}

const navigationItems = [
  { title: 'Beranda Utama', subtitle: 'Halaman depan RuangAksara', path: '/', icon: 'home', shortcut: 'G H' },
  { title: 'Jelajah Tulisan & Resensi', subtitle: 'Katalog lengkap ulasan & karya', path: '/jelajah', icon: 'explore', shortcut: 'G J' },
  { title: 'Forum Diskusi Sastra', subtitle: 'Percakapan & rekomendasi buku', path: '/diskusi', icon: 'forum', shortcut: 'G D' },
  { title: 'Klub Buku & Komunitas', subtitle: 'Lingkar baca tematik aktif', path: '/komunitas', icon: 'groups', shortcut: 'G K' },
  { title: 'Profil & Rak Buku Saya', subtitle: 'Target membaca & koleksi', path: '/profil', icon: 'person', shortcut: 'G P' }
]

// Grouped search results so the modal looks like a clean Search / Command Palette (never a flat navbar dump)
const groupedResults = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()
  const groups = []

  if (!query) {
    // Default state: show Books & Articles first, then Clubs, then quick navigation
    groups.push({
      label: 'Buku Populer',
      items: booksData.slice(0, 4).map(b => ({
        title: b.title,
        subtitle: `${b.author} • ${b.category}`,
        path: `/artikel/${b.id}`,
        icon: 'menu_book',
        badge: `${b.rating} ★`
      }))
    })

    groups.push({
      label: 'Klub Buku Aktif',
      items: clubsData.slice(0, 2).map(c => ({
        title: c.name,
        subtitle: c.currentBook,
        path: '/komunitas',
        icon: 'groups',
        badge: `${c.memberCount} anggota`
      }))
    })

    groups.push({
      label: 'Navigasi Cepat',
      items: navigationItems.slice(0, 4).map(n => ({
        title: n.title,
        subtitle: n.subtitle,
        path: n.path,
        icon: n.icon,
        badge: n.shortcut
      }))
    })

    return groups
  }

  // Filtered Books
  const matchedBooks = booksData
    .filter(b =>
      b.title.toLowerCase().includes(query) ||
      b.author.toLowerCase().includes(query) ||
      b.category.toLowerCase().includes(query)
    )
    .map(b => ({
      title: b.title,
      subtitle: `${b.author} • ${b.category}`,
      path: `/artikel/${b.id}`,
      icon: 'menu_book',
      badge: `${b.rating} ★`
    }))
  if (matchedBooks.length) groups.push({ label: 'Buku', items: matchedBooks })

  // Filtered Articles
  const matchedArticles = articlesData
    .filter(a =>
      a.title.toLowerCase().includes(query) ||
      a.author.name.toLowerCase().includes(query) ||
      a.category.toLowerCase().includes(query)
    )
    .map(a => ({
      title: a.title,
      subtitle: `${a.author.name} • ${a.readTime}`,
      path: `/artikel/${a.slug}`,
      icon: 'article',
      badge: a.category
    }))
  if (matchedArticles.length) groups.push({ label: 'Tulisan & Ulasan', items: matchedArticles })

  // Filtered Threads
  const matchedThreads = threadsData
    .filter(t =>
      t.title.toLowerCase().includes(query) ||
      t.excerpt.toLowerCase().includes(query)
    )
    .map(t => ({
      title: t.title,
      subtitle: `${t.author.name} • ${t.repliesCount} balasan`,
      path: `/diskusi/${t.id}`,
      icon: 'forum',
      badge: t.category
    }))
  if (matchedThreads.length) groups.push({ label: 'Forum Diskusi', items: matchedThreads })

  // Filtered Clubs
  const matchedClubs = clubsData
    .filter(c =>
      c.name.toLowerCase().includes(query) ||
      c.description.toLowerCase().includes(query) ||
      c.currentBook.toLowerCase().includes(query)
    )
    .map(c => ({
      title: c.name,
      subtitle: c.currentBook,
      path: '/komunitas',
      icon: 'groups',
      badge: c.category
    }))
  if (matchedClubs.length) groups.push({ label: 'Klub Buku', items: matchedClubs })

  // Filtered Navigation
  const matchedNav = navigationItems
    .filter(n =>
      n.title.toLowerCase().includes(query) ||
      n.subtitle.toLowerCase().includes(query)
    )
    .map(n => ({
      title: n.title,
      subtitle: n.subtitle,
      path: n.path,
      icon: n.icon,
      badge: n.shortcut
    }))
  if (matchedNav.length) groups.push({ label: 'Navigasi', items: matchedNav })

  return groups
})

// Flat list for keyboard navigation indexing
const flatItems = computed(() => {
  const list = []
  groupedResults.value.forEach(group => {
    group.items.forEach(item => list.push(item))
  })
  return list
})

const getFlatIndex = (groupIdx, itemIdx) => {
  let offset = 0
  for (let i = 0; i < groupIdx; i++) {
    offset += groupedResults.value[i].items.length
  }
  return offset + itemIdx
}

watch(searchQuery, () => {
  selectedIndex.value = 0
})

const navigateTo = (path) => {
  router.push(path)
  close()
}

// Global keyboard shortcut Cmd+K / Ctrl+K + Arrow/Enter navigation
const handleKeyDown = (e) => {
  if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
    e.preventDefault()
    if (isOpen.value) close()
    else open()
    return
  }

  if (!isOpen.value) return

  if (e.key === 'Escape') {
    e.preventDefault()
    close()
  } else if (e.key === 'ArrowDown') {
    e.preventDefault()
    if (flatItems.value.length > 0) {
      selectedIndex.value = (selectedIndex.value + 1) % flatItems.value.length
    }
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    if (flatItems.value.length > 0) {
      selectedIndex.value = (selectedIndex.value - 1 + flatItems.value.length) % flatItems.value.length
    }
  } else if (e.key === 'Enter') {
    e.preventDefault()
    const target = flatItems.value[selectedIndex.value]
    if (target) navigateTo(target.path)
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

defineExpose({ open, close })
</script>

<template>
  <Teleport to="body">
    <div
      v-if="isOpen"
      class="fixed inset-0 z-[100] flex items-start justify-center pt-16 sm:pt-24 px-4 bg-[#1A3331]/40 backdrop-blur-sm"
      @click.self="close"
    >
      <div
        role="dialog"
        aria-modal="true"
        aria-label="Pencarian Cepat RuangAksara"
        class="w-full max-w-[600px] bg-surface/95 backdrop-blur-2xl rounded-2xl border border-border-subtle shadow-[0_24px_56px_rgba(26,51,49,0.22)] overflow-hidden flex flex-col max-h-[75vh] animate-modal-in"
      >
        <!-- Search Input Header -->
        <div class="flex items-center gap-3 px-4 sm:px-5 py-3.5 border-b border-border-subtle shrink-0">
          <span class="material-symbols-outlined text-primary text-[22px] shrink-0">search</span>
          <input
            ref="inputRef"
            v-model="searchQuery"
            type="text"
            placeholder="Ketik judul buku, penulis, artikel, atau diskusi..."
            class="flex-1 min-w-0 bg-transparent text-on-surface text-sm sm:text-base outline-none placeholder:text-on-surface-variant/60"
          />
          <button
            v-if="searchQuery"
            @click="searchQuery = ''; inputRef?.focus()"
            type="button"
            class="p-1 rounded-full text-on-surface-variant hover:text-on-surface hover:bg-surface-variant transition-colors cursor-pointer shrink-0"
            title="Hapus pencarian"
          >
            <span class="material-symbols-outlined text-[18px]">backspace</span>
          </button>
          <button
            @click="close"
            type="button"
            class="p-1.5 rounded-full text-on-surface-variant hover:text-on-surface hover:bg-surface-variant transition-colors cursor-pointer shrink-0"
            title="Tutup (ESC)"
          >
            <span class="material-symbols-outlined text-[18px]">close</span>
          </button>
        </div>

        <!-- Grouped Results List -->
        <div class="overflow-y-auto p-3 space-y-4 flex-1">
          <div v-if="groupedResults.length === 0" class="py-10 text-center space-y-2">
            <span class="material-symbols-outlined text-3xl text-on-surface-variant/40">search_off</span>
            <p class="text-sm text-on-surface-variant">
              Tidak ditemukan hasil untuk "<span class="font-bold text-primary">{{ searchQuery }}</span>"
            </p>
            <p class="text-xs text-on-surface-variant/70">Coba kata kunci seperti "Laut", "Eka", "Puisi", atau "Klub".</p>
          </div>

          <div v-for="(group, gIdx) in groupedResults" :key="group.label" class="space-y-1">
            <div class="px-3 py-1 text-[11px] font-bold uppercase tracking-wider text-on-surface-variant">
              {{ group.label }}
            </div>

            <button
              v-for="(item, iIdx) in group.items"
              :key="item.path + item.title"
              type="button"
              @click="navigateTo(item.path)"
              @mouseenter="selectedIndex = getFlatIndex(gIdx, iIdx)"
              class="w-full flex items-center justify-between gap-3 px-3 py-2.5 rounded-xl text-left transition-colors duration-150 cursor-pointer"
              :class="selectedIndex === getFlatIndex(gIdx, iIdx)
                ? 'bg-primary-light/70 text-primary'
                : 'text-on-surface hover:bg-surface-variant/60'"
            >
              <div class="flex items-center gap-3 min-w-0">
                <div
                  class="w-8 h-8 rounded-lg flex items-center justify-center shrink-0 transition-colors"
                  :class="selectedIndex === getFlatIndex(gIdx, iIdx)
                    ? 'bg-primary text-on-primary'
                    : 'bg-surface-variant text-on-surface-variant'"
                >
                  <span class="material-symbols-outlined text-[18px]">{{ item.icon }}</span>
                </div>
                <div class="min-w-0">
                  <p class="text-sm font-semibold truncate">{{ item.title }}</p>
                  <p class="text-[11px] text-on-surface-variant truncate">{{ item.subtitle }}</p>
                </div>
              </div>

              <span
                v-if="item.badge"
                class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-surface border border-border-subtle text-on-surface-variant whitespace-nowrap shrink-0"
              >
                {{ item.badge }}
              </span>
            </button>
          </div>
        </div>

        <!-- Footer Keyboard Shortcuts Help -->
        <div class="px-4 sm:px-5 py-2.5 bg-surface-variant/40 border-t border-border-subtle flex items-center justify-between text-[11px] text-on-surface-variant shrink-0">
          <div class="flex items-center gap-3">
            <span class="hidden sm:inline-flex items-center gap-1">
              <kbd class="px-1.5 py-0.5 rounded bg-surface border border-border-subtle font-bold">↑</kbd>
              <kbd class="px-1.5 py-0.5 rounded bg-surface border border-border-subtle font-bold">↓</kbd>
              navigasi
            </span>
            <span class="inline-flex items-center gap-1">
              <kbd class="px-1.5 py-0.5 rounded bg-surface border border-border-subtle font-bold">↵</kbd>
              buka
            </span>
          </div>
          <span class="inline-flex items-center gap-1">
            <kbd class="px-1.5 py-0.5 rounded bg-surface border border-border-subtle font-bold">ESC</kbd>
            tutup
          </span>
        </div>
      </div>
    </div>
  </Teleport>
</template>
