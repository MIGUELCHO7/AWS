<template>
  <div>
    <button @click="$emit('back')">← Volver</button>
    <h2>📽 GRABAR DESDE MI DISPOSITIVO</h2>

    <div style="margin:10px 0;">
      <label>Aula / Ubicación / Instructor </label>
      <input type="text" v-model="aula" placeholder="Ej: Laboratorio,sede,Nombre" />
    </div>

    <video ref="preview" autoplay muted style="width:100%; max-width:700px; border:1px solid #ccc;"></video>

    <div style="margin-top:10px;">
      <button @click="iniciarGrabacion" v-if="!grabando">📽 Iniciar grabación</button>
      <button @click="detenerGrabacion" v-if="grabando">⏹︎ Detener</button>
    </div>

    <div v-if="grabaciones.length > 0" style="margin-top:20px;">
      <h3>Grabaciones guardadas</h3>
      <div style="display:flex; flex-wrap:wrap; gap:12px;">
        <div
          v-for="(item, i) in grabaciones"
          :key="i"
          style="border:1px solid #ccc; border-radius:8px; padding:10px; width:250px;"
        >
          <h4>{{ item.aula }}</h4>
          <video :src="item.url" controls style="width:100%; border:1px solid #ddd;"></video>
          <p>Duración: {{ item.duracion }} segundos</p>
          <button @click="eliminarGrabacion(i)">🗑️ Eliminar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      aula: '',
      grabando: false,
      grabaciones: [],
      mediaRecorder: null,
      chunks: [],
      startTime: 0
    }
  },
  mounted() {
    this.cargarGrabaciones()
  },
  methods: {
    async iniciarGrabacion() {
      try {
        const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true })
        this.$refs.preview.srcObject = stream
        this.mediaRecorder = new MediaRecorder(stream)
        this.chunks = []
        this.startTime = Date.now()

        this.mediaRecorder.ondataavailable = (e) => this.chunks.push(e.data)
        this.mediaRecorder.onstop = this.guardarGrabacion

        this.mediaRecorder.start()
        this.grabando = true
      } catch (e) {
        alert('Error al acceder a la cámara o micrófono: ' + e.message)
      }
    },
    detenerGrabacion() {
      if (this.mediaRecorder && this.grabando) {
        this.mediaRecorder.stop()
        this.grabando = false

        const tracks = this.$refs.preview.srcObject?.getTracks()
        tracks?.forEach(track => track.stop())
      }
    },
    guardarGrabacion() {
      const blob = new Blob(this.chunks, { type: 'video/webm' })
      const url = URL.createObjectURL(blob)
      const duracion = ((Date.now() - this.startTime) / 1000).toFixed(1)

      this.grabaciones.push({
        aula: this.aula || 'Sin especificar',
        url,
        duracion
      })

      localStorage.setItem('vigilia_grabaciones', JSON.stringify(this.grabaciones))
      this.aula = ''

      // actualizar la lista de cámaras automáticamente
      window.dispatchEvent(new Event('storage'))
    },
    cargarGrabaciones() {
      const data = localStorage.getItem('vigilia_grabaciones')
      this.grabaciones = data ? JSON.parse(data) : []
    },
    eliminarGrabacion(i) {
      if (confirm('¿Eliminar esta grabación?')) {
        this.grabaciones.splice(i, 1)
        localStorage.setItem('vigilia_grabaciones', JSON.stringify(this.grabaciones))
        window.dispatchEvent(new Event('storage'))
      }
    }
  }
}
</script>
