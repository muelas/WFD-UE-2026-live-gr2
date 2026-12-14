<script setup lang="ts">

</script>

<template>
  <div>
    <div class="card-header">
      <slot name="header">Überschrift!</slot>
    </div>

    <div class="card-body">
      <slot></slot>
    </div>

    <div class="card-footer">
      <slot name="footer">Fußzeile</slot>
    </div>
  </div>
</template>

<style scoped>
.card-header {
  padding: 1rem 1.25rem;
  font-size: 1.125rem;
  font-weight: 600;
  background-color: #f3f4f6;
  border-bottom: 1px solid #d1d5db;
}

.card-body {
  padding: 1.25rem;
  line-height: 1.5;
}

.card-footer {
  padding: 0.75rem 1.25rem;
  background-color: #f9fafb;
  border-top: 1px solid #d1d5db;
  color: #4b5563;
  font-size: 0.875rem;
}
</style>