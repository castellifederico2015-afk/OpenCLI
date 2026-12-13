<script setup lang="ts">
import { onMounted, onBeforeUnmount } from 'vue'
import { withBase } from 'vitepress'

let effect: { destroy: () => void; resize: () => void } | null = null
let observer: ResizeObserver | null = null
let cancelled = false

function loadScript(src: string): Promise<void> {
  return new Promise((resolve, reject) => {
    if (document.querySelector(`script[src="${src}"]`)) return resolve()
    const s = document.createElement('script')
    s.src = src
    s.onload = () => resolve()
    s.onerror = () => reject(new Error(`Failed to load ${src}`))
    document.head.appendChild(s)
  })
}

onMounted(async () => {
  try {
    const w = window as any
    if (!w.THREE) await loadScript(withBase('/vendor/three.r134.min.js'))
    if (!w.VANTA?.BIRDS) await loadScript(withBase('/vendor/vanta.birds.min.js'))
    const el = document.querySelector('.VPHero') as HTMLElement | null
    if (cancelled || !el || !w.VANTA?.BIRDS) return
    el.classList.add('vanta-hero')
    effect = w.VANTA.BIRDS({
      el,
      mouseControls: true,
      touchControls: true,
      gyroControls: false,
      minHeight: 200.0,
      minWidth: 200.0,
      scale: 1.0,
      scaleMobile: 1.0,
    })
    // Vanta only re-measures on window resize; keep the canvas in sync with the hero's size.
    observer = new ResizeObserver(() => effect?.resize())
    observer.observe(el)
  } catch (err) {
    console.warn('[vanta] background disabled:', err)
  }
})

onBeforeUnmount(() => {
  cancelled = true
  observer?.disconnect()
  observer = null
  document.querySelector('.VPHero')?.classList.remove('vanta-hero')
  effect?.destroy()
  effect = null
})
</script>

<template><span hidden /></template>
