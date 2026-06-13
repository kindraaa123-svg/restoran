<script setup>
import { cn } from '@/lib/utils'

defineProps({
  modelValue: [String, Number],
  type: {
    type: String,
    default: 'text',
  },
  placeholder: String,
  class: String,
})

defineEmits(['update:modelValue'])
</script>

<template>
  <input
    :type="type"
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
    :placeholder="placeholder"
    :class="cn(
      'flex h-[44px] w-full rounded-md border border-border bg-secondary px-[14px] py-[10px] text-sm transition-colors file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-[#999999] focus-visible:outline-none focus-visible:border-ring focus-visible:bg-white focus-visible:ring-3 focus-visible:ring-[#5BA3C3]/10 disabled:cursor-not-allowed disabled:opacity-50',
      $props.class
    )"
  />
</template>
