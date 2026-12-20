# Adobe 双工具箱 · Workbench V3

> PS 脚本工作台 V3 升级版：Photoshop｜Illustrator｜⇄ 联动 三页签的可停靠学习工作台（个人自用，课堂 PS / AI 学习与练习）。
> 本仓库完全独立，不与 video-search-workbench / reading-workbench / 文案转写工作台混用任何代码或数据。

## 功能

- **顶栏三页签**：Photoshop（位图 / 修图 / 合成 / 质感）、Illustrator（矢量 / logo / 排版 / 印刷）、⇄ 联动（AI 画矢量 → PS 做质感 → 回 AI 排印刷稿）。
- **PS 侧**：30 个 ExtendScript ES3 JSX 模板 + 云文档 74 条玩法资料库（A–E 五方向）+ Canvas 模拟预览 + 内核对话 + 参考海报/抖音链接拆解 + 构图审美 + 答疑。
- **Illustrator 侧**：11 个 `#target illustrator` ES3 模板（新建文档、参考线、海报骨架、色板、选中换色、路径文字徽章、重命名画板、导出 PNG/SVG/PDF、文档体检）+ 45 条独立调研的高阶隐藏玩法资料（A–E 各 9 条 + 6 条底层机制）+ SVG 矢量示意预览 + 任务分诊（PS / AI / 联动）+ 矢量拆解 + 创建前研究。
- **可停靠面板**：每个模块可停靠左栏 / 右栏、悬浮拖动、收回主区；4 个布局预设（标准学习 / PS 创作 / AI 品牌·印刷 / 联动）+ 导出/导入布局 JSON。
- **双场景**：在家「内核模式」可把需求发给在线豆包（按「（PS 脚本内核）」「（Illustrator 脚本内核）」规范回复）；在校 Win7「脚本模式」离线模板/本地内核照常工作，不向在线发送内容。
- **创作前研究协议**：做海报/改稿前先查优质源（站酷 / 优设网 / 花瓣网 / Behance，百度仅兜底），按排版/内容/构图/色彩四维 + 矢量结构与字体交付写参考吸收卡，再出方案。

## 仓库内容

- `layouts/`：4 套可直接导入工作台的面板布局 JSON（标准学习、PS 创作、AI 品牌/印刷、联动）。
- `docs/Illustrator-45条玩法目录.md`：45 条 Illustrator 高阶隐藏玩法完整目录速查。
- 完整工作台包（源码 `src/`、构建产物 `home.js`、测试与资料 Markdown）保存在豆包 Work 本地工作区：
  `ps-workbench-src/`、`ps-script-workbench/`、`docs/`。

## 使用

在豆包 Work / 客户端打开工作台「Adobe 双工具箱」→ 顶栏选择 Photoshop / Illustrator / ⇄ 联动 → 输入一句中文指令、拖入参考图或选择模板 → 看预览 / 核对清单 → 复制或下载 `.jsx` → 在对应软件「文件 > 脚本」运行。

- PS：文件 > 脚本 > 浏览…
- Illustrator：文件 > 脚本 > 其他脚本…（Ctrl+F12）

> 工作台运行在沙箱内，刷新后不保留项目与布局；请用「导出当前作品」/「导出布局 JSON」备份。
