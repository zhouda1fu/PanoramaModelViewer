<template>
  <div id="app">
    <!-- 入口：选择模式 -->
    <div v-if="mode === null" class="entry">
      <h1 class="entry-title">360° 全景</h1>
      <p class="entry-desc">请选择进入方式</p>
      <div class="entry-cards">
        <button type="button" class="entry-card" @click="mode = 'image'">
          <span class="card-icon">🖼</span>
          <span class="card-name">展示图片</span>
          <span class="card-hint">仅全景图浏览，不加载 3D 模型</span>
        </button>
        <button type="button" class="entry-card entry-card--primary" @click="mode = 'model'">
          <span class="card-icon">🪑</span>
          <span class="card-name">加载模型</span>
          <span class="card-hint">仅 3D 模型（纯色背景，不加载全景图）</span>
        </button>
      </div>
    </div>

    <!-- 全景查看器：用 key 强制切换模式时重建场景 -->
    <PanoramaViewer
      v-else
      :key="mode"
      :with-model="mode === 'model'"
      @back="mode = null"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import PanoramaViewer from './components/PanoramaViewer.vue'

/** null = 入口；'image' = 仅图；'model' = 图+模型 */
const mode = ref(null)
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.entry {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  padding: 2rem;
  background: linear-gradient(145deg, #0f172a 0%, #1e293b 45%, #0c4a6e 100%);
  color: #e2e8f0;
}

.entry-title {
  font-size: clamp(1.5rem, 4vw, 2rem);
  font-weight: 700;
  letter-spacing: 0.05em;
}

.entry-desc {
  font-size: 0.95rem;
  color: #94a3b8;
}

.entry-cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1.25rem;
  justify-content: center;
  max-width: 42rem;
}

.entry-card {
  flex: 1 1 240px;
  max-width: 320px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.5rem;
  padding: 1.5rem 1.25rem;
  border: 1px solid rgba(148, 163, 184, 0.25);
  border-radius: 12px;
  background: rgba(15, 23, 42, 0.6);
  color: inherit;
  cursor: pointer;
  text-align: left;
  transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
}

.entry-card:hover {
  transform: translateY(-2px);
  border-color: rgba(56, 189, 248, 0.5);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
}

.entry-card--primary {
  border-color: rgba(56, 189, 248, 0.4);
  background: rgba(8, 47, 73, 0.45);
}

.card-icon {
  font-size: 1.75rem;
}

.card-name {
  font-size: 1.1rem;
  font-weight: 600;
}

.card-hint {
  font-size: 0.8rem;
  color: #94a3b8;
  line-height: 1.4;
}
</style>
