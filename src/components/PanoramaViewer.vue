<template>
  <div ref="containerRef" class="panorama-container">
    <button type="button" class="btn-back" @click="emit('back')">← 返回选择</button>
    <div v-if="loading" class="loading">加载中...</div>

    <!-- 加载模型模式下：点击模型部件，显示点中了什么 -->
    <div v-if="hitInfo" class="hit-popup" @mousedown.stop>
      <button type="button" class="hit-close" @click.stop="hitInfo = null">关闭</button>
      <div class="hit-title">已点击</div>
      <div class="hit-row">
        <span class="hit-label">部件：</span>
        <span class="hit-value">{{ hitInfo.name }}</span>
      </div>
      <div class="hit-row">
        <span class="hit-label">点位：</span>
        <span class="hit-value">
          x={{ hitInfo.point.x.toFixed(2) }}, y={{ hitInfo.point.y.toFixed(2) }}, z={{ hitInfo.point.z.toFixed(2) }}
        </span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js'

const props = defineProps({
  /** true：全景 + 加载 glb；false：仅全景图 */
  withModel: { type: Boolean, default: false }
})

const emit = defineEmits(['back'])

const containerRef = ref(null)
const loading = ref(true)
const hitInfo = ref(null)

let scene, camera, renderer, sphere, recliner, isDragging = false
let previousMousePosition = { x: 0, y: 0 }
let movedSinceDown = false
let downClient = { x: 0, y: 0 }
let lon = 0, lat = 0
let phi = 0, theta = 0
let mixer = null
let clock = new THREE.Clock()
const massageSpeed = 1.0 // 可在这里调速：1.0=原速度，>1 更快，<1 更慢
// 模型模式下：鼠标拖动做“环绕视角”，相机始终围绕这个目标点
let orbitTarget = new THREE.Vector3(0, 0, 0)
let orbitRadius = 5
const raycaster = new THREE.Raycaster()
const mouseNdc = new THREE.Vector2()

onMounted(() => {
  init()
  animate()
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  if (renderer) {
    renderer.dispose()
  }
})

