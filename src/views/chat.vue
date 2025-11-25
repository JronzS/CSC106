<script setup lang="ts">
import { defineComponent, h, ref, FunctionalComponent, PropType } from 'vue';

// --- Icon Components (as Functional Components) ---

const UserIcon: FunctionalComponent = () => h('svg', { xmlns: "http://www.w3.org/2000/svg", class: "h-6 w-6", viewBox: "0 0 24 24", fill: "currentColor" }, [
  h('path', { "fill-rule": "evenodd", d: "M18.685 19.097A9.723 9.723 0 0021.75 12c0-5.385-4.365-9.75-9.75-9.75S2.25 6.615 2.25 12a9.723 9.723 0 003.065 7.097A9.716 9.716 0 0012 21.75a9.716 9.716 0 006.685-2.653zm-12.54-1.285A7.486 7.486 0 0112 15a7.486 7.486 0 015.855 2.812A8.224 8.224 0 0112 20.25a8.224 8.224 0 01-5.855-2.438zM15.75 9a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0z", "clip-rule": "evenodd" })
]);

const VideoCameraIcon: FunctionalComponent = () => h('svg', { xmlns: "http://www.w3.org/2000/svg", class: "h-6 w-6", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", "stroke-width": 1.5 }, [
  h('path', { "stroke-linecap": "round", "stroke-linejoin": "round", d: "M15.75 10.5l4.72-4.72a.75.75 0 011.28.53v11.38a.75.75 0 01-1.28.53l-4.72-4.72M4.5 18.75h9a2.25 2.25 0 002.25-2.25v-9A2.25 2.25 0 0013.5 5.25h-9A2.25 2.25 0 002.25 7.5v9A2.25 2.25 0 004.5 18.75z" })
]);

const ChatBubbleIcon: FunctionalComponent = () => h('svg', { xmlns: "http://www.w3.org/2000/svg", class: "h-6 w-6", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", "stroke-width": 1.5 }, [
  h('path', { "stroke-linecap": "round", "stroke-linejoin": "round", d: "M7.5 8.25h9m-9 3H12m2.25 2.25H15M3.75 21.75c1.063 0 2.093-.26 3-..75V17.25c0-1.036.84-1.875 1.875-1.875h7.5c1.036 0 1.875.84 1.875 1.875v3.75c.907.49 1.937.75 3 .75h.75a.75.75 0 00.75-.75v-3a3 3 0 00-3-3H5.25a3 3 0 00-3 3v3c0 .414.336.75.75.75h.75z" })
]);

const UploadIcon: FunctionalComponent = () => h('svg', { xmlns: "http://www.w3.org/2000/svg", class: "h-6 w-6", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", "stroke-width": 1.5 }, [
  h('path', { "stroke-linecap": "round", "stroke-linejoin": "round", d: "M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5" })
]);

const FolderIcon: FunctionalComponent = () => h('svg', { xmlns: "http://www.w3.org/2000/svg", class: "h-6 w-6", fill: "none", viewBox: "0 0 24 24", stroke: "currentColor", "stroke-width": 1.5 }, [
  h('path', { "stroke-linecap": "round", "stroke-linejoin": "round", d: "M2.25 12.75V12A2.25 2.25 0 014.5 9.75h15A2.25 2.25 0 0121.75 12v.75m-8.69-6.44l-2.12-2.12a1.5 1.5 0 00-1.061-.44H4.5A2.25 2.25 0 002.25 6v12a2.25 2.25 0 002.25 2.25h15A2.25 2.25 0 0021.75 18V9a2.25 2.25 0 00-2.25-2.25h-5.379a1.5 1.5 0 01-1.06-.44z" })
]);


// --- Type Definitions ---
interface NavItemData {
  label: string;
  icon: FunctionalComponent;
}

// --- Child Component Definitions ---

