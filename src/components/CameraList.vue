<template>
  <div>
    <h2>LISTA DE CÁMARAS</h2>

    <div style="display:flex; flex-wrap:wrap; gap:12px;">
      <!-- Cámaras fijas -->
      <CameraCard
        v-for="camera in cameras"
        :key="camera.id"
        :camera="camera"
        @viewLive="$emit('openLive', camera)"
        @viewPlayback="$emit('openPlayback', camera)"
      />

      <!-- Grabaciones locales -->
      <div
        v-for="(grab, index) in grabaciones"
        :key="'grab-' + index"
        style="border:1px solid #ccc; border-radius:8px; padding:10px; width:250px;"
      >
        <h3>{{ grab.aula }}</h3>
        <video :src="grab.url" controls style="width:100%; border:1px solid #ddd;"></video>
        <p>Duración: {{ grab.duracion }} s</p>
        <button @click="eliminarGrabacion(index)">🗑️ Eliminar</button>
      </div>
    </div>
  </div>
</template>

<script>
import CameraCard from './CameraCard.vue';

export default {
  components: { CameraCard },
  data() {
    return {
      cameras: [
        { id: 1, name: 'Entrada Principal', url: 'https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8' },
        { id: 2, name: 'Estacionamiento', url: 'https://test-streams.mux.dev/pts_shift/master.m3u8' }
      ],
      grabaciones: []
    }
  },
  mounted() {
    this.cargarGrabaciones()
    // Escuchar cambios desde otros componentes
    window.addEventListener('storage', this.cargarGrabaciones)
  },
  beforeUnmount() {
    window.removeEventListener('storage', this.cargarGrabaciones)
  },
  methods: {
    cargarGrabaciones() {
      const data = localStorage.getItem('vigilia_grabaciones')
      this.grabaciones = data ? JSON.parse(data) : []
    },
    eliminarGrabacion(index) {
      if (confirm('¿Seguro que deseas eliminar esta grabación?')) {
        this.grabaciones.splice(index, 1)
        localStorage.setItem('vigilia_grabaciones', JSON.stringify(this.grabaciones))
        alert('Grabación eliminada.')
      }
    }
  }
}
</script>
