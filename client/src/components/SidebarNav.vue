<template>
  <aside
    class="sidebar"
    :class="{ 'sidebar-open': open, 'is-collapsed': collapsed }"
    :aria-label="t('nav.companyName')"
  >
    <div class="brand-row">
      <div class="brand">
        <!-- Short mark shown only in icons-only mode -->
        <span class="brand-mark" aria-hidden="true">{{ brandMark }}</span>
        <h1 class="brand-name">{{ t('nav.companyName') }}</h1>
        <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
      </div>
      <button
        class="collapse-toggle"
        type="button"
        :aria-expanded="!collapsed"
        :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        @click="$emit('toggle')"
      >
        <svg class="toggle-icon" width="18" height="18" viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <path d="M12 5l-5 5 5 5" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </div>

    <nav class="nav-list">
      <router-link
        v-for="item in items"
        :key="item.to"
        :to="item.to"
        class="nav-item"
        :class="{ active: $route.path === item.to }"
        :aria-label="t(item.label)"
        @click="$emit('navigate')"
      >
        <svg class="nav-icon" width="20" height="20" viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <path
            v-for="(d, i) in item.paths"
            :key="i"
            :d="d"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        <span class="nav-label">{{ t(item.label) }}</span>
        <!-- Tooltip for icons-only mode, shown on hover and keyboard focus -->
        <span class="nav-tooltip" aria-hidden="true">{{ t(item.label) }}</span>
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <slot name="footer"></slot>
    </div>
  </aside>
</template>

<script>
import { computed } from 'vue'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'SidebarNav',
  props: {
    // Drives the slide-out state under 768px (ignored on desktop)
    open: {
      type: Boolean,
      default: false
    },
    // Icons-only mode (desktop widths only, the drawer always shows labels)
    collapsed: {
      type: Boolean,
      default: false
    }
  },
  emits: ['navigate', 'toggle'],
  setup() {
    const { t } = useI18n()

    // Each icon is a list of SVG path strings on a 20x20 grid
    const items = [
      { to: '/', label: 'nav.overview', paths: ['M3 3h5.5v6.5H3z', 'M11.5 3H17v3.5h-5.5z', 'M11.5 9.5H17V17h-5.5z', 'M3 12.5h5.5V17H3z'] },
      { to: '/inventory', label: 'nav.inventory', paths: ['M3 6.5L10 3l7 3.5v7L10 17l-7-3.5z', 'M3 6.5L10 10l7-3.5', 'M10 10v7'] },
      { to: '/orders', label: 'nav.orders', paths: ['M5 3h10v14H5z', 'M7.5 7h5', 'M7.5 10h5', 'M7.5 13h3'] },
      { to: '/spending', label: 'nav.finance', paths: ['M10 3v14', 'M13.5 6.5C13 5.5 11.8 5 10 5S7 5.8 7 7.5 8.5 9.5 10 10s3 1 3 2.5-1.2 2.5-3 2.5-3-.6-3.5-1.5'] },
      { to: '/demand', label: 'nav.demandForecast', paths: ['M3 16l4.5-5 3 3L17 6', 'M12.5 6H17v4.5'] },
      { to: '/reports', label: 'nav.reports', paths: ['M4 17V9', 'M8.5 17V4', 'M13 17v-6', 'M17 17H3'] }
    ]

    // Initials for the collapsed brand: first letters of two words, or the first two characters
    // when the name is a single word (Japanese)
    const brandMark = computed(() => {
      const words = t('nav.companyName').trim().split(/\s+/)
      if (words.length >= 2) return (words[0][0] + words[1][0]).toUpperCase()
      return Array.from(words[0]).slice(0, 2).join('')
    })

    return { t, items, brandMark }
  }
}
</script>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  /* Explicit left keeps the sticky box in its grid column when the strip is narrow */
  left: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  /* Above the sticky filter bar so the footer dropdowns overlay it; below modals (1000+) */
  z-index: 100;
  min-width: 0;
}

.brand-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--space-2);
  padding: var(--space-6) var(--space-4) var(--space-6) var(--space-6);
}

