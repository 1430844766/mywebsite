<script setup>
// import { ref, computed, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useThemeStore } from '@/stores/theme'


const router = useRouter()
const route = useRoute()
const themeStore = useThemeStore()

// 主题切换功能
const toggleTheme = () => {
  themeStore.toggleTheme()
}

// 检查当前路由是否激活
const isActiveRoute = (routeName) => {
  return route.name === routeName
}

// 添加高亮条位置计算
const activeBarRef = ref(null)
const updateActiveBar = async () => {
  await nextTick()
  const activeLink = document.querySelector('.nav-link.active')
  if (activeLink && activeBarRef.value) {
    const { left, width } = activeLink.getBoundingClientRect()
    const navbar = document.querySelector('.navbar-right-desktop')
    const navbarLeft = navbar.getBoundingClientRect().left

    activeBarRef.value.style.left = `${left - navbarLeft}px`
    activeBarRef.value.style.width = `${width}px`
    activeBarRef.value.style.opacity = '1'
  }
}

// 移动端菜单控制
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

// 在路由变化时关闭移动端菜单
router.afterEach(() => {
  updateActiveBar()
  mobileMenuOpen.value = false
})

// 在窗口大小变化时关闭移动端菜单并更新高亮条
const handleResize = () => {
  if (window.innerWidth > 768) {
    mobileMenuOpen.value = false
  }
  updateActiveBar()
}

// 监听路由变化和组件挂载时更新高亮条
onMounted(() => {
  updateActiveBar()
  // 监听窗口大小变化
  window.addEventListener('resize', handleResize)
})
onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})

router.afterEach(() => {
  updateActiveBar()
})

</script>

<template>
  <div class="layout-container">
    <!-- 导航栏 -->
    <nav class="navbar">
      <div class="navbar-left">
        <router-link
          to="/"
          class="author-link"
        >
          <span class="author-name">Demoncode_y</span>
        </router-link>
      </div>
      <!-- 移动端菜单按钮 -->
      <button
        class="mobile-menu-button"
        @click="toggleMobileMenu"
        aria-label="菜单"
      >
        <i-ep-menu />
      </button>
      <!-- 桌面端导航 -->
      <div class="navbar-right-desktop">
        <!-- 添加一个固定的高亮条元素 -->
        <div
          ref="activeBarRef"
          class="active-bar"
        ></div>
        <router-link
          to="/"
          class="nav-link"
          :class="{ active: isActiveRoute('home') }"
        >
          首页
        </router-link>
        <router-link
          to="/works"
          class="nav-link"
          :class="{ active: isActiveRoute('works') }"
        >
          作品
        </router-link>
        <router-link
          to="/blog"
          class="nav-link"
          :class="{ active: isActiveRoute('blog') }"
        >
          博客
        </router-link>
        <router-link
          to="/contact"
          class="nav-link"
          :class="{ active: isActiveRoute('contact') }"
        >
          联系
        </router-link>
        <button
          @click="toggleTheme"
          class="theme-toggle"
        >
          <i-ep-sunny v-if="themeStore.isDark" />
          <i-ep-moon v-else />
        </button>
      </div>
    </nav>

    <!-- 移动端菜单 -->
    <div
      class="mobile-menu"
      :class="{ open: mobileMenuOpen }"
    >
      <div class="mobile-menu-content">
        <router-link
          to="/"
          class="mobile-nav-link"
          :class="{ active: isActiveRoute('home') }"
          @click="mobileMenuOpen = false"
        >
          首页
        </router-link>
        <router-link
          to="/works"
          class="mobile-nav-link"
          :class="{ active: isActiveRoute('works') }"
          @click="mobileMenuOpen = false"
        >
          作品
        </router-link>
        <router-link
          to="/blog"
          class="mobile-nav-link"
          :class="{ active: isActiveRoute('blog') }"
          @click="mobileMenuOpen = false"
        >
          博客
        </router-link>
        <router-link
          to="/contact"
          class="mobile-nav-link"
          :class="{ active: isActiveRoute('contact') }"
          @click="mobileMenuOpen = false"
        >
          联系
        </router-link>
        <!-- 在移动端菜单中添加主题切换按钮 -->
        <button
          @click="toggleTheme"
          class="mobile-theme-toggle"
          aria-label="切换主题"
        >
          <i-ep-sunny v-if="themeStore.isDark" />
          <i-ep-moon v-else />
          <span>{{ themeStore.isDark ? '切换到亮色模式' : '切换到暗色模式' }}</span>
        </button>
      </div>
    </div>

    <!-- 内容区域 -->
    <main class="main-content">
      <router-view></router-view>
    </main>
  </div>
</template>

