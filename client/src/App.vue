<template>
  <div class="app" :class="{ collapsed: isRail }">
    <!-- Slim top bar: only visible on small screens, hosts the drawer toggle -->
    <header class="mobile-bar">
      <button
        ref="menuButton"
        type="button"
        class="menu-button"
        :aria-expanded="isNavOpen"
        aria-controls="app-sidebar"
        aria-label="Menu"
        @click="isNavOpen = !isNavOpen"
      >
        <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
          <path d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      </button>
      <span class="mobile-title">{{ t('nav.companyName') }}</span>
    </header>

    <div v-if="isNavOpen" class="sidebar-backdrop" @click="isNavOpen = false"></div>

    <aside id="app-sidebar" class="sidebar" :class="{ open: isNavOpen }">
      <div class="logo">
        <span class="logo-mark" aria-hidden="true">{{ logoInitial }}</span>
        <div class="logo-text">
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="subtitle">{{ t('nav.subtitle') }}</span>
        </div>
      </div>

      <nav class="nav-list" aria-label="Main">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          :class="{ active: $route.path === item.to }"
          :title="t(item.label)"
        >
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path v-for="d in item.icon" :key="d" :d="d" />
          </svg>
          <span>{{ t(item.label) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-toggle-row">
        <button
          type="button"
          class="sidebar-toggle"
          :aria-label="isRail ? t('nav.expand') : t('nav.collapse')"
          :title="isRail ? t('nav.expand') : t('nav.collapse')"
          :aria-expanded="!isRail"
          aria-controls="app-sidebar"
          @click="toggleCollapsed"
        >
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M15 6l-6 6 6 6" />
          </svg>
        </button>
      </div>

      <div class="sidebar-footer">
        <LanguageSwitcher :compact="isRail" />
        <ProfileMenu
          :compact="isRail"
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div class="content">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])
    const route = useRoute()

    // Mobile drawer state
    const isNavOpen = ref(false)

    // Close the drawer on navigation: the drawer overlays the page, so after
    // picking a destination it would otherwise keep covering the new view.
    watch(() => route.path, () => { isNavOpen.value = false })

    // Escape closes the drawer and hands focus back to the button that opened
    // it, so keyboard users do not lose their place.
    const menuButton = ref(null)
    const onKeydown = (event) => {
      if (event.key === 'Escape' && isNavOpen.value) {
        isNavOpen.value = false
        menuButton.value?.focus()
      }
    }

    // Collapsible sidebar (rail). Breakpoints mirror the CSS: <=768px is the
    // drawer, 769-1024px defaults to the rail, >1024px defaults to expanded.
    // Media query listeners (instead of a resize handler) fire only when a
    // breakpoint is crossed and stay in sync with the CSS media queries.
    const STORAGE_KEY = 'sidebar-collapsed'
    const mobileQuery = window.matchMedia('(max-width: 768px)')
    const tabletQuery = window.matchMedia('(min-width: 769px) and (max-width: 1024px)')
    const isMobile = ref(mobileQuery.matches)
    const autoCollapsed = ref(tabletQuery.matches)
    const onMobileChange = (e) => { isMobile.value = e.matches }
    const onTabletChange = (e) => { autoCollapsed.value = e.matches }

    const readStoredChoice = () => {
      try {
        const v = localStorage.getItem(STORAGE_KEY)
        return v === null ? null : v === 'true'
      } catch (err) {
        return null // storage blocked: fall back to the automatic default
      }
    }
    // null = user never chose. A manual choice overrides the breakpoint default
    // (a user who expanded the sidebar on a tablet should not be re-collapsed).
    const manualCollapsed = ref(readStoredChoice())
    const isCollapsed = computed(() => manualCollapsed.value ?? autoCollapsed.value)
    // The drawer always shows full labels, so the rail never applies on mobile
    const isRail = computed(() => !isMobile.value && isCollapsed.value)

    const toggleCollapsed = () => {
      manualCollapsed.value = !isCollapsed.value
      try {
        localStorage.setItem(STORAGE_KEY, String(manualCollapsed.value))
      } catch (err) {
        // ignore: choice still applies for this session
      }
    }

    onMounted(() => {
      mobileQuery.addEventListener('change', onMobileChange)
      tabletQuery.addEventListener('change', onTabletChange)
      document.addEventListener('keydown', onKeydown)
    })
    onBeforeUnmount(() => {
      mobileQuery.removeEventListener('change', onMobileChange)
      tabletQuery.removeEventListener('change', onTabletChange)
      document.removeEventListener('keydown', onKeydown)
    })

    const logoInitial = computed(() => Array.from(t('nav.companyName'))[0] || '')

    // Icons are 24x24 stroke paths (no icon library)
    const navItems = [
      { to: '/', label: 'nav.overview', icon: ['M3 3h7v9H3z', 'M14 3h7v5h-7z', 'M14 12h7v9h-7z', 'M3 16h7v5H3z'] },
      { to: '/inventory', label: 'nav.inventory', icon: ['M21 8l-9-5-9 5 9 5 9-5z', 'M3 8v8l9 5 9-5V8', 'M12 13v8'] },
      { to: '/orders', label: 'nav.orders', icon: ['M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2', 'M9 3h6v4H9z', 'M9 12h6', 'M9 16h6'] },
      { to: '/spending', label: 'nav.finance', icon: ['M12 2v20', 'M17 6H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6'] },
      { to: '/demand', label: 'nav.demandForecast', icon: ['M3 17l6-6 4 4 8-8', 'M15 7h6v6'] },
      { to: '/reports', label: 'nav.reports', icon: ['M14 3H7a2 2 0 00-2 2v14a2 2 0 002 2h10a2 2 0 002-2V8z', 'M14 3v5h5', 'M9 13h6', 'M9 17h6'] }
    ]

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      isNavOpen,
      menuButton,
      isRail,
      toggleCollapsed,
      logoInitial,
      navItems,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