.brand {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.brand-mark {
  display: none;
}

.collapse-toggle {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  background: none;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-control);
  color: var(--color-muted);
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.collapse-toggle:hover {
  background: #f1f5f9;
  color: var(--color-ink);
}

.collapse-toggle:focus-visible,
.nav-item:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.toggle-icon {
  transition: transform 0.2s ease;
}

.nav-tooltip {
  display: none;
}

.brand-name {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-ink);
  letter-spacing: -0.025em;
  line-height: 1.25;
}

.brand-subtitle {
  font-size: 0.813rem;
  color: var(--color-muted);
}

.nav-list {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: 0 var(--space-3);
}

.nav-item {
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

.nav-item:hover {
  color: var(--color-ink);
  background: #f1f5f9;
}

.nav-item.active {
  color: var(--color-accent);
  background: var(--color-accent-soft);
}

/* 3px left bar on the active item (replaces the old underline) */
.nav-item.active::before {
  content: '';
  position: absolute;
  left: 0;
  top: var(--space-1);
  bottom: var(--space-1);
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: var(--color-accent);
}

.nav-icon {
  flex-shrink: 0;
}

.nav-label {
  min-width: 0;
  overflow-wrap: anywhere;
}

.sidebar-footer {
  padding: var(--space-4);
  border-top: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

@media (max-width: 767px) {
  /* The drawer always shows full labels, so there is no collapse toggle */
  .collapse-toggle {
    display: none;
  }

  /* Drawer: fixed, off-screen until open. Above sticky bars (90-100), below modals (1000+) */
  .sidebar {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: var(--sidebar-width);
    max-width: 85vw;
    z-index: 500;
    transform: translateX(-100%);
    transition: transform 0.2s ease;
    box-shadow: none;
  }

  .sidebar.sidebar-open {
    transform: translateX(0);
    box-shadow: var(--shadow-raised);
  }
}

/* Icons-only mode. Desktop widths only: under 768px the drawer ignores it. */
@media (min-width: 768px) {
  .sidebar.is-collapsed .brand-row {
    flex-direction: column;
    align-items: center;
    padding: var(--space-4) var(--space-2);
  }

  .sidebar.is-collapsed .collapse-toggle {
    order: -1;
  }

  .sidebar.is-collapsed .toggle-icon {
    transform: rotate(180deg);
  }

  .sidebar.is-collapsed .brand-name,
  .sidebar.is-collapsed .brand-subtitle {
    display: none;
  }

  .sidebar.is-collapsed .brand-mark {
    display: block;
    font-size: 1rem;
    font-weight: 700;
    letter-spacing: -0.025em;
    color: var(--color-ink);
    white-space: nowrap;
  }

  /* overflow-y:auto would clip the tooltips, and six items never need to scroll */
  .sidebar.is-collapsed .nav-list {
    overflow: visible;
    padding: 0 var(--space-2);
  }

  .sidebar.is-collapsed .nav-item {
    justify-content: center;
    padding: var(--space-3) 0;
  }

  /* Visually hidden but still read by screen readers */
  .sidebar.is-collapsed .nav-label {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }

  .sidebar.is-collapsed .nav-tooltip {
    display: block;
    position: absolute;
    left: calc(100% + var(--space-2));
    top: 50%;
    transform: translateY(-50%);
    padding: var(--space-1) var(--space-3);
    background: var(--color-ink);
    color: #ffffff;
    font-size: 0.813rem;
    font-weight: 500;
    white-space: nowrap;
    border-radius: var(--radius-control);
    box-shadow: var(--shadow-raised);
    pointer-events: none;
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.12s ease;
    z-index: 10;
  }

  .sidebar.is-collapsed .nav-item:hover .nav-tooltip,
  .sidebar.is-collapsed .nav-item:focus-visible .nav-tooltip {
    opacity: 1;
    visibility: visible;
  }

  .sidebar.is-collapsed .sidebar-footer {
    padding: var(--space-3) var(--space-2);
    align-items: center;
  }
}

@media (prefers-reduced-motion: reduce) {
  .toggle-icon,
  .nav-item,
  .nav-tooltip {
    transition: none;
  }
}
</style>
