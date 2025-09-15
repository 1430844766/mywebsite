<script setup>
// 示例作品数据
const works = [
  {
    id: 1,
    title: '项目一',
    description: '这是我的第一个项目，使用Vue3构建的响应式网站',
    imageUrl: 'https://picsum.photos/id/1/600/400',
    link: '#'
  },
  {
    id: 2,
    title: '项目二',
    description: '一个使用Node.js和Express构建的后端服务',
    imageUrl: 'https://picsum.photos/id/2/600/400',
    link: '#'
  },
  {
    id: 3,
    title: '项目三',
    description: '使用React Native开发的移动应用',
    imageUrl: 'https://picsum.photos/id/3/600/400',
    link: '#'
  },
  {
    id: 4,
    title: '项目四',
    description: '数据可视化项目，展示复杂数据集',
    imageUrl: 'https://picsum.photos/id/4/600/400',
    link: '#'
  }
]
// 滚动动画逻辑
onMounted(() => {
  // 立即检查元素是否在视口中
  checkVisibility()
  // 添加滚动事件监听
  window.addEventListener('scroll', checkVisibility)
})

onUnmounted(() => {
  // 移除滚动事件监听
  window.removeEventListener('scroll', checkVisibility)
})

function checkVisibility() {
  const elements = document.querySelectorAll('.animate-on-scroll')
  elements.forEach(element => {
    const rect = element.getBoundingClientRect()
    const windowHeight = window.innerHeight || document.documentElement.clientHeight

    // 当元素进入视口时添加visible类
    if (rect.top <= windowHeight * 0.85) {
      element.classList.add('visible')
    }
  })
}
</script>

<template>
  <div class="works-container">
    <main class="works-content">
      <h1 class="page-title gradient-text">我的作品</h1>
      <div class="works-grid">
        <div
          v-for="work in works"
          :key="work.id"
          class="work-card animate-on-scroll"
        >
          <div class="work-image-container">
            <div class="work-image">
              <img
                :src="work.imageUrl"
                :alt="work.title"
                loading="lazy"
              />
            </div>
            <div class="image-overlay">
              <div class="overlay-content">
                <span class="project-category">项目{{ work.id }}</span>
              </div>
            </div>
          </div>
          <div class="work-info">
            <h3 class="work-title">{{ work.title }}</h3>
            <p class="work-description">{{ work.description }}</p>
            <a
              :href="work.link"
              class="work-link"
              target="_blank"
              rel="noopener noreferrer"
            >
              查看详情 <el-icon>
                <ArrowRight />
              </el-icon>
            </a>
          </div>
        </div>
      </div>
      <!-- 页脚装饰 -->
      <div class="footer-decoration">
        <div class="decoration-line"></div>
        <div class="decoration-dot"></div>
        <div class="decoration-line"></div>
      </div>
    </main>

  </div>
</template>

<style scoped>
  .works-container {
    min-height: 100vh;
    background-color: var(--bg-color);
    color: var(--text-color);
    /* 为固定导航栏留出空间 */
    padding-top: 80px;
  }

  .works-content {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
  }

  .page-title {
    text-align: center;
    font-size: 3rem;
    margin-bottom: 4rem;
    font-weight: 700;
    letter-spacing: 1px;
  }

  /* 渐变文字效果 */
  .gradient-text {
    background: linear-gradient(135deg, var(--primary-color), #67a8f2, #59a6ff);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    background-size: 200% auto;
    animation: gradient-shift 6s ease infinite;
  }

  @keyframes gradient-shift {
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

  .works-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 3rem;
    margin-bottom: 4rem;
  }

  .work-card {
    background-color: var(--card-bg);
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
    transition: all 0.4s ease;
    position: relative;
    border: 1px solid rgba(95, 168, 252, 0.1);
  }

  .work-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 35px rgba(95, 168, 252, 0.15);
  }

  .work-image-container {
    position: relative;
    width: 100%;
    height: 220px;
    overflow: hidden;
  }

  .work-image {
    width: 100%;
    height: 100%;
    overflow: hidden;
    border-bottom: 2px solid var(--primary-color);
  }

  .work-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.8s cubic-bezier(0.2, 0.8, 0.2, 1);
  }

  .work-card:hover .work-image img {
    transform: scale(1.1);
  }

  /* 图片叠加层效果 */
  .image-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(to top, rgba(0, 0, 0, 0.6), transparent);
    opacity: 0;
    transition: opacity 0.4s ease;
    display: flex;
    align-items: flex-end;
    padding: 1.5rem;
  }

  .work-card:hover .image-overlay {
    opacity: 1;
  }

  .overlay-content .project-category {
    color: white;
    font-size: 0.9rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    background: rgba(95, 168, 252, 0.8);
    padding: 0.4rem 0.8rem;
    border-radius: 20px;
  }

  .work-info {
    padding: 2rem;
  }

  .work-title {
    font-size: 1.6rem;
    margin-bottom: 0.8rem;
    color: var(--text-color);
    font-weight: 600;
    transition: color 0.3s ease;
  }

  .work-card:hover .work-title {
    color: var(--primary-color);
  }

  .work-description {
    margin-bottom: 1.5rem;
    color: var(--text-secondary);
    line-height: 1.6;
    font-size: 1rem;
  }

  .work-link {
    display: inline-flex;
    align-items: center;
    color: var(--primary-color);
    text-decoration: none;
    font-weight: 600;
    transition: all 0.3s ease;
    background: rgba(95, 168, 252, 0.05);
    padding: 0.6rem 1.2rem;
    border-radius: 25px;
    border: 1px solid transparent;
  }

  .work-link:hover {
    background: var(--primary-color);
    color: white;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(95, 168, 252, 0.3);
  }

  .work-link el-icon {
    margin-left: 0.5rem;
    transition: transform 0.3s ease;
  }

  .work-link:hover el-icon {
    transform: translateX(4px);
  }

  /* 滚动动画效果 */
  .animate-on-scroll {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  .animate-on-scroll.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* 响应式设计 */
  @media (max-width: 768px) {
    .works-grid {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .page-title {
      font-size: 2.2rem;
      margin-bottom: 2.5rem;
    }

    .work-image-container {
      height: 200px;
    }

    .work-info {
      padding: 1.5rem;
    }

    .work-title {
      font-size: 1.4rem;
    }
  }

  @media (max-width: 480px) {
    .works-content {
      padding: 0.8rem;
    }

    .page-title {
      font-size: 2rem;
    }

    .work-link {
      padding: 0.5rem 1rem;
      font-size: 0.9rem;
    }
  }
  /* 页脚装饰样式 */
  .footer-decoration {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-top: 3rem;
    padding-bottom: 3rem;
    opacity: 0;
    animation: fadeIn 1s ease 1s forwards;
  }

  .decoration-line {
    height: 1px;
    width: 40px;
    background-color: var(--border-color);
  }

  .decoration-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background-color: var(--primary-color);
    margin: 0 8px;
  }

  /* 淡入动画 */
  @keyframes fadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }
</style>