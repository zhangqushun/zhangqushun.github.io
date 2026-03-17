# 亮色/暗色模式切换功能可行性分析与实施计划

## 项目现状分析

**项目类型**: 静态 HTML 落地页（2个页面：index.html, legal.html）

**当前技术栈**:
- 原生 HTML/CSS/JavaScript
- Tailwind CSS (CDN)
- 无前端框架

**当前主题状态**:
- 只有暗色主题（#1A1A1A 背景色）
- 颜色硬编码分布在多个 CSS 文件中：
  - `css/styles.css`: 主样式，大量 #1A1A1A、#E0E0E0 硬编码
  - `css/privacy.css`: 隐私页样式
  - `css/themes/dark-theme.css`: 已存在但内容很少

---

## 可行性评估: ✅ 高度可行

### 优势
1. **项目规模小** - 仅2个页面，维护成本低
2. **已有主题目录结构** - `css/themes/` 已存在
3. **无框架复杂性** - 原生实现，没有 React/Vue 状态管理复杂性
4. **Tailwind 可用** - 可以利用 `dark:` 类（可选方案）

### 挑战
1. **颜色分散** - 需要统一提取为 CSS 变量
2. **Logo 图片** - 当前使用 `logo-light.png`，亮色模式可能需要深色版本
3. **Meta theme-color** - 需要动态更新移动端状态栏颜色

---

## 推荐方案: CSS 自定义属性 + Data 属性切换

### 核心思路
使用 CSS 自定义属性（变量）定义两套配色方案，通过 `data-theme` 属性切换，JavaScript 控制主题状态并持久化到 localStorage。

### 文件结构变更
```
css/
├── reset.css
├── styles.css          # 修改: 使用 CSS 变量替代硬编码颜色
├── privacy.css         # 修改: 使用 CSS 变量
└── themes/
    ├── light-theme.css # 新增: 亮色主题变量定义
    └── dark-theme.css  # 修改: 暗色主题变量定义
css/components/
└── theme-toggle.css    # 新增: 切换按钮样式
js/
└── theme.js            # 新增: 主题切换逻辑
```

### 关键颜色映射

| 用途 | 暗色值 | 亮色值 |
|------|--------|--------|
| 背景主色 | #1A1A1A | #FFFFFF |
| 背景次色 | rgba(26,26,26,0.7) | rgba(255,255,255,0.8) |
| 文字主色 | #E0E0E0 | #1A1A1A |
| 文字次色 | #CCCCCC | #666666 |
| 边框颜色 | rgba(250,250,250,0.15) | rgba(0,0,0,0.1) |
| 强调色 | #D4501B | #D4501B (保持) |
| 倒计时背景 | rgba(250,250,250,0.15) | rgba(0,0,0,0.08) |
| 链接颜色 | #60a5fa | #2563eb |

---

## 实施步骤

### Phase 1: 创建 CSS 变量基础
1. 创建 `css/themes/light-theme.css` - 定义亮色 CSS 变量
2. 重构 `css/themes/dark-theme.css` - 统一暗色变量定义
3. 修改 `css/styles.css` - 将所有硬编码颜色替换为 CSS 变量
4. 修改 `css/privacy.css` - 同样替换为 CSS 变量

### Phase 2: 添加切换功能
1. 创建 `js/theme.js`:
   - 读取 localStorage 主题偏好
   - 检测系统偏好 (prefers-color-scheme)
   - 切换 `data-theme` 属性
   - 更新 meta theme-color
   - 保存偏好到 localStorage
2. 创建 `css/components/theme-toggle.css` - 切换按钮样式
3. 在 `index.html` 和 `legal.html` 的 header 中添加切换按钮

### Phase 3: Logo 适配（可选）
1. 准备亮色模式用的深色 Logo（如需要）
2. 在 theme.js 中添加 logo 切换逻辑

### Phase 4: 测试与优化
1. 测试两页的主题切换同步
2. 测试页面刷新后的主题保持
3. 测试系统主题变化监听
4. 移动端状态栏颜色测试

---

## 关键实现代码预览

### CSS 变量定义（light-theme.css）
```css
:root {
  --bg-primary: #FFFFFF;
  --bg-secondary: rgba(255, 255, 255, 0.8);
  --text-primary: #1A1A1A;
  --text-secondary: #666666;
  --border-color: rgba(0, 0, 0, 0.1);
  --accent-color: #D4501B;
  --countdown-bg: rgba(0, 0, 0, 0.08);
  --link-color: #2563eb;
}
```

### HTML 结构变更
```html
<!-- 在 header 中添加切换按钮 -->
<header class="header">
  <a href="index.html" class="header-left">...</a>
  <div class="header-actions">
    <button class="theme-toggle" aria-label="Toggle theme">
      <i class="fas fa-sun"></i>
      <i class="fas fa-moon"></i>
    </button>
    <a href="mailto:..." class="header-button">Get in Touch</a>
  </div>
</header>
```

### JavaScript 核心逻辑
```javascript
const ThemeManager = {
  init() {
    const savedTheme = localStorage.getItem('theme') || 'dark';
    this.setTheme(savedTheme);
    this.bindEvents();
  },

  setTheme(theme) {
    document.documentElement.setAttribute('data-theme', theme);
    document.querySelector('meta[name="theme-color"]')
      ?.setAttribute('content', theme === 'dark' ? '#1A1A1A' : '#FFFFFF');
    localStorage.setItem('theme', theme);
  },

  toggle() {
    const current = document.documentElement.getAttribute('data-theme');
    this.setTheme(current === 'dark' ? 'light' : 'dark');
  }
};
```

---

## 验证计划

1. **功能验证**
   - [ ] 点击切换按钮，主题即时切换
   - [ ] 刷新页面后保持上次选择的主题
   - [ ] 两页面主题状态同步

2. **视觉验证**
   - [ ] 亮色模式下所有元素清晰可见
   - [ ] 暗色模式下保持原有外观
   - [ ] 移动端状态栏颜色正确

3. **兼容性验证**
   - [ ] Chrome/Safari/Firefox 最新版
   - [ ] iOS Safari 状态栏
   - [ ] Android Chrome

---

## 工作量估算

- CSS 变量重构: 中等（颜色分散在多个文件）
- JavaScript 功能: 简单（无框架，原生实现）
- 测试调整: 中等（需要确保所有元素都适配）

**总体复杂度**: ⭐⭐☆☆☆ (2/5) - 简单到中等