function init() {
  const container = containerRef.value
  const width = container.clientWidth
  const height = container.clientHeight

  // 创建场景
  scene = new THREE.Scene()

  // 创建相机（使用透视相机）
  camera = new THREE.PerspectiveCamera(75, width / height, 0.1, 1000)
  camera.position.set(0, 0, 0)

  // 创建渲染器
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(width, height)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.0
  renderer.physicallyCorrectLights = true
  container.appendChild(renderer.domElement)

  // 仅加载模型时需要灯光（全景球体用 MeshBasicMaterial，不依赖光照）
  if (props.withModel) {
    scene.add(new THREE.AmbientLight(0xffffff, 0.8))
    const dirLight = new THREE.DirectionalLight(0xffffff, 1.2)
    dirLight.position.set(3, 5, 2)
    scene.add(dirLight)
  }

  if (!props.withModel) {
    // 仅「展示图片」：全景球 + test.jpg
    const geometry = new THREE.SphereGeometry(500, 60, 40)
    geometry.scale(-1, 1, 1)

    const textureLoader = new THREE.TextureLoader()
    textureLoader.load(
      '/img/test.jpg',
      (texture) => {
        texture.mapping = THREE.EquirectangularReflectionMapping
        const material = new THREE.MeshBasicMaterial({ map: texture })
        sphere = new THREE.Mesh(geometry, material)
        scene.add(sphere)
        loading.value = false
      },
      undefined,
      (error) => {
        console.error('加载纹理失败:', error)
        loading.value = false
      }
    )
  } else {
    // 「加载模型」：不要全景图，用纯色背景，只突出 glb（避免和「展示图片」是同一张图）
    scene.background = new THREE.Color(0x1e293b)

    // 关键：给 PBR 材质一个环境光照（否则会显得发灰/没质感）
    const pmrem = new THREE.PMREMGenerator(renderer)
    scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture

    const gltfLoader = new GLTFLoader()
    gltfLoader.load(
      '/img/Recliner.glb',
      (gltf) => {
        recliner = gltf.scene
        // 放置模型：避免固定在 x=3 这种“凑到镜头前”的偏置
        recliner.position.set(0.0, -1.2, 0.0)
        recliner.rotation.set(0, -Math.PI / 2, 0)
        recliner.scale.setScalar(1.0)

        // 计算包围盒中心和尺寸，用于设置相机环绕轴/距离
        const box = new THREE.Box3().setFromObject(recliner)
        box.getCenter(orbitTarget)
        const size = box.getSize(new THREE.Vector3())
        orbitRadius = Math.max(size.length() * 0.9, 2.5)
        orbitRadius = Math.min(orbitRadius, 50)

        // 如果 glb 自带动画（例如按摩/旋转），用 AnimationMixer 播放出来
        // 注意：Three.js 不会自动播放 gltf.animations
        if (gltf.animations && gltf.animations.length > 0) {
          mixer = new THREE.AnimationMixer(gltf.scene)

          // 优先播放包含“massage/按摩/rotate/旋转”等关键词的 clip；否则就播放全部或第一个
          const keywords = ['massage', '按', 'rotate', 'rot', 'spin', 'turn', 'recliner']
          const preferred = gltf.animations.filter((clip) => {
            const name = (clip.name || '').toLowerCase()
            return keywords.some((k) => name.includes(k))
          })
          const clipsToPlay = preferred.length > 0 ? preferred : gltf.animations

          for (const clip of clipsToPlay) {
            const action = mixer.clipAction(clip)
            action.reset()
            action.setLoop(THREE.LoopRepeat, Infinity)
            action.clampWhenFinished = false
            action.timeScale = massageSpeed
            action.play()
          }
        } else {
          mixer = null
        }

        recliner.traverse((obj) => {
          if (obj.isMesh) {
            obj.castShadow = true
            obj.receiveShadow = true
          }
        })
        scene.add(recliner)
        loading.value = false
      },
      undefined,
      (error) => {
        console.error('加载模型失败:', error)
        loading.value = false
      }
    )
  }

  // 鼠标事件
  container.addEventListener('mousedown', onMouseDown)
  container.addEventListener('mousemove', onMouseMove)
  container.addEventListener('mouseup', onMouseUp)
  container.addEventListener('wheel', onWheel)

  // 触摸事件（移动端支持）
  container.addEventListener('touchstart', onTouchStart)
  container.addEventListener('touchmove', onTouchMove)
  container.addEventListener('touchend', onTouchEnd)
}

function onMouseDown(event) {
  isDragging = true
  movedSinceDown = false
  downClient = { x: event.clientX, y: event.clientY }
  previousMousePosition = {
    x: event.clientX,
    y: event.clientY
  }
  containerRef.value.style.cursor = 'grabbing'
}

function onMouseMove(event) {
  if (!isDragging) return

  const deltaX = event.clientX - previousMousePosition.x
  const deltaY = event.clientY - previousMousePosition.y

  lon += deltaX * 0.1
  lat -= deltaY * 0.1

  // 限制垂直旋转角度
  lat = Math.max(-85, Math.min(85, lat))

  // 如果鼠标移动距离超过阈值，则认为是拖拽，不当作点击
  const totalDx = event.clientX - downClient.x
  const totalDy = event.clientY - downClient.y
  if (Math.hypot(totalDx, totalDy) > 4) movedSinceDown = true

  previousMousePosition = {
    x: event.clientX,
    y: event.clientY
  }
}

function onMouseUp(event) {
  isDragging = false
  containerRef.value.style.cursor = 'grab'

  if (!props.withModel) return
  if (movedSinceDown) return
  if (!recliner) return

  pickReclinerAt(event.clientX, event.clientY)
}

function onWheel(event) {
  event.preventDefault()
  camera.fov += event.deltaY * 0.05
  camera.fov = Math.max(30, Math.min(120, camera.fov))
  camera.updateProjectionMatrix()
}

// 触摸事件处理
let touchStart = null

function onTouchStart(event) {
  if (event.touches.length === 1) {
    touchStart = {
      x: event.touches[0].clientX,
      y: event.touches[0].clientY
    }
    isDragging = true
  }
}

function onTouchMove(event) {
  if (!isDragging || !touchStart || event.touches.length !== 1) return

  event.preventDefault()
  const deltaX = event.touches[0].clientX - touchStart.x
  const deltaY = event.touches[0].clientY - touchStart.y

  lon += deltaX * 0.1
  lat -= deltaY * 0.1

  lat = Math.max(-85, Math.min(85, lat))

  touchStart = {
    x: event.touches[0].clientX,
    y: event.touches[0].clientY
  }
}

