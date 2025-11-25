<template>
  <div class="dashboard-layout">
    <!-- Sidebar -->
    <aside class="sidebar">
      <h2 class="logo">SignCare Admin</h2>

      <nav>
        <ul>
          <li
            v-for="item in navItems"
            :key="item.name"
            :class="{ active: activeNav === item.name }"
            @click="activeNav = item.name"
          >
            <component :is="item.icon" class="icon" />
            <span>{{ item.label }}</span>
          </li>
        </ul>
      </nav>
    </aside>

    <!-- Main Content -->
    <main class="content">
      <h1>{{ currentTitle }}</h1>
      <p>This is the {{ currentTitle }} section.</p>
    </main>
  </div>
</template>

<script setup lang="ts">
import { h, ref, computed, FunctionalComponent, SVGAttributes } from 'vue'

// --- TYPE DEFINITIONS ---
interface NavItem {
  label: string;
  icon: FunctionalComponent<SVGAttributes>;
  name: string;
}

// --- ICON COMPONENTS ---
const UserIcon: FunctionalComponent<SVGAttributes> = (props) =>
  h('svg', { ...props, xmlns: "http://www.w3.org/2000/svg", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", 'stroke-width': "1.5" }, [
    h('path', { 'stroke-linecap': "round", 'stroke-linejoin': "round", d: "M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z" })
  ])

const StartAppIcon: FunctionalComponent<SVGAttributes> = (props) =>
  h('svg', { ...props, xmlns: "http://www.w3.org/2000/svg", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", 'stroke-width': "1.5" }, [
    h('path', { 'stroke-linecap': "round", 'stroke-linejoin': "round", d: "M5.25 14.25v-3.375c0-1.02.84-1.875 1.875-1.875h1.5c1.035 0 1.875.855 1.875 1.875v3.375m0 0c0 1.02-.84 1.875-1.875 1.875h-1.5a1.875 1.875 0 01-1.875-1.875" })
  ])

const LogsIcon: FunctionalComponent<SVGAttributes> = (props) =>
  h('svg', { ...props, xmlns: "http://www.w3.org/2000/svg", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", 'stroke-width': "1.5" }, [
    h('path', { 'stroke-linecap': "round", 'stroke-linejoin': "round", d: "M7.5 8.25h9m-9 3H12" })
  ])

const UploadIcon: FunctionalComponent<SVGAttributes> = (props) =>
  h('svg', { ...props, xmlns: "http://www.w3.org/2000/svg", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", 'stroke-width': "1.5" }, [
    h('path', { 'stroke-linecap': "round", 'stroke-linejoin': "round", d: "M12 3v13.5M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5" })
  ])

const FolderIcon: FunctionalComponent<SVGAttributes> = (props) =>
  h('svg', { ...props, xmlns: "http://www.w3.org/2000/svg", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", 'stroke-width': "1.5" }, [
    h('path', { 'stroke-linecap': "round", 'stroke-linejoin': "round", d: "M2.25 6v12a2.25 2.25 0 002.25 2.25h15A2.25 2.25 0 0021.75 18V9" })
  ])

// --- NAVIGATION DATA ---
const navItems = ref<NavItem[]>([
  { label: 'Dashboard', icon: StartAppIcon, name: 'dashboard' },
  { label: 'Users', icon: UserIcon, name: 'users' },
  { label: 'Session Logs', icon: LogsIcon, name: 'logs' },
  { label: 'Uploads', icon: UploadIcon, name: 'uploads' },
  { label: 'Files', icon: FolderIcon, name: 'files' },
])

const activeNav = ref('dashboard')

const currentTitle = computed(() => {
  const item = navItems.value.find(n => n.name === activeNav.value)
  return item ? item.label : ''
})
</script>

<style scoped>
.dashboard-layout {
  display: flex;
  min-height: 100vh;
  font-family: Arial, sans-serif;
}

.sidebar {
  width: 240px;
  background: #0f172a;
  color: white;
  padding: 20px;
}

.logo {
  font-size: 20px;
  margin-bottom: 30px;
}

nav ul {
  list-style: none;
  padding: 0;
}

nav li {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  cursor: pointer;
  border-radius: 8px;
  transition: background 0.2s;
}

nav li:hover {
  background: #1e293b;
}

nav li.active {
  background: #2563eb;
}

.icon {
  width: 20px;
  height: 20px;
}

.content {
  flex: 1;
  padding: 30px;
  background: #f1f5f9;
}
</style>
