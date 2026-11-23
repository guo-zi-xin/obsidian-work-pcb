# obsidian-work-pcb

硬件知识笔记库（模拟电路 / 数字电路 / 混合信号与 PCB）。

---

## 目录结构

| 目录 | 放什么 |
| --- | --- |
| `模拟电路/` | 器件、放大、电源、滤波、ADC/DAC 的笔记与算例 |
| `数字电路/` | 逻辑、时序、总线、存储、FPGA |
| `混合信号与PCB/` | 接口电平、信号完整性、EMC、接地与布局 |
| `器件与选型/` | 电阻电容电感、二极管、MOS、运放、连接器的选型表 |
| `调试与失效/` | 实测记录、故障复现、失效分析、整改前后对比 |
| `面试复习/` | 硬件岗位面试题、八股、项目复盘 |
| `静态文件/` | 图片、示波器截图、PDF 等附件 |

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