function onTouchEnd() {
  isDragging = false
  touchStart = null
}

function updateCamera() {
  // 将经纬度转换为球面坐标
  phi = THREE.MathUtils.degToRad(90 - lat)
  theta = THREE.MathUtils.degToRad(lon)

  // 计算相机位置（在球心，朝向球面）
  const x = Math.sin(phi) * Math.cos(theta)
  const y = Math.cos(phi)
  const z = Math.sin(phi) * Math.sin(theta)

  if (props.withModel) {
    // 环绕视角：相机位置 = 目标点 + 球面偏移 * 半径
    const offset = new THREE.Vector3(x, y, z).multiplyScalar(orbitRadius)
    camera.position.copy(orbitTarget).add(offset)
    camera.lookAt(orbitTarget)
  } else {
    // 全景模式：相机在球心，只改变看向方向
    camera.position.set(0, 0, 0)
    camera.lookAt(x, y, z)
  }
}

function pickReclinerAt(clientX, clientY) {
  const container = containerRef.value
  if (!container || !camera) return

  const rect = container.getBoundingClientRect()
  const x = ((clientX - rect.left) / rect.width) * 2 - 1
  const y = -((clientY - rect.top) / rect.height) * 2 + 1
  mouseNdc.set(x, y)

  raycaster.setFromCamera(mouseNdc, camera)

  const hits = raycaster.intersectObject(recliner, true)
  if (!hits.length) {
    hitInfo.value = null
    return
  }

  const hit = hits[0]
  const obj = hit.object
  const name = obj.name || obj.parent?.name || obj.uuid

  hitInfo.value = {
    name,
    point: hit.point.clone()
  }
}

function animate() {
  requestAnimationFrame(animate)
  updateCamera()
  if (mixer) mixer.update(clock.getDelta())
  renderer.render(scene, camera)
}

function handleResize() {
  if (!containerRef.value || !camera || !renderer) return
  
  const width = containerRef.value.clientWidth
  const height = containerRef.value.clientHeight

  camera.aspect = width / height
  camera.updateProjectionMatrix()
  renderer.setSize(width, height)
}
</script>

<style scoped>
.panorama-container {
  width: 100%;
  height: 100%;
  position: relative;
  cursor: grab;
  overflow: hidden;
}

.btn-back {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 20;
  padding: 8px 14px;
  font-size: 14px;
  color: #e2e8f0;
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(148, 163, 184, 0.35);
  border-radius: 8px;
  cursor: pointer;
  backdrop-filter: blur(8px);
}

.btn-back:hover {
  background: rgba(30, 41, 59, 0.9);
  border-color: rgba(56, 189, 248, 0.45);
}

.panorama-container:active {
  cursor: grabbing;
}

.loading {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: white;
  font-size: 18px;
  z-index: 10;
  background: rgba(0, 0, 0, 0.5);
  padding: 10px 20px;
  border-radius: 5px;
}

.panorama-container canvas {
  display: block;
  width: 100%;
  height: 100%;
}

.hit-popup {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 30;
  min-width: 260px;
  max-width: 360px;
  color: #e2e8f0;
  background: rgba(15, 23, 42, 0.78);
  border: 1px solid rgba(148, 163, 184, 0.35);
  border-radius: 10px;
  padding: 12px 12px 10px;
  backdrop-filter: blur(8px);
}

.hit-close {
  float: right;
  margin-top: -2px;
  margin-right: -2px;
  padding: 6px 10px;
  font-size: 12px;
  color: #e2e8f0;
  background: rgba(30, 41, 59, 0.75);
  border: 1px solid rgba(148, 163, 184, 0.25);
  border-radius: 8px;
  cursor: pointer;
}

.hit-close:hover {
  background: rgba(30, 41, 59, 0.95);
  border-color: rgba(56, 189, 248, 0.35);
}

.hit-title {
  font-size: 14px;
  font-weight: 700;
  margin-bottom: 8px;
}

.hit-row {
  font-size: 12.5px;
  line-height: 1.5;
  margin-top: 6px;
  word-break: break-word;
}

.hit-label {
  color: #94a3b8;
}

.hit-value {
  color: #e2e8f0;
}
</style>

