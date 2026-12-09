<template lang="pug">
section#delete-section.character-sheet-section
  h2.section-title {{ $t('characterSheet.section.delete') }}
  h2.py-3.mx-5 {{ $t('character.delete.warning') }}
  .d-flex.flex-col
    input.input-h3.mx-5.mb-2(v-model='nameInput')
    button.btn.mx-5.text-center.h3(@click='$emit("confirm-delete")' :disabled='nameInput.trim() !== characterName') {{ $t('character.delete.confirm') }}
</template>

<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits(['confirm-delete'])
const props = defineProps<{ characterName: string }>()

const nameInput = ref('')
</script>
