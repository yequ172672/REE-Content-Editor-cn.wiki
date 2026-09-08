# 中文 Wiki 仓库指南

## Key Files

| File | Purpose |
| --- | --- |
| Home.md | 中文 Wiki 主页与页面目录 |
| _Sidebar.md | GitHub Wiki 中文导航 |
| _Footer.md | 上游来源、翻译基准与范围说明 |
| AI-Navigation.md | AI 导航地图说明 |
| Animation-tools.md | 动画导入、导出与重定向说明 |
| Chains.md | 链物理文件说明 |
| Common-issues.md | 常见问题排查 |
| Lua-API.md | Lua API、宏与脚本示例 |
| Mesh-editing.md | 网格查看、导入/导出与命名方案 |
| RCOL-Request-set-colliders.md | RCOL 请求集合碰撞体说明 |
| Scene-editing.md | 场景编辑流程 |
| TODOs.md | 上游 TODO 与开发笔记的中文翻译 |

## 维护注意

- 这是独立的 Wiki clone；不要修改主项目 `D:\CODE\REE-Content-Editor`。
- 翻译时保留代码块、示例代码、图片 URL、文件路径、技术标识和外部参考链接。
- 上游 Wiki 内部链接使用用户分叉 `https://github.com/yequ172672/REE-Content-Editor-cn/wiki/` 对应的英文 slug。
- UI 名称保留英文，并在正文首次出现处补充简体中文说明。
- TODOs.md 记录上游待办和开发笔记，不把内容表述为本分叉承诺。
- 结构变更时同步更新本文件；发布前运行 `.git/verify_wiki.py` 并人工检查中文锚点和链接。
