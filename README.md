# UltraClean Pro · Nebula

> 常驻 Windows 的 **AI 系统运维数字员工**：用一句中文完成诊断、清理、优化与报告，每一步可审计、可回滚。

| | |
|---|---|
| 官网 | https://ultraclean.cloud/ |
| 下载 | https://ultraclean.cloud/#download |
| 当前版本 | v7.22.1（2026-12-16） |
| 工具清单 | https://ultraclean.cloud/tools.html |
| 使用指南 | https://ultraclean.cloud/guides.html |
| 常见问题 | https://ultraclean.cloud/faq.html |
| 更新记录 | https://ultraclean.cloud/changelog.html |

## 这是什么

一个常驻 Windows 10/11 的系统运维助手：先用只读方式诊断，再生成计划，经你确认后才执行，完成后留下可复核的本机报告。

- **中文指令驱动**：例如「扫描磁盘垃圾，只统计不删除」「清理 D、E 盘」「我的电脑为什么卡」。
- **54 项真实系统工具**：34 项可直接执行，20 项需人工确认（见[工具清单](https://ultraclean.cloud/tools.html)）。
- **5 个智能体角色**：编排 / 诊断 / 执行 / 审计 / 报告。
- **数据默认不出本机**：审计日志写本机，使用统计默认关闭。

## 能力一览

- **磁盘清理**：L1–L4 四档强度，覆盖 C/D/E/F 等本地固定盘与就绪移动盘，可按盘勾选、分别统计。
- **内存治理**：工作集修剪、Standby List 释放、内存泄漏检测与优雅重启。
- **启动项与服务**：列出开机自启项，禁用前自动备份、可一键回滚。
- **空间分析**：大文件定位、重复文件查找（按内容相同）、软件大文件体检。
- **数据迁移**：目录联接方式把软件数据搬到其他盘，软件照常运行、可撤销。
- **虚拟磁盘瘦身**：WSL / Docker 的 vhdx 压缩（官方 fstrim → 关闭 → 压缩流程）。
- **软件卸载与残留清理**：官方卸载通道优先，残留目录与注册表项在备份后处理。
- **风险扫描**：挖矿程序启发式检测（进程 / 网络 / 启动项，可选文件扫描），只读不删除。
- **可回滚**：风险扩展名文件删除前移入同盘快照；系统还原点、注册表导出备份、审计日志留档。

## 使用指南（12 篇）

1. [C 盘清理完整指南](https://ultraclean.cloud/clean-c-drive.html)
2. [D/E/F 数据盘清理](https://ultraclean.cloud/clean-d-drive.html)
3. [内存清理与优化](https://ultraclean.cloud/memory-clean.html)
4. [启动项管理与开机加速](https://ultraclean.cloud/startup-speed.html)
5. [重复文件查找与清理](https://ultraclean.cloud/duplicate-files.html)
6. [大文件与磁盘空间分析](https://ultraclean.cloud/large-files.html)
7. [浏览器缓存清理](https://ultraclean.cloud/browser-cache.html)
8. [数据迁移到其他盘](https://ultraclean.cloud/move-data.html)
9. [WSL / Docker 虚拟磁盘瘦身](https://ultraclean.cloud/wsl-docker-vhdx.html)
10. [挖矿程序与异常占用检测](https://ultraclean.cloud/miner-detect.html)
11. [卸载残留清理](https://ultraclean.cloud/uninstall-cleanup.html)
12. [Windows 自带磁盘清理 vs 专业清理工具](https://ultraclean.cloud/builtin-compare.html)

## 系统要求

Windows 10 / 11 64 位 + WebView2 Runtime。

## 说明与边界

- 软件本身免费；AI 对话需要你自行配置大模型 API Key，费用直接付给模型服务商。
- 不配置 Key 时进入离线演示模式，界面、流程与报告仍可查看。
- 清理类操作先只读扫描给出可释放量，再由你确认；系统级与高风险操作仅在强力/激进档并需显式选择。
- 本仓库只做产品介绍与资料索引，**不包含源码**；请从官网下载，并用官网公布的 SHA-256 校验安装包完整性。

## 更新记录

见 [CHANGELOG.md](./CHANGELOG.md) 或官网 https://ultraclean.cloud/changelog.html
