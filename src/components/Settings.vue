<template>
  <div>
    <h2>Configuración</h2>
    <p>Configuración básica del sistema Vigilia</p>
    <label>API Base:
      <input type="text" v-model="apiUrl" style="width:300px;" />
    </label>
    <button @click="guardar">Guardar</button>
  </div>
</template>

<script>
export default {
  data() {
    return { apiUrl: localStorage.getItem('vigilia_api') || '' }
  },
  methods: {
    guardar() {
      localStorage.setItem('vigilia_api', this.apiUrl)
      alert('Guardado correctamente')
    }
  }
}
</script>
