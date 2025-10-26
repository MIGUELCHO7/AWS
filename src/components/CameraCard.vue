<template>
  <div style="border:1px solid #ccc; border-radius:8px; padding:10px; width:250px;">
    <h3>{{ camera.name }}</h3>
    <div style="height:150px; background:#000; color:white; display:flex; justify-content:center; align-items:center;">
      <span>Vista previa</span>
    </div>
    <div style="margin-top:8px; display:flex; gap:8px;">
      <button @click="$emit('viewLive')">Ver en vivo</button>
      <button @click="$emit('viewPlayback')">Repeticion Fecha-hora</button>
    </div>
  </div>
</template>

<script>
export default {
  props: { camera: Object }
}
</script>