const AppHeader = defineComponent({
  name: 'AppHeader',
  setup() {
    return () => h('header', { class: 'bg-green-600 text-white p-4 shadow-md z-10' }, [
      h('h1', { class: 'text-4xl font-serif font-bold' }, 'SignCare.PH'),
    ]);
  },
});

const NavItemComponent = defineComponent({
  name: 'NavItemComponent',
  props: {
    item: {
      type: Object as PropType<NavItemData>,
      required: true,
    },
  },
  setup(props) {
    return () => h('li', {}, [
      h('a', { href: '#', class: 'flex items-center space-x-4 p-2 rounded-lg text-gray-800 hover:bg-green-100 transition-colors duration-200' }, [
        h(props.item.icon, { class: 'h-5 w-5 text-gray-600' }),
        h('span', { class: 'font-medium text-sm' }, props.item.label),
      ]),
    ]);
  },
});

const Sidebar = defineComponent({
  name: 'Sidebar',
  setup() {
    const navItems = ref<NavItemData[]>([
      { label: 'Dashboard', icon: UserIcon },
      { label: 'Start App', icon: VideoCameraIcon },
      { label: 'Logs', icon: ChatBubbleIcon },
    ]);
    const secondaryNavItems = ref<NavItemData[]>([
      { label: 'PSL Library', icon: UploadIcon },
      { label: 'Picture-Based Communication', icon: UploadIcon },
      { label: 'Patient-Provider Chat', icon: FolderIcon },
    ]);

    return () => h('aside', { class: 'w-72 bg-[#F8F7FC] p-6 rounded-r-2xl flex flex-col shadow-lg' }, [
      h('h2', { class: 'text-xs text-gray-500 font-semibold uppercase tracking-wider mb-4' }, 'Navigation'),
      h('nav', { class: 'flex-1' }, [
        h('ul', { class: 'space-y-1' }, navItems.value.map(item => h(NavItemComponent, { item, key: item.label }))),
        h('hr', { class: 'border-t-2 border-dashed border-gray-200 my-6' }),
        h('ul', { class: 'space-y-1' }, secondaryNavItems.value.map(item => h(NavItemComponent, { item, key: item.label }))),
      ]),
    ]);
  },
});

const VideoPlaceholder = defineComponent({
  name: 'VideoPlaceholder',
  props: {
    isActive: {
      type: Boolean,
      default: false,
    },
  },
  setup(props) {
    const baseClasses = 'bg-gray-200 w-full rounded-lg min-h-[253px] transition-all duration-300';
    const activeClasses = 'border-2 border-blue-500 shadow-lg ring-4 ring-blue-500/20';
    const finalClasses = `${baseClasses} ${props.isActive ? activeClasses : 'border-2 border-transparent'}`;
    
    return () => h('div', { class: finalClasses });
  },
});

const CommunicationView = defineComponent({
  name: 'CommunicationView',
  setup() {
    return () => h('main', { class: 'flex-1 p-8 lg:p-12 overflow-y-auto bg-white' }, [
      h('div', { class: 'mb-12' }, [
        h('h2', { class: 'text-4xl font-serif text-gray-900 mb-4' }, 'You:'),
        h(VideoPlaceholder),
      ]),
      h('div', {}, [
        h('h2', { class: 'text-4xl font-serif text-gray-900 mb-4' }, 'Patient:'),
        h(VideoPlaceholder, { isActive: true }),
      ]),
    ]);
  },
});
</script>

<template>
  <div class="flex flex-col h-screen bg-gray-100 font-sans antialiased">
    <AppHeader />
    <div class="flex flex-1 overflow-hidden">
      <Sidebar />
      <CommunicationView />
    </div>
  </div>
</template>

<style>
/* 
  This example assumes Tailwind CSS is set up in the project.
  For a standalone file, you would include a CDN link in your index.html.
  Example: <script src="https://cdn.tailwindcss.com"></script>
*/
@import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Inter:wght@400;500;600&display=swap');

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.font-serif {
  font-family: 'Merriweather', serif;
}

.font-sans {
  font-family: 'Inter', sans-serif;
}
</style>