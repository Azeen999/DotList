<p align="center">
  <img src="assets/DotList.png" alt="DotList" width="84" />
</p>

<h1 align="center">DotList (v1.0)</h1>

<p align="center">
  一款轻量、精致的 Windows 原生桌面贴边悬浮待办与便签工具（基于 .NET 10 / WPF 开发）<br />
  平时以柔和色点胶囊藏在屏幕边缘，悬停预览，点击原地展开，收起平滑飞回。
</p>

---

## 🎬 功能演示

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/demo/demo-workflow.gif" alt="贴边胶囊悬停预览、新建待办与三态收起" width="380" />
      <br />
      <sub><b>贴边胶囊 · 悬停预览 · 新建与收起</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/demo/demo-settings.gif" alt="精简月牙白设置与浅深色实时切换" width="420" />
      <br />
      <sub><b>精简设置面板 · 浅色 / 深色主题切换</b></sub>
    </td>
  </tr>
</table>

---

## ✨ 主要特性

- **贴边胶囊三态交互（小 ↔ 中 ↔ 大）**：
  - **小（贴边胶囊）**：藏于屏幕边缘，不占桌面空间，色点标签一眼分辨不同清单。
  - **中（悬停预览卡片）**：鼠标轻靠即探出，默认展示前 3 条待办、支持滚轮浏览、拖拽边框自由调节大小，点击底部 `···` 一键向下展开全部待办。
  - **大（完整编辑卡片）**：点击原地无缝展开（侧栏保留隐形占位，其它胶囊不跳动）；点击收起平滑飞回侧边栏重现为「中」，停留 1 秒后自动收拢回「小」。
- **待办与笔记独立柔和配色 + 纯色圆点标签**：
  - 待办默认命名「待办」、笔记默认命名「笔记」，去除冗余数字后缀。
  - 待办 6 组温润色系（暖杏 / 青苔 / 雾蓝 / 浅藕 / 淡紫 / 柔陶）与笔记 6 组静谧色系（青瓷 / 靛蓝 / 橄榄 / 梅紫 / 晴空 / 银月）自动轮换，外圈强调色、勾选框与圆点标签色相完全统一。
  - 点击标题栏小圆点或右键菜单即可随时切换颜色。
- **纯净月牙白精简设置面板**：
  - 默认单列紧凑视图，仅保留高频核心设置（常规 / 笔记与待办 / 视觉与文字）；开启「高级模式」可展开快捷键、工作区、插件与实验室设置。
  - 每页右下角独立「恢复默认」，仅重置当前页面配置；内置开机自启动与桌面快捷方式一键管理。
- **自由提醒倒计时**：
  - 支持自由输入任意倒计时（小时 / 分钟）或指定具体时刻，待办行内实时显示剩余倒计时。
- **1–10 级精细字号与真实材质预览**：
  - 字号支持 1–10 数字档位自由调节（5 对应原「大」档）；皮肤选择器每一行直接预览对应的真实材质效果。
- **纯本地优先**：单文件绿色运行，数据保存在程序同目录 `data.json`。

## 🚀 构建与运行

需要 [.NET 10 SDK](https://dotnet.microsoft.com/)（Windows x64）：

```powershell
# 初始化子模块
git submodule update --init --recursive

# 发布自包含单文件 DotList.exe
dotnet publish .\DotList.csproj `
  -c Release `
  -r win-x64 `
  --self-contained true `
  -o .\release `
  /p:PublishSingleFile=true `
  /p:IncludeNativeLibrariesForSelfExtract=true `
  /p:EnableCompressionInSingleFile=true
```

## 👤 Author

[Azeen999 (Azeen)](https://github.com/Azeen999)

## 📄 License & Attribution

本项目基于开源项目 **PaperTodo** 二次开发与深度精简优化，继续遵循原始非商业许可协议，完整条款请参阅 [LICENSE.md](LICENSE.md)。

> Required Notice: PaperTodo Copyright © 2026 snownico0722. PaperTodo is licensed under the PolyForm Noncommercial License 1.0.0 together with the PaperTodo Individual Professional Use Additional Permission 1.0, available in the original project LICENSE file at https://github.com/snownico0722/PaperTodo/blob/main/LICENSE.md. Original project: https://github.com/snownico0722/PaperTodo
