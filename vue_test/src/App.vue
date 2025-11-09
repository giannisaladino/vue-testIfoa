<template>
  <div>
    <h1>Catalogo Aerei</h1>
    <form @submit.prevent="aggiungiAereo">
      <input v-model="modello" placeholder="Modello" required />
      <input v-model="compagnia" placeholder="Compagnia" required />
      <input v-model.number="anno" type="number" placeholder="Anno" required />

      <select v-model="tipo" required>
        <option value="">Seleziona tipo</option>
        <option value="Passeggeri">Passeggeri</option>
        <option value="Cargo">Cargo</option>
        <option value="Militare">Militare</option>
        <option value="Privato">Privato</option>
      </select>

      <button type="submit">Aggiungi</button>
    </form>

    <p>Totale aerei: {{ planes.length }}</p>

    <div>
      <select v-model="filtroModello" @change="applicaFiltro">
        <option value="">Tutti i modelli</option>
        <option v-for="m in modelliDisponibili" :key="m" :value="m">{{ m }}</option>
      </select>

      <select v-model="filtroTipo" @change="applicaFiltro">
        <option value="">Tutti i tipi</option>
        <option value="Passeggeri">Passeggeri</option>
        <option value="Cargo">Cargo</option>
        <option value="Militare">Militare</option>
        <option value="Privato">Privato</option>
      </select>
    </div>

    <PlaneList :planes="aereiFiltrati" @removePlane="rimuoviAereo" />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import PlaneList from './PlaneList.vue'

const modello = ref('')
const compagnia = ref('')
const anno = ref(null)
const tipo = ref('')

const planes = ref([]) // lista completa
const aereiFiltrati = ref([]) // lista visibile

const filtroModello = ref('')
const filtroTipo = ref('')
const modelliDisponibili = ref([])

onMounted(() => {
  aereiFiltrati.value = [...planes.value]
})

function aggiungiAereo() {
  const nuovoAereo = {
    modello: modello.value,
    compagnia: compagnia.value,
    anno: anno.value || 0,
    tipo: tipo.value
  }

  planes.value.push(nuovoAereo)
  aereiFiltrati.value = [...planes.value]

  if (!modelliDisponibili.value.includes(nuovoAereo.modello)) {
    modelliDisponibili.value.push(nuovoAereo.modello)
  }

  modello.value = ''
  compagnia.value = ''
  anno.value = null
  tipo.value = ''
}

function rimuoviAereo(nome) {
  planes.value = planes.value.filter(p => p.modello !== nome)
  aereiFiltrati.value = [...planes.value]

  modelliDisponibili.value = [...new Set(planes.value.map(p => p.modello))]
}

function applicaFiltro() {
  aereiFiltrati.value = planes.value.filter(p => {
    const okModello = !filtroModello.value || p.modello === filtroModello.value
    const okTipo = !filtroTipo.value || p.tipo === filtroTipo.value
    return okModello && okTipo
  })
}
</script>

<style scoped>

form, div {
  margin: 1em 0;
}
select, input, button {
  margin: 0.3em;
}
</style>
