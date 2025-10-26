<template>
  <div>
    <header style="padding:10px; border-bottom:1px solid #ccc;">
      <h1>VIGILIA — VIDEOVIGILANCIA EN LA NUBE</h1>
      <nav style="display:flex; gap:10px; margin-top:8px;">
        <button @click="currentView = 'list'">Cámaras</button>
        <button @click="currentView = 'recorder'">Grabar</button>
        <button @click="currentView = 'settings'">Configuración</button>
      </nav>
    </header>

    <main style="padding:16px;">
      <CameraList 
        v-if="currentView === 'list'" 
        @openLive="showLive"
        @openPlayback="showPlayback"
      />
      <LiveView 
        v-if="currentView === 'live'" 
        :camera="selectedCamera"
        @back="currentView = 'list'"
      />
      <Playback 
        v-if="currentView === 'playback'" 
        :camera="selectedCamera"
        @back="currentView = 'list'"
      />
      <Recorder 
        v-if="currentView === 'recorder'" 
        @back="currentView = 'list'"
      />
      <Settings 
        v-if="currentView === 'settings'" 
      />
    </main>
  </div>
</template>

<script>
import CameraList from './components/CameraList.vue'
import LiveView from './components/LiveView.vue'
import Playback from './components/Playback.vue'
import Recorder from './components/Recorder.vue'
import Settings from './components/Settings.vue'

export default {
  name: 'App',
  components: { CameraList, LiveView, Playback, Settings, Recorder },
  data() {
    return {
      currentView: 'list',
      selectedCamera: null
    }
  },
  methods: {
    showLive(camera) {
      this.selectedCamera = camera
      this.currentView = 'live'
    },
    showPlayback(camera) {
      this.selectedCamera = camera
      this.currentView = 'playback'
    }
  }
}
</script>

<style>
body {
  font-family: system-ui, Arial, sans-serif;
  margin: 0;
  background: #fafafa;
}
button {
  padding: 6px 10px;
  border: 1px solid #0a1ac9;
  border-radius: 6px;
  background: rgb(252, 251, 251);
  cursor: pointer;
}
button:hover {
  background: #19f4de;
}
</style>
