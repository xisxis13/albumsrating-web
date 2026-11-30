<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { useCollectionStore } from '@/stores/collectionStore'
import { EighthNotes, X } from '@lucide/vue'
import CollectionAlbumRowItem from '@/components/CollectionAlbumRowItem.vue'
import type { CollectionItem } from '@/types/collection'

const collectionStore = useCollectionStore()
const searchQuery = ref('')
const filters = [
  { value: 'all', label: 'Tout' },
  { value: 'in-progress', label: 'En cours' },
  { value: 'completed', label: 'Terminés' },
] as const
const selectedFilter = ref<'all' | 'in-progress' | 'completed'>('all')

const filteredItems = computed(() => {
  const query = searchQuery.value.trim().toLocaleLowerCase()

  return collectionStore.items.filter((item) => {
    const ratedTracks = item.album.tracks.filter((track) => track.review?.rating != null).length
    const totalTracks = item.album.tracks.length
    const isCompleted = totalTracks > 0 && ratedTracks === totalTracks
    const matchesFilter =
      selectedFilter.value === 'all' ||
      (selectedFilter.value === 'completed' && isCompleted) ||
      (selectedFilter.value === 'in-progress' && !isCompleted)
    const matchesQuery =
      !query ||
      item.album.title.toLocaleLowerCase().includes(query) ||
      item.album.artists.some((artist) => artist.name.toLocaleLowerCase().includes(query))

    return matchesFilter && matchesQuery
  })
})

onMounted(() => {
  collectionStore.fetchCollection()
})

function remove(item: CollectionItem) {
  const confirmed = window.confirm(
    `Retirer « ${item.album.title} » de votre collection ?\nVos notes et commentaires sur cet album seront supprimés.`,
  )

  if (confirmed) collectionStore.removeAlbum(item.reviewId)
}
</script>

<template>
  <div
    class="flex flex-col min-w-0 min-h-0 w-full h-full p-4 sm:p-6 gap-6 overflow-scroll md:rounded-large md:bg-surface-container-lowest"
  >
    <div class="flex justify-between gap-4">
      <h1 class="headline-small text-on-surface">Ma collection</h1>
      <span v-if="collectionStore.loaded" class="body-medium text-on-surface-variant">
        {{ filteredItems.length }} album{{ filteredItems.length > 1 ? 's' : '' }}
      </span>
    </div>

    <p
      v-if="collectionStore.loading && !collectionStore.loaded"
      class="body-large text-on-surface-variant"
    >
      Chargement...
    </p>

    <div
      v-else-if="collectionStore.loaded && collectionStore.count === 0"
      class="flex flex-col items-center justify-center w-full h-full gap-3"
    >
      <EighthNotes class="w-12 h-12 text-primary" />
      <p class="title-medium text-on-surface">Votre collection est vide</p>
      <p class="body-medium text-on-surface-variant">
        Ajouter des albums depuis la recherche pour les voir apparaitre ici
      </p>
      <RouterLink
        to="/search"
        class="px-6 py-3 rounded-full border border-outline-variant label-large text-on-surface-variant cursor-pointer hover:border-primary hover:text-primary"
      >
        Rechercher un album
      </RouterLink>
    </div>

    <div v-if="collectionStore.loaded && collectionStore.count > 0" class="flex flex-col gap-3">
      <div class="relative">
        <input
          v-model="searchQuery"
          type="search"
          placeholder="Rechercher par album ou artiste"
          aria-label="Rechercher dans votre collection"
          class="w-full px-6 py-3 pr-12 rounded-full border border-outline-variant bg-surface body-large text-on-surface-variant outline-none focus:border-primary"
        />
        <button
          v-if="searchQuery"
          type="button"
          aria-label="Vider la recherche"
          class="absolute inset-y-0 right-3 flex items-center justify-center w-8 text-on-surface-variant cursor-pointer hover:text-on-surface"
          @click="searchQuery = ''"
        >
          <X class="w-5 h-5" aria-hidden="true" />
        </button>
      </div>

      <div class="flex flex-wrap gap-2" role="group" aria-label="Filtrer la collection">
        <button
          v-for="filter in filters"
          :key="filter.value"
          type="button"
          :aria-pressed="selectedFilter === filter.value"
          class="px-4 py-2 rounded-full border label-medium cursor-pointer"
          :class="
            selectedFilter === filter.value
              ? 'border-primary bg-primary text-on-primary'
              : 'border-outline-variant text-on-surface-variant hover:border-primary hover:text-primary'
          "
          @click="selectedFilter = filter.value"
        >
          {{ filter.label }}
        </button>
      </div>
    </div>

    <p
      v-if="collectionStore.loaded && collectionStore.count > 0 && filteredItems.length === 0"
      class="body-large text-on-surface-variant"
    >
      Aucun album ne correspond à votre recherche ou à ce filtre.
    </p>

    <ul v-else-if="collectionStore.loaded && collectionStore.count > 0" class="flex flex-col gap-2">
      <li v-for="item in filteredItems" :key="item.reviewId">
        <CollectionAlbumRowItem
          :to="`/album/${item.album.spotifyId}`"
          :album="item.album"
          :average-rating="item.album.review.averageRating!!"
          :rated-tracks="item.album.tracks.filter((t) => t.review?.rating != null).length"
          :total-tracks="item.album.tracks.length"
          @remove="remove(item)"
        />
      </li>
    </ul>
  </div>
</template>
