<template>
  <div>
    <button @click="$emit('back')">← Volver</button>
    <h2>Repetición {{ camera.name }}</h2>

    <label>Fecha:
      <input type="date" v-model="date" />
    </label>
    <label style="margin-left:8px;">Hora:
      <input type="time" v-model="time" />
    </label>
    <button @click="cargar">Cargar</button>

    <div v-if="playbackUrl" style="margin-top:10px;">
      <video controls style="width:100%; max-width:800px;" :src="playbackUrl"></video>
    </div>
  </div>
</template>

<script>
export default {
  props: { camera: Object },
  data() {
    return {
      date: '',
      time: '',
      playbackUrl: ''
    }
  },
  methods: {
    cargar() {
      this.playbackUrl = this.camera.url // Simulación
    }
  }
}
</script>
