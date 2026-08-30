# DSH Web UI

DeepSeek Harness (DSH) Web 插件聚合生态系统，提供丰富的功能插件和皮肤。

## 功能特性

- **性能引擎** - 实时性能监控与优化
- **任务看板** - 任务管理与定时执行
- **移动端远程** - 扫码配对，手机远程控制
- **SSH运维** - 远程服务器终端与文件传输
- **图像理解** - 视觉模型集成
- **Git图谱** - 分支可视化与提交历史
- **皮肤系统** - 多种主题皮肤支持

## 安装方法

### 1. 通过npm安装（推荐）

```bash
# 安装全家桶插件
dsh plugin --profile web add @linxin666/dsh-web-all@latest

# 重启 dsh web
dsh web
```

### 2. 从源码安装

```bash
# 克隆仓库
git clone https://github.com/liuxuexiang520-lang/dsh-web-dev.git
cd dsh-web-dev

# 安装依赖
pnpm install

# 构建所有包
pnpm -r build

# 链接到web profile
node scripts/link-profile.mjs
dsh plugin --profile web add link:$(pwd)/packages/dsh-web-all
```

## 单独安装插件

```bash
# 任务看板
dsh plugin --profile web add @linxin666/dsh-client-ui-task-board@latest

# SSH远程连接
dsh plugin --profile web add @linxin666/dsh-ssh@latest

# 图像理解
dsh plugin --profile web add @linxin666/dsh-tool-describe-image@latest

# 皮肤中心
dsh plugin --profile web add @linxin666/dsh-client-ui-skin-center@latest
```

## 使用说明

1. **安装后重启** - 安装插件后需要重启 `dsh web` 才能生效
2. **插件配置** - 在 `设置 > 插件配置` 中管理插件启停
3. **皮肤切换** - 在皮肤面板中预览和应用皮肤
4. **任务看板** - 侧边栏点击"任务看板"进入
5. **移动端配对** - 侧边栏底部手机图标打开配对面板

## 常见问题

**Q: 安装后侧边栏没有新入口？**
A: 请确认已重启 `dsh web`，使用 `dsh --profile web --dump-config` 检查配置。

**Q: 定时任务没有执行？**
A: 确保 `dsh web` Host 正在运行，系统睡眠期间错过的触发点会跳过。

**Q: 手机无法实时推送？**
A: 部分隧道（如Cloudflare quick tunnel）不支持SSE，会自动降级为轮询。

## 许可证

Apache-2.0 License