<template>
  <div class="plane-card">
    <p><strong>Modello:</strong> {{ plane.modello }}</p>
    <p><strong>Compagnia:</strong> {{ plane.compagnia }}</p>
    <p><strong>Anno:</strong> {{ plane.anno }}</p>
    <p><strong>Tipo:</strong> {{ plane.tipo }}</p>

    <button @click="rimuovi">Elimina</button>
  </div>
</template>

<script setup>
const props = defineProps({
  plane: Object
})

const emit = defineEmits(['remove'])

function rimuovi() {
  emit('remove', props.plane.modello)
}
</script>

<style scoped>
.plane-card {
  border: 1px solid #ccc;
  border-radius: 6px;
  background: #f9f9f9;
  padding: 8px;
  margin: 8px 0;
}
button {
  background: #d9534f;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
}
button:hover {
  background: #c9302c;
}
</style>
