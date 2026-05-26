# neosoft-zebar

主仓库: `D:\GitHub\neosoft-zebar`
构建输出: `D:\GitHub\neosoft-zebar\build`
Zebar 配置目录: `C:\Users\Fenlyin\.glzr\zebar`
Widget 目录: `C:\Users\Fenlyin\.glzr\zebar\build` (Junction → `D:\GitHub\neosoft-zebar\build`) 

## 构建

```bash
node scripts/dev_build.js   # 开发构建 (保留 dev_static 独立配置)
node scripts/build.js       # 发布构建
```

构建后刷新 Zebar 即可生效。

## dev_static

`pnpm run dev` 会自动创建 `dev_static/` 目录（从 `static/` 复制），之后构建时替换 `static/` 使用 `dev_static/` 中的配置文件。这样可以在 `dev_static/` 中修改 `config.json` / `config.css` / `zpack.json` 而不会污染原始文件。

## 关键文件

- `static/config.json` — 通用配置
- `static/config.css` — 样式和主题
- `static/zpack.json` — Zebar 窗口大小/位置
- `src/` — Svelte 源码
- `scripts/dev_build.js` — 开发构建脚本
- `scripts/build.js` — 发布构建脚本

## 项目架构

### 框架与技术栈

| 层 | 技术 |
|--------|-------|
| 框架 | SvelteKit 5 (Svelte 5 runes: `$state`, `$derived`, `$effect`, `$props`), 静态适配器 |
| 构建 | Vite 7 + PostCSS + Tailwind CSS 3 |
| 桌面 | Zebar 3 (Tauri 2  widgets) + GlazeWM 1 (平铺窗口管理器) |
| 状态 | 原生 Svelte 5 响应式，无外部 store |
| 通信 | `RemoteState` 通过 Tauri webview 事件实现跨 widget 同步 |

### 路由

| 路由 | 文件 | 用途 |
|-------|------|---------|
| `/` | `src/routes/+page.svelte` | 主 Widget 页面，组装整个状态栏 UI |
| `/test` | `src/routes/test/+page.svelte` | 开发测试页，演示 RemoteState 跨组件通信 |

### 组件层级

```
[ LeftGroup ]         [ Workspaces + ProcessIcons ]         [ RightGroup ]
  (CPU/内存/电池/网络)    (工作区按钮/平铺/进程图标)          (媒体/音量/天气/时钟)
  ^-- Group(圆角容器)    ^-- Group(圆角容器)                 ^-- Group(圆角容器)
```

**组件目录** `src/components/`:
- `Button.svelte` — 通用按钮
- `Group.svelte` — 圆角容器，支持方向感知圆角和阴影切割
- `LeftGroup.svelte` — 左侧栏容器
- `RightGroup.svelte` — 右侧栏容器
- `Meter.svelte` — SVG 圆形进度表
- `NowPlaying.svelte` — 媒体播放控件
- `ProcessIcons.svelte` — 任务栏进程图标占位
- `SmoothDiv.svelte` — Svelte Spring 动画包装
- `Workspaces.svelte` — 工作区按钮/平铺方向/点击穿透指示
- `VolumeControl/` — 音量滑块控件

### 核心模块 (`src/lib/`)

| 模块 | 用途 |
|------|---------|
| `config.svelte.ts` | 运行时获取 `config.json`，JSON5 解析、schema 校验、深度合并；导出响应式 `config` 对象和 `configLoaded` Promise |
| `providers.svelte.ts` | 定义 9 个 zebar providers (battery, cpu, date, glazewm, memory, network, weather, media, audio)；创建响应式 `providers` 对象 |
| `autotiler.svelte.ts` | 监听当前窗口宽高比，自动切换 GlazeWM 平铺方向 (<1.4 垂直, >=1.4 水平) |
| `binding_modes.svelte.ts` | 监听 GlazeWM binding mode "ct" 实现点击穿透切换，通过 Tauri `setIgnoreCursorEvents()` 控制 |
| `remote_state.svelte.ts` | 通用跨 widget 状态同步 (Tauri 事件监听/发送) |
| `icon_loader.ts` | 进程名到 Tabler 图标的静态映射，支持 treeshaking |
| `utils/deepmerge.ts` | 类型安全的递归深度合并 |
| `utils/glaze_wm_utils.svelte.ts` | 判断主显示器、递归收集窗口对象等 |

### 主题系统

主题文件位于 `src/themes/`，均为 CSS HSL 变量文件:

| 文件 | 变体 |
|------|---------|
| `tau.css` | 1 个 (默认) |
| `rose-pine.css` | 3 个 (base/moon/dawn) |
| `catppuccin.css` | 4 个 (latte/frappe/macchiato/mocha) |
| `nord.css` | 1 个 |
| `material.css` | Material Design 全色板 (~290 vars) |

工作流: 所有主题 CSS 在 `src/app.css` 中全局导入 → `config.css` 选择并映射主题变量到语义变量 (`--bg`, `--text` 等) → 组件通过 `zb-*` Tailwind 类名消费。

### 数据流

```
config.json → config.svelte.ts (响应式 config)
                    ↓
          providers.svelte.ts (等待 configLoaded，创建 ProviderGroup)
          autotiler.svelte.ts (监听 glazewm provider)
          binding_modes.svelte.ts (等待 configLoaded)
                    ↓
          组件层 (响应式消费 config.* 和 providers.*)
                    ↓
          +page.svelte (三栏布局 + 窗口背景效果)
```

**生命周期**: app.html 预加载 config.css/config.json → +layout.svelte 调 loadConfig() → +page.svelte 初始化 autotiler/binding modes/providers → 组件响应式渲染。

### 与其他系统集成

- **GlazeWM**: 通过 `glazewm` provider 监听工作区、显示器、窗口状态；通过 `runCommand()` 控制平铺方向和 binding mode
- **Tauri 窗口**: `setIgnoreCursorEvents()` 控制点击穿透；`RemoteState` 事件实现多 widget 通信；setBackgroundEffect() 设置 acrylic/blur/mica 效果