:root {
  /* Colors */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-text: #1e293b;
  --color-heading: #0f172a;
  --color-muted: #64748b;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-primary: #2563eb;
  --color-primary-soft: #eff6ff;
  --color-hover: #f1f5f9;

  /* Status colors: solid (text/accent) and soft background + dark text (badges) */
  --color-success: #059669;
  --color-success-bg: #d1fae5;
  --color-success-text: #065f46;
  --color-info: #2563eb;
  --color-info-bg: #dbeafe;
  --color-info-text: #1e40af;
  --color-warning: #ea580c;
  --color-warning-bg: #fed7aa;
  --color-warning-text: #92400e;
  --color-danger: #dc2626;
  --color-danger-bg: #fecaca;
  --color-danger-text: #991b1b;
  --color-danger-surface: #fef2f2;
  --color-stable-bg: #e0e7ff;
  --color-stable-text: #3730a3;

  /* Spacing scale (4px grid) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 40px;
  --space-8: 48px;

  /* Radius */
  --radius-control: 6px;
  --radius-card: 10px;

  /* Shadows: subtle for cards, raised for dropdowns */
  --shadow-card: 0 1px 3px 0 rgba(0, 0, 0, 0.05);
  --shadow-raised: 0 10px 25px rgba(0, 0, 0, 0.1);

  /* Layout */
  --sidebar-width: 240px;
  --sidebar-width-collapsed: 72px;
  --gutter: var(--space-6);
  --topbar-height: 0px;
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-sans);
  background: var(--color-bg);
  color: var(--color-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  /* The column width is driven by --sidebar-width, so swapping it animates the
     grid track; content and sticky filter bar follow without extra code */
  transition: grid-template-columns 0.2s ease;
}

/* Icons-only rail (never set at <=768px, where the drawer keeps full labels) */
.app.collapsed {
  --sidebar-width: var(--sidebar-width-collapsed);
}

.mobile-bar,
.sidebar-backdrop {
  display: none;
}

/* Sidebar: sticky full-height column. Only the nav list scrolls so the footer
   dropdowns (which overflow the sidebar) are not clipped. */
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  z-index: 100;
}

.logo {
  padding: var(--space-5) var(--space-4) var(--space-4);
}

.logo-mark {
  display: none;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: var(--radius-card);
  background: var(--color-primary);
  color: #ffffff;
  font-weight: 700;
  font-size: 1.125rem;
}

.logo h1 {
  white-space: nowrap;
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-heading);
  letter-spacing: -0.025em;
}

.subtitle {
  display: block;
  margin-top: var(--space-1);
  font-size: 0.813rem;
  color: var(--color-muted);
  font-weight: 400;
}

.nav-list {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-2) var(--space-3);
  overflow-y: auto;
}

.nav-list a {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  color: var(--color-muted);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.938rem;
  border-radius: var(--radius-control);
  transition: background-color 0.15s ease, color 0.15s ease;
}

.nav-list a svg {
  flex-shrink: 0;
}

.nav-list a span {
  white-space: nowrap;
}

.nav-list a:hover {
  color: var(--color-heading);
  background: var(--color-hover);
}

.nav-list a.active {
  color: var(--color-primary);
  background: var(--color-primary-soft);
}

/* Left accent bar on the active item */
.nav-list a.active::before {
  content: '';
  position: absolute;
  left: calc(-1 * var(--space-3));
  top: var(--space-1);
  bottom: var(--space-1);
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: var(--color-primary);
}

