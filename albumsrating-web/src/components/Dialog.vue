<script setup lang="ts">
const props = defineProps({
  isOpen: {
    type: Boolean,
    required: true,
  },
  title: {
    type: String, 
    required: true,
  },
  subtitle: {
    type: String, 
    required: true,
  },
  isDestructive: {
    type: Boolean,
    required: true,
  },
})

const emit = defineEmits<{
  cancel: []
  action: []
}>()
</script>

<template>
  <Teleport to="body">
    <div
      v-if="isOpen"
      class="fixed inset-0 z-50 flex items-center justify-center p-6 bg-scrim backdrop-blur-xs"
      @click.self="emit('cancel')"
    >
      <div
        role="dialog"
        aria-modal="true"
        aria-labelledby="dialog-title"
        aria-describedby="dialog-subtitle"
        class="flex flex-col w-full max-w-130 p-6 gap-4 rounded-large bg-surface-container-low shadow-xl"
      >
        <div class="flex flex-col gap-2">
          <h2 id="dialog-title" class="title-large text-on-surface">{{ title }}</h2>
          <p id="dialog-subtitle" class="body-medium text-on-surface-variant">{{ subtitle }}</p>
        </div>

        <div class="flex justify-end gap-2">
          <button
            type="button"
            @click="emit('cancel')"
            class="px-4 py-2 rounded-full border border-outline-variant label-medium text-on-surface-variant hover:border-error hover:text-error cursor-pointer transition-colors"
          >
            Annuler
          </button>
          <button
            type="button"
            @click="emit('action')"
            :class="[
              'px-5 py-2 rounded-full label-medium cursor-pointer transition-colors',
              isDestructive
                ? 'bg-error text-on-error hover:bg-error/90'
                : 'bg-primary text-on-primary hover:bg-primary/90',
            ]"
          >
            Confirmer
          </button>
        </div>
      </div>
    </div>
  </Teleport>
</template>
