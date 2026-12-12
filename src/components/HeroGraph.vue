<template>
  <div ref="host" class="graph" aria-hidden="true"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'

const host = ref(null)
let cleanup = () => {}

// Nodos = servicios, aristas = conexiones, partículas = pedidos viajando entre ellos.
const NODE_COUNT = 64
const PACKET_COUNT = 16
const RADIUS = 1.7

function fibonacciSphere(n, r) {
  const pts = []
  const golden = Math.PI * (3 - Math.sqrt(5))
  for (let i = 0; i < n; i++) {
    const y = 1 - (i / (n - 1)) * 2
    const rad = Math.sqrt(1 - y * y)
    const t = golden * i
    const jitter = 0.82 + Math.random() * 0.3
    pts.push(new THREE.Vector3(Math.cos(t) * rad, y, Math.sin(t) * rad).multiplyScalar(r * jitter))
  }
  return pts
}

function buildEdges(nodes) {
  const edges = []
  const seen = new Set()
  const neighbors = nodes.map(() => [])
  nodes.forEach((a, i) => {
    const nearest = nodes
      .map((b, j) => ({ j, d: a.distanceToSquared(b) }))
      .filter((o) => o.j !== i)
      .sort((x, y) => x.d - y.d)
      .slice(0, 3)
    nearest.forEach(({ j }) => {
      const key = i < j ? `${i}-${j}` : `${j}-${i}`
      if (seen.has(key)) return
      seen.add(key)
      edges.push([i, j])
      neighbors[i].push(j)
      neighbors[j].push(i)
    })
  })
  return { edges, neighbors }
}

function readColors(el) {
  const cs = getComputedStyle(el)
  return {
    ink: new THREE.Color(cs.getPropertyValue('--ink').trim() || '#172033'),
    accent: new THREE.Color(cs.getPropertyValue('--accent').trim() || '#2c46b8'),
  }
}

