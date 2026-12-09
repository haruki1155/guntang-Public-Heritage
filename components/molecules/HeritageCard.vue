<script setup lang="ts">
defineProps<{
  title: string
  slug: string
  location: string
  description: string
  image: string
  imageAlt: string
}>()
</script>

<template>
  <article class="heritage-card surface-card">
    <div class="heritage-card__image">
      <BaseImage :src="image" :alt="imageAlt" />
    </div>

    <div class="heritage-card__content">
      <div class="heritage-card__location">
        <BaseIcon>
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path
              d="M12 21s6-5.373 6-11a6 6 0 1 0-12 0c0 5.627 6 11 6 11Z"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="1.75"
            />
            <circle cx="12" cy="10" r="2.25" fill="currentColor" />
          </svg>
        </BaseIcon>
        <span>{{ location }}</span>
      </div>

      <h3 class="heritage-card__title">
        <NuxtLink :to="`/destinations/${slug}`">{{ title }}</NuxtLink>
      </h3>

      <BaseTypography class="heritage-card__description" tone="muted">
        {{ description }}
      </BaseTypography>

      <div class="heritage-card__footer">
        <NuxtLink class="heritage-card__link" :to="`/destinations/${slug}`">
          <span>View destination details</span>
          <span class="heritage-card__arrow" aria-hidden="true">→</span>
        </NuxtLink>
      </div>
    </div>
  </article>
</template>

<style scoped>
.heritage-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    border-color 0.2s ease;
}

.heritage-card:hover {
  transform: translateY(-4px);
  border-color: rgba(23, 107, 85, 0.28);
  box-shadow: 0 16px 36px rgba(23, 107, 85, 0.14);
}

.heritage-card__image {
  width: 100%;
  aspect-ratio: 16 / 10;
  flex-shrink: 0;
  overflow: hidden;
  background: var(--color-surface);
}

.heritage-card__image :deep(.base-image) {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.35s ease;
}

.heritage-card:hover .heritage-card__image :deep(.base-image) {
  transform: scale(1.04);
}

.heritage-card__content {
  display: flex;
  flex-direction: column;
  flex: 1 1 auto;
  padding: 1.25rem var(--space-3) 0.875rem;
}

.heritage-card__location {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  margin: 0 0 0.5rem;
  color: var(--color-primary);
  font-size: 0.875rem;
  font-weight: 700;
  line-height: 1.25;
}

.heritage-card__title {
  margin: 0 0 0.625rem;
  font-size: 1.2rem;
  line-height: 1.3;
  letter-spacing: -0.01em;
}

.heritage-card__title a {
  color: inherit;
  text-decoration: none;
}

.heritage-card__title a:hover,
.heritage-card__title a:focus-visible,
.heritage-card__link:hover,
.heritage-card__link:focus-visible {
  color: var(--color-primary-dark);
  text-decoration: underline;
}

.heritage-card__content .heritage-card__description {
  margin: 0 0 1.25rem;
  font-size: 0.95rem;
  line-height: 1.55;
}

.heritage-card__footer {
  margin-top: auto;
  padding-top: 0.5rem;
  border-top: 1px solid var(--color-border);
}

.heritage-card__link {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  min-height: 44px;
  padding-block: 0.5rem;
  color: var(--color-primary);
  font-size: 0.95rem;
  font-weight: 700;
  line-height: 1.25;
  text-decoration: none;
}

.heritage-card__arrow {
  display: inline-block;
  transition: transform 0.2s ease;
}

.heritage-card__link:hover .heritage-card__arrow,
.heritage-card__link:focus-visible .heritage-card__arrow {
  transform: translateX(3px);
}

@media (prefers-reduced-motion: reduce) {
  .heritage-card,
  .heritage-card__image :deep(.base-image),
  .heritage-card__arrow {
    transition: none;
  }

  .heritage-card:hover,
  .heritage-card:hover .heritage-card__image :deep(.base-image),
  .heritage-card__link:hover .heritage-card__arrow,
  .heritage-card__link:focus-visible .heritage-card__arrow {
    transform: none;
  }
}
</style>
