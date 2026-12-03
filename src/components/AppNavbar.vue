<script setup>
import { useRoute } from 'vue-router'
import BaseButton from './BaseButton.vue'

const route = useRoute()
const emit = defineEmits(['openCommandPalette'])

const navLinks = [
  { name: 'Beranda', path: '/' },
  { name: 'Jelajah', path: '/jelajah' },
  { name: 'Diskusi', path: '/diskusi' },
  { name: 'Komunitas', path: '/komunitas' }
]

const isActive = (path) => {
  if (path === '/') return route.path === '/'
  return route.path.startsWith(path)
}
</script>

<template>
  <header class="fixed top-0 left-0 right-0 z-40 bg-glass-strong backdrop-blur-xl border-b border-border-subtle shadow-[0_1px_8px_rgba(26,51,49,0.04)] transition-all">
    <div class="h-16 max-w-[1140px] mx-auto px-4 sm:px-6 flex items-center justify-between gap-3">
      <!-- Brand Logo & Desktop Navigation Links -->
      <div class="flex items-center gap-5 lg:gap-6 min-w-0">
        <router-link to="/" class="flex items-center gap-2.5 group shrink-0">
          <div class="w-8 h-8 rounded-lg bg-primary flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <span class="material-symbols-outlined text-[18px]">menu_book</span>
          </div>
          <span class="font-headline-sm text-lg font-bold text-primary tracking-tight group-hover:text-primary-dark transition-colors whitespace-nowrap">
            RuangAksara
          </span>
        </router-link>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-1 shrink-0">
          <router-link
            v-for="link in navLinks"
            :key="link.path"
            :to="link.path"
            class="px-3.5 py-1.5 rounded-full font-label-md text-sm font-semibold transition-all duration-150 whitespace-nowrap"
            :class="isActive(link.path)
              ? 'bg-primary text-on-primary shadow-sm'
              : 'text-on-surface-variant hover:text-on-surface hover:bg-surface-variant/70'"
          >
            {{ link.name }}
          </router-link>
        </nav>
      </div>

      <!-- Action items & Command Palette trigger -->
      <div class="flex items-center gap-2.5 sm:gap-3 shrink-0">
        <!-- Desktop/Tablet Search Trigger Pill -->
        <button
          @click="emit('openCommandPalette')"
          type="button"
          class="hidden md:flex items-center justify-between gap-3 px-3.5 py-1.5 rounded-full bg-surface border border-border-subtle shadow-[0_2px_8px_rgba(26,51,49,0.04)] hover:bg-surface-variant/80 hover:border-primary/20 hover:text-on-surface transition-all text-on-surface-variant cursor-pointer text-xs whitespace-nowrap shrink-0"
          aria-label="Buka pencarian cepat"
        >
          <span class="flex items-center gap-2">
            <span class="material-symbols-outlined text-[16px] text-primary">search</span>
            <span>Cari buku &amp; tulisan...</span>
          </span>
          <kbd class="px-1.5 py-0.5 rounded bg-surface-variant text-on-surface font-code-kbd text-[10px] font-bold">⌘ K</kbd>
        </button>

        <!-- Mobile/Small Tablet search button -->
        <button
          @click="emit('openCommandPalette')"
          type="button"
          class="md:hidden w-9 h-9 rounded-full bg-surface border border-border-subtle flex items-center justify-center text-on-surface-variant hover:text-primary hover:bg-surface-variant transition-colors cursor-pointer shrink-0"
          aria-label="Cari"
        >
          <span class="material-symbols-outlined text-[18px]">search</span>
        </button>

        <!-- Gabung CTA (wrapped cleanly so display classes don't conflict) -->
        <div class="hidden sm:block shrink-0">
          <BaseButton to="/masuk" size="sm">
            Gabung
          </BaseButton>
        </div>

        <!-- Profile Avatar Link -->
        <router-link
          to="/profil"
          class="w-9 h-9 rounded-full overflow-hidden border border-primary/20 hover:ring-2 hover:ring-primary/40 transition-all flex items-center justify-center bg-primary-light shrink-0"
          title="Profil Saya"
        >
          <img
            src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=120&q=80"
            alt="Profil Farah"
            class="w-full h-full object-cover"
          />
        </router-link>
      </div>
    </div>
  </header>
</template>
