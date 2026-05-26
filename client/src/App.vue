<template>
  <div class="app">
    <!-- LEFT SIDEBAR -->
    <aside :class="['sidebar', { collapsed }]">
      <div class="sidebar-brand">
        <div class="brand-content">
          <div v-show="!collapsed" class="brand-full">
            <h1>{{ t('nav.companyName') }}</h1>
            <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
          </div>
          <div v-show="collapsed" class="brand-icon">IMS</div>
        </div>
        <button class="sidebar-toggle" @click="toggleSidebar" :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'">
          {{ collapsed ? '›' : '‹' }}
        </button>
      </div>
      <nav class="sidebar-nav">
        <router-link to="/" class="sidebar-link" :class="{ active: $route.path === '/' }" title="Overview">
          <span class="sidebar-icon">⬡</span>
          <span v-show="!collapsed">{{ t('nav.overview') }}</span>
        </router-link>
        <router-link to="/inventory" class="sidebar-link" :class="{ active: $route.path === '/inventory' }" title="Inventory">
          <span class="sidebar-icon">◫</span>
          <span v-show="!collapsed">{{ t('nav.inventory') }}</span>
        </router-link>
        <router-link to="/orders" class="sidebar-link" :class="{ active: $route.path === '/orders' }" title="Orders">
          <span class="sidebar-icon">≡</span>
          <span v-show="!collapsed">{{ t('nav.orders') }}</span>
        </router-link>
        <router-link to="/spending" class="sidebar-link" :class="{ active: $route.path === '/spending' }" title="Finance">
          <span class="sidebar-icon">◈</span>
          <span v-show="!collapsed">{{ t('nav.finance') }}</span>
        </router-link>
        <router-link to="/demand" class="sidebar-link" :class="{ active: $route.path === '/demand' }" title="Demand Forecast">
          <span class="sidebar-icon">↗</span>
          <span v-show="!collapsed">{{ t('nav.demandForecast') }}</span>
        </router-link>
        <router-link to="/reports" class="sidebar-link" :class="{ active: $route.path === '/reports' }" title="Reports">
          <span class="sidebar-icon">▦</span>
          <span v-show="!collapsed">Reports</span>
        </router-link>
        <router-link to="/restocking" class="sidebar-link" :class="{ active: $route.path === '/restocking' }" title="Restocking">
          <span class="sidebar-icon">⟳</span>
          <span v-show="!collapsed">Restocking</span>
        </router-link>
      </nav>
      <div class="sidebar-footer">
        <div v-show="!collapsed"><LanguageSwitcher /></div>
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <!-- RIGHT CONTENT -->
    <div class="content-area">
      <div class="content-filter-bar">
        <FilterBar />
      </div>
      <main class="content-main">
        <router-view />
      </main>
    </div>

    <!-- MODALS -->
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
import { ref, onMounted, onUnmounted, computed } from 'vue'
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

    // Sidebar collapse
    const collapsed = ref(false)
    const toggleSidebar = () => { collapsed.value = !collapsed.value }

    const handleResize = () => {
      collapsed.value = window.innerWidth < 1024
    }

    onMounted(() => {
      loadTasks()
      handleResize()
      window.addEventListener('resize', handleResize)
    })

    onUnmounted(() => {
      window.removeEventListener('resize', handleResize)
    })

    return {
      t,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask,
      collapsed,
      toggleSidebar
    }
  }
}
</script>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #0f172a;
  color: #e2e8f0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* -- Root layout -- */
.app {
  display: flex;
  flex-direction: row;
  min-height: 100vh;
}

/* -- Sidebar -- */
.sidebar {
  width: 240px;
  flex-shrink: 0;
  background: #0f172a;
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
  overflow-x: hidden;
  transition: width 0.22s ease;
}

.sidebar.collapsed {
  width: 64px;
}

.sidebar-brand {
  padding: 1.5rem 1.25rem 1.25rem;
  border-bottom: 1px solid #1e293b;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}

.brand-content {
  flex: 1;
  min-width: 0;
}

.brand-full h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #f8fafc;
  letter-spacing: -0.02em;
  margin-bottom: 0.25rem;
  white-space: nowrap;
  overflow: hidden;
}

.brand-full .sidebar-subtitle {
  font-size: 0.75rem;
  color: #94a3b8;
  font-weight: 400;
}

.brand-icon {
  font-size: 0.75rem;
  font-weight: 700;
  color: #94a3b8;
  letter-spacing: 0.05em;
  text-align: center;
}