.nav-list a:focus-visible,
.menu-button:focus-visible,
.sidebar-toggle:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.sidebar-toggle-row {
  display: flex;
  justify-content: flex-end;
  padding: var(--space-2) var(--space-3);
}

.sidebar-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-control);
  color: var(--color-muted);
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.sidebar-toggle:hover {
  background: var(--color-hover);
  color: var(--color-heading);
}

.sidebar-toggle svg {
  transition: transform 0.2s ease;
}

/* Collapsed rail */
.app.collapsed .logo {
  display: flex;
  justify-content: center;
  padding: var(--space-5) var(--space-3) var(--space-4);
}

.app.collapsed .logo-mark {
  display: flex;
}

/* Visually hidden but still exposed to assistive tech (keeps h1 and link names) */
.app.collapsed .logo-text,
.app.collapsed .nav-list a span {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.app.collapsed .nav-list a {
  justify-content: center;
  padding: var(--space-3);
}

.app.collapsed .sidebar-toggle-row {
  justify-content: center;
}

.app.collapsed .sidebar-toggle svg {
  transform: rotate(180deg);
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--color-border);
}

/* Content column: filter bar and page share the same gutter */
.content {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  width: 100%;
  padding: var(--space-5) var(--gutter);
}

.page-header {
  margin-bottom: var(--space-5);
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--color-heading);
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--color-muted);
  font-size: 0.938rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.25rem;
  margin-bottom: var(--space-5);
}

.stat-card {
  background: var(--color-surface);
  padding: 1.25rem;
  border-radius: var(--radius-card);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: var(--color-border-strong);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.stat-label {
  color: var(--color-muted);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--color-heading);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: var(--color-warning);
}

.stat-card.success .stat-value {
  color: var(--color-success);
}

.stat-card.danger .stat-value {
  color: var(--color-danger);
}

.stat-card.info .stat-value {
  color: var(--color-info);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius-card);
  padding: 1.25rem;
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
  margin-bottom: 1.25rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: 0.875rem;
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-heading);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--color-bg);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: var(--space-2) var(--space-3);
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: var(--space-2) var(--space-3);
  border-top: 1px solid var(--color-hover);
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--color-bg);
}

.badge {
  display: inline-block;
  padding: 0.313rem var(--space-3);
  border-radius: var(--radius-control);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success,
.badge.increasing {
  background: var(--color-success-bg);
  color: var(--color-success-text);
}

.badge.warning,
.badge.medium {
  background: var(--color-warning-bg);
  color: var(--color-warning-text);
}

.badge.danger,
.badge.decreasing,
.badge.high {
  background: var(--color-danger-bg);
  color: var(--color-danger-text);
}

.badge.info,
.badge.low {
  background: var(--color-info-bg);
  color: var(--color-info-text);
}

.badge.stable {
  background: var(--color-stable-bg);
  color: var(--color-stable-text);
}

.loading {
  text-align: center;
  padding: var(--space-8);
  color: var(--color-muted);
  font-size: 0.938rem;
}

.error {
  background: var(--color-danger-surface);
  border: 1px solid var(--color-danger-bg);
  color: var(--color-danger-text);
  padding: var(--space-4);
  border-radius: 8px;
  margin: var(--space-4) 0;
  font-size: 0.938rem;
}

/* Small screens: sidebar becomes an off-canvas drawer opened from a slim top bar */
@media (max-width: 768px) {
  :root {
    --gutter: var(--space-4);
    --topbar-height: 56px;
  }

  .app {
    grid-template-columns: minmax(0, 1fr);
  }

  .sidebar-toggle-row {
    display: none;
  }

  .mobile-bar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    height: var(--topbar-height);
    padding: 0 var(--space-4);
    background: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
    position: sticky;
    top: 0;
    z-index: 100;
  }

  .menu-button {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    background: none;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-control);
    color: var(--color-heading);
    cursor: pointer;
  }

  .mobile-title {
    font-weight: 700;
    color: var(--color-heading);
    letter-spacing: -0.025em;
  }

  .sidebar {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: min(var(--sidebar-width), 85vw);
    z-index: 200;
    transform: translateX(-100%);
    /* visibility hides the closed drawer (and its footer dropdowns, which can
       poke past the sidebar edge) and removes it from the tab order; the delay
       lets the slide-out finish first */
    visibility: hidden;
    transition: transform 0.2s ease, visibility 0s linear 0.2s;
    box-shadow: var(--shadow-raised);
  }

  .sidebar.open {
    transform: translateX(0);
    visibility: visible;
    transition-delay: 0s;
  }

  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.4);
    z-index: 150;
  }

  .stats-grid {
    grid-template-columns: minmax(0, 1fr);
  }
}

@media (prefers-reduced-motion: reduce) {
  .app,
  .sidebar,
  .sidebar-toggle svg {
    transition: none;
  }
}
</style>
