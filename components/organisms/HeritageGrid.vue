<script setup lang="ts">
import type { Destination } from '~~/data/destinations'

defineProps<{
  destinations: Destination[]
}>()
</script>

<template>
  <div class="heritage-grid-container">
    <div class="heritage-grid">
      <HeritageCard
        v-for="destination in destinations"
        :key="destination.slug"
        :title="destination.title"
        :slug="destination.slug"
        :location="destination.location"
        :description="destination.description"
        :image="destination.image"
        :image-alt="destination.imageAlt"
      />
    </div>
  </div>
</template>

<style scoped>
.heritage-grid-container {
  container-type: inline-size;
  width: 100%;
}

.heritage-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: var(--space-3);
  align-items: stretch;
}

@container (min-width: 38rem) {
  .heritage-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@container (min-width: 58rem) {
  .heritage-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
</style>
