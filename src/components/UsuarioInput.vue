<template>
  <label>
    Nombre de usuario:
    <input
      :value="modelValue"
      @input="$emit('update:modelValue', $event.target.value)"
      placeholder="ingrese el nombre de usuario..."
    />
  </label>
</template>

<script setup>
defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})
defineEmits(['update:modelValue'])
</script>

<style scoped>
input {
  padding: 8px 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  margin-left: 8px;
  min-width: 260px;
}
</style>