<template>
  <div>
    <h2>Lista Aerei</h2>

    <p v-if="planes.length === 0">Nessun aereo presente.</p>

    <PlaneCard
      v-for="plane in planes"
      :key="plane.modello"
      :plane="plane"
      @remove="removePlane"
    />
  </div>
</template>

<script setup>
import PlaneCard from './PlaneCard.vue'

defineProps({
  planes: Array
})

const emit = defineEmits(['removePlane'])

function removePlane(nome) {
  emit('removePlane', nome)
}
</script>