/* Toggle button */
.sidebar-toggle {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  border-radius: 6px;
  border: 1px solid #334155;
  background: transparent;
  color: #94a3b8;
  font-size: 1rem;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s ease, color 0.15s ease;
  padding: 0;
}

.sidebar-toggle:hover {
  background: #1e293b;
  color: #e2e8f0;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 1rem 0.75rem;
  flex: 1;
}

.sidebar-link {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding: 0.625rem 1rem;
  border-radius: 8px;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: background 0.15s ease, color 0.15s ease;
}

.sidebar-link:hover {
  background: #1e293b;
  color: #e2e8f0;
}

.sidebar-link.active {
  background: #1e40af;
  color: #ffffff;
}

.sidebar-icon {
  font-size: 1rem;
  width: 20px;
  text-align: center;
  flex-shrink: 0;
}

/* Label text — prevent layout jump during transition */
.sidebar-link span:not(.sidebar-icon) {
  white-space: nowrap;
  overflow: hidden;
}

/* Collapsed link: center the icon */
.sidebar.collapsed .sidebar-link {
  justify-content: center;
  padding: 0.625rem;
}

.sidebar-footer {
  padding: 1rem 0.75rem;
  border-top: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

/* Collapsed footer: center */
.sidebar.collapsed .sidebar-footer {
  align-items: center;
}

/* -- Content area -- */
.content-area {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  background: #0f172a;
}

.content-filter-bar {
  background: #1e293b;
  border-bottom: 1px solid #334155;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
  position: sticky;
  top: 0;
  z-index: 50;
}

.content-main {
  flex: 1;
  padding: 1.5rem 2rem;
}

/* -- Page header -- */
.page-header { margin-bottom: 1.5rem; }
.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: #f1f5f9;
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}
.page-header p { color: #94a3b8; font-size: 0.938rem; }

/* -- Stats grid -- */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

/* -- Stat card -- */
.stat-card {
  background: #1e293b;
  padding: 1.25rem;
  border-radius: 12px;
  border: 1px solid #334155;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
  transition: all 0.2s ease;
}
.stat-card:hover { border-color: #475569; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4); }
.stat-label {
  color: #94a3b8;
  font-size: 0.813rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.625rem;
}
.stat-value { font-size: 2.25rem; font-weight: 700; color: #f1f5f9; letter-spacing: -0.025em; }
.stat-card.warning .stat-value { color: #ea580c; }
.stat-card.success .stat-value { color: #059669; }
.stat-card.danger .stat-value  { color: #dc2626; }
.stat-card.info .stat-value    { color: #2563eb; }
.stat-card.restocking .stat-value { color: #0891b2; }

/* -- Card -- */
.card {
  background: #1e293b;
  border-radius: 12px;
  padding: 1.25rem;
  border: 1px solid #334155;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
  margin-bottom: 1.25rem;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid #334155;
}
.card-title { font-size: 1.125rem; font-weight: 700; color: #f1f5f9; letter-spacing: -0.025em; }

/* -- Table -- */
.table-container { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; }
thead { background: #0f172a; border-top: 1px solid #334155; border-bottom: 1px solid #334155; }
th {
  text-align: left;
  padding: 0.625rem 0.875rem;
  font-weight: 600;
  color: #94a3b8;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
td {
  padding: 0.75rem 0.875rem;
  border-top: 1px solid #1e293b;
  color: #cbd5e1;
  font-size: 0.875rem;
}
tbody tr { transition: background-color 0.15s ease; }
tbody tr:hover { background: #334155; }

/* -- Badges -- */
.badge {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}
.badge.success    { background: #064e3b; color: #6ee7b7; }
.badge.warning    { background: #451a03; color: #fcd34d; }
.badge.danger     { background: #450a0a; color: #fca5a5; }
.badge.info       { background: #1e3a5f; color: #93c5fd; }
.badge.increasing { background: #064e3b; color: #6ee7b7; }
.badge.decreasing { background: #450a0a; color: #fca5a5; }
.badge.stable     { background: #1e1b4b; color: #a5b4fc; }
.badge.high       { background: #450a0a; color: #fca5a5; }
.badge.medium     { background: #451a03; color: #fcd34d; }
.badge.low        { background: #1e3a5f; color: #93c5fd; }
.badge.restocking { background: #0c4a6e; color: #67e8f9; }

/* -- States -- */
.loading { text-align: center; padding: 3rem; color: #94a3b8; font-size: 0.938rem; }
.error {
  background: #2d1515;
  border: 1px solid #7f1d1d;
  color: #fca5a5;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}
</style>