<style scoped>
  .layout-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  .navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
    background-color: var(--bg-color);
    color: var(--text-color);
    /* box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); */
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 1000;
    transition: background-color 0.3s ease, box-shadow 0.3s ease;
  }
  .author-link {
    text-decoration: none;
    display: inline-block;
  }

  .author-name {
    font-size: 1.5rem;
    font-weight: bold;
    /* 添加渐变背景 */
    background: linear-gradient(
      90deg,
      var(--primary-color),
      #667eea,
      #764ba2,
      var(--primary-color)
    );
    /* 设置背景大小以实现动画效果 */
    background-size: 300% 100%;
    /* 使文本显示渐变 */
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    /* 添加动画 */
    animation: gradient-animation 8s ease infinite;
  }

  /* 定义渐变动画 */
  @keyframes gradient-animation {
    0% {
      background-position: 0% 50%;
    }
    50% {
      background-position: 100% 50%;
    }
    100% {
      background-position: 0% 50%;
    }
  }

  .navbar-right-desktop {
    display: flex;
    align-items: center;
    gap: 1.5rem;
    position: relative;
  }

  .nav-link {
    color: var(--text-color);
    text-decoration: none;
    font-size: 1.1rem;
    font-weight: 500;
    transition: color 0.3s;
    position: relative;
    z-index: 1;
  }

  .nav-link:hover {
    color: var(--primary-color);
  }

  .nav-link.active {
    color: var(--primary-color);
  }

  /* 新的高亮条样式 */
  .active-bar {
    position: absolute;
    bottom: -4px;
    height: 2px;
    background-color: var(--primary-color);
    border-radius: 2px;
    transition: left 0.3s ease, width 0.3s ease;
    opacity: 0;
    z-index: 0;
  }

  .navbar-right {
    display: flex;
    align-items: center;
    gap: 1.5rem;
    position: relative;
  }

  .theme-toggle {
    background: none;
    border: none;
    color: var(--text-color);
    cursor: pointer;
    padding: 0.5rem;
    border-radius: 50%;
    transition: background-color 0.3s;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* 白天模式下的悬浮效果 - 使用浅色背景 */
  .theme-toggle:hover:not(.dark .theme-toggle) {
    background-color: rgba(0, 0, 0, 0.08);
  }

  /* 黑夜模式下的悬浮效果 - 使用深色背景 */
  .dark .theme-toggle:hover {
    background-color: rgba(255, 255, 255, 0.15);
  }

  .main-content {
    flex: 1;
    /* 为固定导航栏留出空间 */
    /* padding-top: 80px;  */
    width: 100%;
  }

  /* 移动端菜单按钮 - 默认隐藏 */
  .mobile-menu-button {
    display: none;
    background: none;
    border: none;
    color: var(--text-color);
    font-size: 1.5rem;
    cursor: pointer;
    padding: 0.5rem;
    border-radius: 50%;
    transition: background-color 0.3s;
  }

  .mobile-menu-button:hover {
    background-color: rgba(0, 0, 0, 0.08);
  }

  .dark .mobile-menu-button:hover {
    background-color: rgba(255, 255, 255, 0.15);
  }

  /* 移动端菜单 - 默认隐藏 */
  .mobile-menu {
    position: fixed;
    top: 70px; /* 导航栏高度下方 */
    left: 0;
    right: 0;
    background-color: var(--bg-color);
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease, opacity 0.3s ease;
    opacity: 0;
    z-index: 999;
  }

  .mobile-menu.open {
    max-height: 500px;
    opacity: 1;
  }

  .mobile-menu-content {
    padding: 1rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .mobile-nav-link {
    color: var(--text-color);
    text-decoration: none;
    font-size: 1.1rem;
    font-weight: 500;
    padding: 0.75rem 1rem;
    border-radius: 8px;
    transition: all 0.3s;
  }

  .mobile-nav-link:hover {
    background-color: rgba(0, 0, 0, 0.05);
    color: var(--primary-color);
  }

  .dark .mobile-nav-link:hover {
    background-color: rgba(255, 255, 255, 0.05);
  }

  .mobile-nav-link.active {
    background-color: rgba(64, 158, 255, 0.1);
    color: var(--primary-color);
  }
  /* 移动端主题切换按钮样式 */
  .mobile-theme-toggle {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.75rem 1rem;
    background-color: rgba(64, 158, 255, 0.1);
    border: none;
    border-radius: 8px;
    color: var(--primary-color);
    font-size: 1rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s;
    margin-top: 0.5rem;
  }

  .mobile-theme-toggle:hover {
    background-color: rgba(64, 158, 255, 0.2);
  }

  .dark .mobile-theme-toggle {
    background-color: rgba(64, 158, 255, 0.15);
  }

  .dark .mobile-theme-toggle:hover {
    background-color: rgba(64, 158, 255, 0.25);
  }

  /* 响应式设计 */
  @media (max-width: 768px) {
    /* 显示移动端菜单按钮，隐藏桌面端导航 */
    .mobile-menu-button {
      display: block;
    }

    .navbar-right-desktop {
      display: none;
    }

    .navbar {
      padding: 1rem;
    }

    .author-name {
      font-size: 1.2rem;
    }

    .main-content {
      padding-top: 0; /* 调整为导航栏实际高度 */
    }
  }

  /* 小型手机适配 */
  @media (max-width: 480px) {
    .navbar {
      padding: 0.75rem;
    }

    .author-name {
      font-size: 1.1rem;
    }

    .mobile-menu-content {
      gap: 0.75rem;
    }

    .mobile-nav-link {
      font-size: 1rem;
      padding: 0.6rem 0.8rem;
    }
  }
</style>