<template>
  <div>
    <button @click="$emit('back')">← Volver</button>
    <h2>Vista en Vivo - {{ camera.name }}</h2>

    <video
      :src="camera.url"
      controls
      autoplay
      style="width:100%; max-width:800px; border:1px solid #ddd;"
    ></video>
  </div>
</template>

<script>
export default {
  props: { camera: Object }
}
</script>
