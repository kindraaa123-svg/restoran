<script setup>
import { cn } from '@/lib/utils'

defineProps({
  class: String,
})
</script>

<template>
  <div :class="cn('rounded-lg border-2 border-[#5BA3C3] bg-white text-foreground shadow-[0_1px_3px_rgba(0,0,0,0.08)] transition-all hover:border-primary hover:shadow-[0_4px_12px_rgba(22,101,143,0.15)]', $props.class)">
    <div v-if="$slots.header" :class="cn('flex flex-col space-y-1.5 p-4', $props.classHeader)">
      <slot name="header" />
    </div>
    <div :class="cn('p-4 pt-0', $props.classContent)">
      <slot />
    </div>
    <div v-if="$slots.footer" :class="cn('flex items-center p-4 pt-0', $props.classFooter)">
      <slot name="footer" />
    </div>
  </div>
</template>
