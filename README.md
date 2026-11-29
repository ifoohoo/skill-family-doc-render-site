# Skill Family 文档工具公开站点

本目录保存公开仓库 `ifoohoo/skill-family-doc-render-site` 的站点源码与静态渲染产物，集中介绍 `skill-family-docs` 五宿主插件与 `skill-family-doc-render` 渲染包的快速上手、六类原生文档组件、日常增量维护、发版防泄漏检查与配置参考。读者直接浏览网页即可，无需安装命令行工具。

在线访问地址：<https://ifoohoo.github.io/skill-family-doc-render-site/>

## 本地浏览与只读检查

直接在浏览器打开 `rendered/index.html`（公开站点仓库根目录下为 `index.html`）即可阅读。若想在本地复现与 GitHub Pages 一致的静态服务行为，可在公开目录上一级启动只读 HTTP 服务：

```sh
python3 -m http.server 8000
```

所有页面与 `modern` 主题资源均采用相对路径并附带内容 SHA-256 指纹（`?v=<hash8>`），不依赖前端打包器、外部 CDN 或远程字体。维护者在准备发布或核对门禁参数前，可在源工作区先运行只读帮助命令查看当前 `release-skill` 选项：

```sh
npx release-skill@0.9.32 help --json
```

<!-- release-skill:capability:safe-first-command -->
> **安全起点：** `npx release-skill@0.9.32 help --json` 只打印命令行帮助，不触发构建或远端写入。日常检查站点一致性时，请在源工作区运行只读命令 `npm run check:release-docs`。

<!-- release-skill:capability:external-write-boundary -->
> **外部写入边界：** 正式发布会更新 `ifoohoo/skill-family-doc-render-site` 的分支、标签与 GitHub Release，首次上线还会涉及 GitHub Pages 设置。创建远端仓库、批准冻结计划、执行发布与调整 Pages 配置均须取得当次任务的明确授权。

## 维护与三单元联合发布流程

站点正文由源工作区 `docs/public/site/pages.json` 与同名 `<id>.md` 编译生成，HTML 页面、样式表、搜索脚本和图标均来自内置 `modern` 模板。公开站点仓库只接收 `rendered/` 静态产物、渲染基线、本说明与许可证；如需改动文字或链接，请回到源工作区编辑 Markdown 并重新渲染，不要直接手改生成的 HTML。

本工作区默认通过同一份生产计划联合发布 `skill-family-doc-render`、`skill-family-docs` 与 `workspace-site` 三个单元：

1. **冻结前对齐**：在源工作区用 `skill-family-docs-build-site` 核实代码与命令行事实，经 `agent-method-registry` 解析 `humanize-rewrite`（默认采用 `shuorenhua`）完成自然中文定稿与外部读者通读，刷新覆盖快照并重新渲染站点，同步三处版本源（本地源版本见 `docs/public/release.json`，线上已发布版本以公开仓库与官方 Release 为准），确认 `npm run verify` 全量通过。
2. **批准前隔离复验**：`prepare` 冻结 tarball、站点快照与 Git 制品后，将冻结的渲染器 tarball 安装到独立临时目录，对源工作区运行只读 `--check-project`；一旦发现输入漂移、摘要不匹配或门禁报错，立即停止，不批准该计划。
3. **发布与恢复**：批准后按同一计划执行 `publish`；若中途部分成功，先通过 `release-skill reconcile` 按既有收据续跑恢复，再运行 `verify` 核对 npm registry 摘要与隔离安装结果。

## 常见故障排查

- **发布准备门禁失败（`GATE_FAILED`）**：查看 `check:release-docs` 报错指出的具体环节（制品版本锁、公开配置同步、覆盖快照、渲染基线、站内死链、多视口版面溢出或过时限制词），回到源工作区修复后重新检查。
- **发布中断停在 `PARTIAL` 状态**：使用空 npm 缓存运行 `release-skill reconcile` 续跑恢复，随后执行 `verify`；切勿强推覆盖远端分支或删除已发布的标签。
- **本地预览缺少样式**：确认 `index.html` 与 `assets/theme.css`、`assets/site.js`、`assets/search-index.json`、`assets/mark.svg` 位于同一生成目录，并通过只读 HTTP 服务访问，避免使用会向正式 HTML 注入随机属性的预览工具。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
