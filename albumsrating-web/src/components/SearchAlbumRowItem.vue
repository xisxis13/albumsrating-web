<script setup lang="ts">
import type { PropType } from 'vue'
import { EighthNotes, Plus, Check } from '@lucide/vue'
import type { SearchAlbum } from '@/types/album'

defineProps({
  to: {
    type: String,
    required: true,
  },
  album: {
    type: Object as PropType<SearchAlbum>,
    required: true,
  },
  isInCollection: {
    type: Boolean,
    required: true,
  },
  isAdding: {
    type: Boolean,
    required: true,
  },
})

const emit = defineEmits<{
  add: []
}>()

function formatYear(date: string) {
  return date.slice(0, 4)
}
</script>

<template>
  <div class="flex flex-1 items-center min-w-0 py-2 pr-2 md:pr-0 gap-4 rounded-small hover:bg-surface-container-low">
    <RouterLink
      :to="{ name: 'album', params: { spotifyId: album.spotifyId } }"
      class="flex min-w-0 flex-1 gap-4 rounded-small cursor-pointer"
    >
      <img
        v-if="album.coverUrl"
        :src="album.coverUrl"
        :alt="`Cover de ${album.title}`"
        class="aspect-square w-24 rounded-small object-cover shadow-sm"
      >

      <div v-else class="flex items-center justify-center aspect-square w-24 rounded-small bg-surface-container-high">
        <EighthNotes class="w-8 h-8 text-on-surface-variant" />
      </div>

      <div class="flex min-w-0 flex-1 flex-col">
        <span class="title-medium text-on-surface whitespace-normal line-clamp-2">{{ album.title }}</span>
        <span class="body-medium text-on-surface-variant truncate">{{ album.artists.map((a) => a.name).join(', ') }}</span>
        <span class="body-small text-outline truncate">{{ formatYear(album.releaseDate) }} • {{ album.totalTracks }} titre{{ album.totalTracks > 1 ? 's' : '' }}</span>
      </div>
    </RouterLink>

    <template class="md:flex hidden">
      <span
        v-if="isInCollection"
        class="flex items-center justify-center w-fit h-fit px-4 py-2 rounded-full bg-primary-container label-small sm:label-medium text-on-primary-container whitespace-nowrap"
      >
        Dans ma collection
      </span>

      <button
        v-else
        @click="emit('add')"
        :disabled="isAdding"
        class="flex items-center justify-center w-fit h-fit px-4 py-2 rounded-small bg-surface-container label-small sm:label-medium whitespace-nowrap text-on-surface-variant cursor-pointer hover:bg-surface-container-high hover:text-on-surface hover:rounded-extra-small disabled:opacity-50 disabled:cursor-wait"
      >
        {{ isAdding ? 'Ajout...' : 'Ajouter' }}
      </button>
    </template>

    <template class="flex md:hidden">
      <div
        v-if="isInCollection"
        class="flex items-center justify-center aspect-square w-10 rounded-full text-on-primary-container bg-primary-container cursor-pointer"
      >
        <Check class="w-5 h-5" />
      </div>

      <button
        v-else
        @click="emit('add')"
        :disabled="isAdding"
        class="flex items-center justify-center aspect-square w-10 rounded-small text-on-surface-variant bg-surface-container cursor-pointer disabled:opacity-50 disabled:cursor-wait"
      >
        <Plus class="w-5 h-5" />
      </button>
    </template>
  </div>
</template>