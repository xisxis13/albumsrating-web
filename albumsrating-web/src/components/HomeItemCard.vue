<script setup lang="ts">
import { computed, type PropType } from 'vue'
import { EighthNotes, Star } from '@lucide/vue'
import type { Artist } from '@/types/album'

interface Album {
  spotifyId: string
  title: string
  coverUrl?: string | null
  releaseYear: number
  artists: Artist[]
}

const props = defineProps({
  to: {
    type: String,
    required: true,
  },
  album: {
    type: Object as PropType<Album>,
    required: true,
  },
  averageRating: {
    type: Number,
    default: null,
  },
  ratedTracks: {
    type: Number,
    required: true,
  },
  totalTracks: {
    type: Number,
    required: true,
  },
})

const ratingProgress = computed(() => {
  if (!props.totalTracks) return 0
  return Math.round((props.ratedTracks / props.totalTracks) * 100)
})

const ratedTrackCount = computed(() =>
  Math.min(Math.max(props.ratedTracks, 0), Math.max(props.totalTracks, 0)),
)

const unratedTrackCount = computed(() =>
  Math.max(props.totalTracks - ratedTrackCount.value, 0),
)

const progressBarColumns = computed(() =>
  props.totalTracks > 0
    ? `${ratedTrackCount.value}fr ${unratedTrackCount.value}fr`
    : '0fr 1fr',
)
</script>

<template>
  <div class="flex flex-col w-52 min-w-52 shrink-0 p-4 gap-3 rounded-large bg-surface-container sm:bg-surface-container-low">
    <RouterLink
      :to="{ name: 'album', params: { spotifyId: album.spotifyId } }"
      class="flex flex-col flex-1 gap-2 rounded-medium cursor-pointer"
    >
      <div class="aspect-square w-full rounded-medium overflow-hidden">
        <img 
          v-if="album.coverUrl"
          :src="album.coverUrl" 
          :alt="`Cover de ${album.title}`"
          class="aspect-square w-full object-cover"
        >
  
        <div v-else class="flex items-center justify-center aspect-square w-full bg-surface-container-high">
          <EighthNotes class="w-10 h-10 text-on-surface-variant" />
        </div>
      </div>

      <div class="flex flex-col flex-1">
        <span class="title-medium text-on-surface truncate">{{ album.title }}</span>
        <span class="body-medium text-on-surface-variant truncate">
          {{ album.artists.map((artist) => artist.name).join(', ') }}
        </span>
        <span class="body-small text-outline truncate">{{ album.releaseYear }}</span>
      </div>

      <div class="flex flex-col gap-1.5">
        <div class="flex items-center justify-between">
          <div
            class="flex items-center justify-center w-fit mt-1 gap-1 text-primary"
          >
            <Star class="w-3.5 h-3.5 fill-current" />

            <span
              v-if="averageRating"
              class="label-large"
            >
              {{ averageRating.toFixed(1) }}
            </span>

            <span
              v-else
              class="label-large"
            >
              /
            </span>
          </div>

          <span class="label-medium text-on-surface-variant">{{ ratedTracks }} / {{ totalTracks }} titres ({{ ratingProgress }}%)</span>
        </div>

        <div
          class="grid h-2 w-full gap-1"
          :style="{ gridTemplateColumns: progressBarColumns }"
          role="progressbar"
          aria-label="Progression des titres notés"
          :aria-valuemin="0"
          :aria-valuemax="Math.max(totalTracks, 1)"
          :aria-valuenow="ratedTrackCount"
        >
          <div class="min-w-0 rounded-full bg-primary transition-[grid-template-columns] duration-500" />
          <div class="min-w-0 rounded-full bg-secondary-container" />
        </div>
      </div>
    </RouterLink>
  </div>
</template>