onMounted(() => {
  const el = host.value
  let renderer
  try {
    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  } catch {
    return // sin WebGL: el hero queda solo con el texto
  }
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  el.appendChild(renderer.domElement)

  const scene = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(40, 1, 0.1, 50)
  camera.position.set(0, 0, 6.2)

  const group = new THREE.Group()
  group.rotation.set(0.35, 0, 0.12)
  scene.add(group)

  const nodes = fibonacciSphere(NODE_COUNT, RADIUS)
  const { edges, neighbors } = buildEdges(nodes)
  let colors = readColors(el)

  // Aristas
  const linePos = new Float32Array(edges.length * 6)
  edges.forEach(([a, b], k) => {
    nodes[a].toArray(linePos, k * 6)
    nodes[b].toArray(linePos, k * 6 + 3)
  })
  const lineGeo = new THREE.BufferGeometry()
  lineGeo.setAttribute('position', new THREE.BufferAttribute(linePos, 3))
  const lineMat = new THREE.LineBasicMaterial({ color: colors.ink, transparent: true, opacity: 0.22 })
  group.add(new THREE.LineSegments(lineGeo, lineMat))

  // Nodos: algunos "hubs" más grandes en color de acento
  const nodeGeo = new THREE.IcosahedronGeometry(1, 2)
  const nodeMat = new THREE.MeshBasicMaterial({ color: colors.ink })
  const hubMat = new THREE.MeshBasicMaterial({ color: colors.accent })
  const hubIdx = new Set(
    [...neighbors.keys()].sort((a, b) => neighbors[b].length - neighbors[a].length).slice(0, 6),
  )
  const plain = new THREE.InstancedMesh(nodeGeo, nodeMat, NODE_COUNT - hubIdx.size)
  const hubs = new THREE.InstancedMesh(nodeGeo, hubMat, hubIdx.size)
  const m = new THREE.Matrix4()
  let pi = 0
  let hi = 0
  nodes.forEach((p, i) => {
    if (hubIdx.has(i)) {
      m.makeScale(0.075, 0.075, 0.075).setPosition(p)
      hubs.setMatrixAt(hi++, m)
    } else {
      m.makeScale(0.032, 0.032, 0.032).setPosition(p)
      plain.setMatrixAt(pi++, m)
    }
  })
  group.add(plain, hubs)

  // Pedidos que recorren el grafo
  const packetMat = new THREE.MeshBasicMaterial({ color: colors.accent })
  const packets = new THREE.InstancedMesh(nodeGeo, packetMat, PACKET_COUNT)
  group.add(packets)
  const state = Array.from({ length: PACKET_COUNT }, () => {
    const from = Math.floor(Math.random() * NODE_COUNT)
    const nb = neighbors[from]
    return { from, to: nb[Math.floor(Math.random() * nb.length)], t: Math.random(), speed: 0.55 + Math.random() * 0.5 }
  })
  const tmp = new THREE.Vector3()
  const placePackets = () => {
    state.forEach((s, i) => {
      tmp.lerpVectors(nodes[s.from], nodes[s.to], s.t)
      m.makeScale(0.04, 0.04, 0.04).setPosition(tmp)
      packets.setMatrixAt(i, m)
    })
    packets.instanceMatrix.needsUpdate = true
  }
  placePackets()

  // Tamaño
  const resize = () => {
    const { width, height } = el.getBoundingClientRect()
    if (!width || !height) return
    renderer.setSize(width, height, false)
    camera.aspect = width / height
    camera.updateProjectionMatrix()
    renderer.render(scene, camera)
  }
  const ro = new ResizeObserver(resize)
  ro.observe(el)
  resize()

  // Tema claro/oscuro
  const scheme = window.matchMedia('(prefers-color-scheme: dark)')
  const onScheme = () => {
    colors = readColors(el)
    lineMat.color.copy(colors.ink)
    nodeMat.color.copy(colors.ink)
    hubMat.color.copy(colors.accent)
    packetMat.color.copy(colors.accent)
    renderer.render(scene, camera)
  }
  scheme.addEventListener('change', onScheme)

  // Inclinación con el mouse, amortiguada
  const target = { x: 0, y: 0 }
  const tilt = { x: 0, y: 0 }
  const finePointer = window.matchMedia('(hover: hover) and (pointer: fine)').matches
  const onPointer = (e) => {
    target.x = (e.clientX / window.innerWidth - 0.5) * 0.5
    target.y = (e.clientY / window.innerHeight - 0.5) * 0.35
  }
  if (finePointer) window.addEventListener('pointermove', onPointer, { passive: true })

  // Loop: solo si se ve y no se pidió reducir movimiento
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  let raf = 0
  let visible = true
  let last = performance.now()

  const frame = (now) => {
    const dt = Math.min((now - last) / 1000, 0.05)
    last = now
    group.rotation.y += dt * 0.09
    tilt.x += (target.x - tilt.x) * 0.05
    tilt.y += (target.y - tilt.y) * 0.05
    scene.rotation.set(tilt.y, tilt.x, 0)

    state.forEach((s) => {
      s.t += (dt * s.speed) / nodes[s.from].distanceTo(nodes[s.to])
      if (s.t >= 1) {
        const nb = neighbors[s.to].filter((n) => n !== s.from)
        s.from = s.to
        s.to = nb.length ? nb[Math.floor(Math.random() * nb.length)] : neighbors[s.to][0]
        s.t = 0
      }
    })
    placePackets()
    renderer.render(scene, camera)
    raf = requestAnimationFrame(frame)
  }
  const start = () => {
    if (reduce || raf || !visible || document.hidden) return
    last = performance.now()
    raf = requestAnimationFrame(frame)
  }
  const stop = () => {
    cancelAnimationFrame(raf)
    raf = 0
  }

  const io = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting
    visible ? start() : stop()
  })
  io.observe(el)
  const onVisibility = () => (document.hidden ? stop() : start())
  document.addEventListener('visibilitychange', onVisibility)
  start()

  cleanup = () => {
    stop()
    io.disconnect()
    ro.disconnect()
    scheme.removeEventListener('change', onScheme)
    window.removeEventListener('pointermove', onPointer)
    document.removeEventListener('visibilitychange', onVisibility)
    ;[lineGeo, nodeGeo].forEach((g) => g.dispose())
    ;[lineMat, nodeMat, hubMat, packetMat].forEach((mt) => mt.dispose())
    ;[plain, hubs, packets].forEach((im) => im.dispose())
    renderer.dispose()
    renderer.domElement.remove()
  }
})

onBeforeUnmount(() => cleanup())
</script>

<style>
.graph {
  position: relative;
  width: 100%;
  aspect-ratio: 1;
  max-width: 34rem;
  justify-self: end;
  opacity: 0;
  animation: graph-in 900ms cubic-bezier(0.23, 1, 0.32, 1) 150ms forwards;
}
.graph canvas { display: block; width: 100% !important; height: 100% !important; }
@keyframes graph-in { from { opacity: 0; transform: scale(0.96); } to { opacity: 1; transform: none; } }
@keyframes graph-fade { to { opacity: 1; } }
@media (max-width: 56rem) {
  .graph { max-width: 22rem; justify-self: center; }
}
@media (prefers-reduced-motion: reduce) {
  .graph { animation: graph-fade 300ms ease forwards; }
}
</style>
