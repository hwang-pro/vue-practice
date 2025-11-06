<!-- ChildComponent.vue -->
<template>
  <div>
    <p>{{ message }}</p>
    <button @click="handleClick">Send Event</button>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  message: string;
}>();

const emit = defineEmits<{
  (e: 'custom-event', payload: string): void;
}>();

const handleClick = () => {
  emit('custom-event', 'Hello from child');
};
</script>
