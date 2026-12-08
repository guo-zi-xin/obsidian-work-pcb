# obsidian-work-pcb

硬件知识笔记库：元件、基础电学、模拟 / 数字电路、PCB、调试与失效。

---

## 目录结构

| 目录            | 放什么                         |
| ------------- | --------------------------- |
| `首页.md`       | 库的总目录：各分区入口 + 写作约定          |
| `基础电学/`       | 电流电压电阻、欧姆定律、功率、串并联、分压器与基尔霍夫 |
| `基本定理/`       | 叠加、戴维南、诺顿、最大功率传输：网络化简与等效 |
| `应用/`          | 把定律定理落到具体电路：电桥、采样、整流、稳压等示例 |
| `基本元件/`       | 电阻器、电容器、电感器：实物、参数与常见用法      |
| `半导体器件/`      | 二极管、三极管、MOSFET、IGBT / 可控硅   |
| `模拟电路/`       | 放大、电源、滤波、ADC/DAC 的笔记与算例     |
| `数字电路/`       | 逻辑、时序、总线、存储、FPGA            |
| `混合信号与PCB/`   | 接口电平、信号完整性、EMC、接地与布局、封装     |
| `符号速查/`       | 元件符号、位号、单位与词头               |
| `使用工具/`       | 万用表、示波器、烙铁、EDA / PADS       |
| `产品与流程/`      | 从需求到量产的流程与检查表               |
| `调试与失效/`      | 实测记录、故障复现、失效分析、整改前后对比       |
| `面试复习/`       | 硬件岗位面试题、八股、项目复盘             |
| `Excalidraw/` | 手绘示意图（.excalidraw）          |
| `静态文件/`       | 图片、示波器截图、SVG                |
| `未完成/`        | 草稿，已写进 `.gitignore`，不参与同步   |

## Git 同步

本库与 GitHub 仓库 `guo-zi-xin/obsidian-work-pcb` 绑定，使用 Obsidian Git 插件：

- 每 1 分钟自动提交一次改动（`vault backup: {{date}}`）
- 启动时自动 pull，推送前先 pull
- 手动：`Cmd+P` → `Obsidian Git: Commit and push` / `Pull`

命令行等价操作：

```bash
cd ~/Documents/obsidian-硬件工作区
git add -A && git commit -m "note: 今天的改动" && git push
```

## 哪些文件不上传

规则写在 `.gitignore` 里，Obsidian Git 会自动遵守（被忽略的文件不会出现在改动列表里）。

- 默认已经排除：`.DS_Store`、`.obsidian/workspace.json`（窗口布局，纯本地状态）、`.trash/`
- 想排除某个文件或目录：在 `.gitignore` 末尾加一行，例如 `私人笔记/` 或 `未完成草稿.md`
- 整类文件：`*.pdf`、`*.zip`
- 想临时知道某个文件到底会不会上传：`git check-ignore -v 文件名`

> 注意：已经提交过的文件再加进 `.gitignore` 是**不会**自动从仓库消失的，需要先
> `git rm --cached 文件名` 再提交。历史上传过的内容仍留在 Git 记录里，敏感文件
> 应当在提交前就排除。

## 多设备同步约定（2026-11 起）

**只同步笔记，不同步配置。** 每台设备各自维护自己的外观、快捷键和插件开关。

| 跟随仓库走 | 留在本机 |
| --- | --- |
| 所有笔记、附件、目录结构 | `.obsidian/app.json`（编辑器设置） |
| `.obsidian/plugins/*/main.js` 等插件本体 | `.obsidian/appearance.json`（主题字号） |
| `.obsidian/types.json` | `.obsidian/community-plugins.json`（哪些插件开着） |
| `.gitignore`、`README.md` | `.obsidian/core-plugins.json`、`graph.json`、`hotkeys.json` |
| | `.obsidian/plugins/*/data.json`（插件设置） |

为什么这么切：配置类文件在每台设备上都会被 Obsidian 自动改写（尤其
`community-plugins.json`：哪台机器关掉一个插件，推上去后另一台就会被"隔空关掉"），
是 git 同步 Obsidian 库时冲突的主要来源。笔记层不存在这个问题。

代价：换新设备克隆后，插件文件都在但处于未启用状态，需要手动逐个打开（约 5 分钟）。
如果哪天需要"换机器零配置"，正确工具是官方 Obsidian Sync，不是 git。

**配置备份**：本机 `.obsidian` 打包在 `.backup/obsidian-config-<日期>.tar.gz`（已被
`.gitignore` 排除，不上传）。恢复方式：

```bash
cd ~/Documents/obsidian-硬件工作区
tar xzf .backup/obsidian-config-2026-11-23.tar.gz
```

