<script setup lang="ts">
import { computed, type PropType } from 'vue'
import { EighthNotes, Star, StarCheck } from '@lucide/vue'
import type { CollectionAlbum } from '@/types/collection'

const props = defineProps({
  to: {
    type: String,
    required: true,
  },
  album: {
    type: Object as PropType<CollectionAlbum>,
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

const emit = defineEmits(['remove'])

const ratingProgress = computed(() => {
  if (!props.totalTracks) return 0
  return Math.round((props.ratedTracks / props.totalTracks) * 100)
})

const circleRadius = 14
const circleCircumference = 2 * Math.PI * circleRadius

const strokeDashoffset = computed(() => {
  return circleCircumference - (ratingProgress.value / 100) * circleCircumference
})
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
        <span class="title-medium text-on-surface truncate">{{ album.title }}</span>
        <span class="body-medium text-on-surface-variant truncate">{{ album.artists.map((a) => a.name).join(', ') }}</span>
        <span class="body-small text-outline truncate">{{ album.releaseYear }}</span>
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
      </div>

      <div
        v-if="ratingProgress === 100"
        class="flex self-center shrink-0 items-center justify-center aspect-square w-10 rounded-full text-on-primary-container bg-primary-container"
      >
        <StarCheck class="w-5 h-5" />
      </div>
  
      <div
        v-else
        class="flex flex-col items-center justify-center gap-1 shrink-0 text-on-primary-container"
      >
        <svg class="w-10 h-10 -rotate-90 shrink-0" viewBox="0 0 36 36">
          <circle
            cx="18"
            cy="18"
            :r="circleRadius"
            fill="none"
            class="stroke-secondary-container"
            stroke-width="4"
          />
          <circle
            cx="18"
            cy="18"
            :r="circleRadius"
            fill="none"
            class="stroke-primary transition-all duration-500 ease-out"
            stroke-width="4"
            stroke-linecap="round"
            :stroke-dasharray="circleCircumference"
            :stroke-dashoffset="strokeDashoffset"
          />
        </svg>
  
        <span class="flex items-center justify-center label-large">
          {{ ratingProgress }}%
        </span>
      </div>
    </RouterLink>


    <!-- <button
      @click="emit('remove')"
      class="flex items-center justify-center w-fit px-4 py-2 rounded-full border border-outline-variant label-small sm:label-medium whitespace-nowrap text-on-surface-variant cursor-pointer hover:border-error hover:text-error"
    >
      Retirer
    </button> -->
  </div>
</template>