# Skill Family 文档工具公开站点

不用维护前端工程：直接把 Markdown 编译为三栏响应式静态文档站，并在写盘与发版前自动拦截隐私泄漏、死链、目录漂移与窄屏破版。

![Skill Family 文档站从 Markdown 创作、写盘前安全拦截到静态发布的完整工作流](assets/diagrams/workflow.svg)

## 快速访问与本地预览

- **在线阅读**：<https://ifoohoo.github.io/skill-family-doc-render-site/>（直接浏览网页，无需安装 CLI）
- **本地只读预览**（克隆公开站点仓库后在目录根执行）：

```sh
python3 -m http.server 8000
```

## 站点章节导览

<!-- doc-render:toc:start -->
### 开始

- [用 Markdown 生成公开技术文档站](https://ifoohoo.github.io/skill-family-doc-render-site/index.html)：面向 AI 技能族与命令行工具开发者：不用维护前端工程，直接把 Markdown 编译为三栏响应式静态文档站，并在发布前拦截隐私泄漏、死链和窄屏溢出。
- [快速上手：三分钟上线你的第一座文档站](https://ifoohoo.github.io/skill-family-doc-render-site/quickstart.html)：在五大主流 AI 编程宿主安装插件，发一条提示词完成配置与首版构建，并在本地预览生成的静态站点。

### 核心指南

- [页面组织与六大原生组件指南](https://ifoohoo.github.io/skill-family-doc-render-site/components-and-authoring.html)：一份自带真实渲染效果的写作手册：多宿主联动标签、AI 提示词卡片、语法高亮代码块、序号步骤流、导览卡片、目录树、四色提示框与安全图表内嵌。
- [日常增量更新与发版防泄漏保护](https://ifoohoo.github.io/skill-family-doc-render-site/update-and-gates.html)：功能改了以后怎样让 AI 只更新受影响章节，以及如何通过写盘前安全拦截与发版前只读 CLI 检查防住本机路径、密钥、死链和窄屏破版。

### 参考

- [CLI 命令、配置文件与常见排障](https://ifoohoo.github.io/skill-family-doc-render-site/cli-and-config.html)：skill-family-doc-render 完整命令行参数、退出码、public-release.json 与 pages.json 字段说明，以及常见报错处理办法。
<!-- doc-render:toc:end -->

<details>
<summary>维护与发布说明（仅面向仓库维护者）</summary>

本站由源工作区 `docs/public/site/pages.json` 与同名 `<id>.md` 通过内置 `modern` 模板编译生成，请回到源工作区修改 Markdown 并重渲，不要手改生成的 HTML。所有页面与主题资源均使用相对路径并附带内容 SHA-256 指纹（`?v=<hash8>`），不依赖前端打包器或外部 CDN。

维护者在准备发布前可先运行只读帮助命令核对参数：

```sh
npx release-skill@0.9.32 help --json
```

<!-- release-skill:capability:safe-first-command -->
> **安全起点：** `npx release-skill@0.9.32 help --json` 只打印命令行帮助，不触发构建或远端写入。日常检查站点一致性时，请在源工作区运行只读命令 `npm run check:release-docs`。

<!-- release-skill:capability:external-write-boundary -->
> **外部写入边界：** 正式发布会更新 `ifoohoo/skill-family-doc-render-site` 的分支、标签与 GitHub Release，首次上线还会涉及 GitHub Pages 设置。创建远端仓库、批准冻结计划、执行发布与调整 Pages 配置均须取得当次任务的明确授权。

- **三单元联合发布**：通过同一份生产计划联合发布 `skill-family-doc-render`、`skill-family-docs` 与 `workspace-site`；冻结前先对齐版本源、刷新覆盖快照并跑通 `npm run verify`，批准前将冻结 tarball 安装到临时目录执行只读 `--check-project`，发布中断停在 `PARTIAL` 时使用 `release-skill reconcile` 续跑恢复再运行 `verify`。
- **常见排查**：`GATE_FAILED` 按 `check:release-docs` 报错回到源工作区修复；本地预览缺样式时确认通过只读 HTTP 服务访问且 `assets/` 完整存在。

</details>

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
