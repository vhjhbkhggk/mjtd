# termlinker - 技术资源与工具导航聚合器

termlinker 是一个面向开发者和系统管理员的轻量级技术资源导航工具，用于聚合、分类和快速访问各类实用网站与在线服务。项目定位为“技术外链的集中管理仓库”，帮助用户避免收藏夹混乱、遗忘优质资源的问题，尤其适合需要频繁查阅特定工具站、小型服务商或自托管面板的团队和个人。

通过 termlinker，你可以将分散的技术资源（如文件处理工具、域名注册商、业务展示页等）以清晰结构组织起来，并提供可复用的导航页模板。项目本身不存储任何用户数据，仅作为高质量外部链接的编目系统运行。

## 功能概览

- **资源分类管理**：支持将 URL 按服务类型、使用频率或业务模块划分到不同类别，便于后续检索。
- **裸域名直链输出**：严格保留原始 URL 格式，不自动补全协议或 www 前缀，满足特定系统对接或防火墙规则要求。
- **静态导航页生成**：基于 Markdown 配置自动生成纯 HTML 导航索引页，适合部署在 Nginx、Caddy 或 GitHub Pages 上。
- **多批次资源支持**：专为处理第 118/136 批这类分批导入的外链设计，支持批量校验和去重。
- **命令行交互模式**：提供 termlinker add、termlinker list、termlinker verify 三个子命令，用于管理链接库。
- **依赖自检系统**：启动前自动扫描表格中的必需依赖，并输出缺失项报告。
- **ASCII 树状结构导出**：可将当前链接库的目录结构以注释树形式输出至 README 或日志文件。
- **零数据库设计**：所有链接库存储于纯文本 JSON 或 YAML 文件中，可直接 Git 版本化管理。

## 应用场景

1. **个人开发环境初始化**：在新装的工作站上批量导入常用技术站点（如文件重命名工具、小型托管面板地址），通过 termlinker 一键验证可达性。
2. **团队共享资源清单**：运维团队将内部依赖的管理后台地址（如 drootylimited.com）集中托管，避免人员变动导致链接丢失。
3. **自动化脚本集成**：CI/CD 流水线使用 termlinker verify 检查所有外链是否返回有效状态码，避免文档中的死链。
4. **技术文档站点侧边栏**：将 termlinker 生成的导航页嵌入 MkDocs 或 VuePress 的 iframe 中，作为附录资源列表。
5. **端口受限环境适配**：因为 termlinker 不修改裸域名格式（如 huachu56.com），可直接用于仅允许特定域名字段的白名单系统。

## 快速开始

```bash
# 克隆项目仓库
git clone https://github.com/termlinker/termlinker.git
cd termlinker

# 安装依赖（需要 Python 3.9+）
pip install -r requirements.txt

# 运行项目，生成导航页
python termlinker.py build --input links.json --output dist/index.html
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 3.9 或更高 | 核心运行环境，用于解析链接库与生成导航页 |
| pip | 20.0+ | 安装依赖包，如 PyYAML、requests |
| Git | 2.25+ | 克隆仓库与版本控制 |
| requests | 2.25+ | 用于 termlinker verify 子命令的 HTTP 状态检查 |
| PyYAML | 5.4+ | 支持 YAML 格式的链接库（可选，JSON 无需该依赖） |
| 磁盘空间 | 至少 50MB | 存储配置文件和生成的静态页面 |
| 网络 | 任意 | 仅在 verify 和在线预览时需要，离线模式支持本地索引 |
| markdown | 3.3+ | 将 README 内的表格和代码块渲染为 HTML 描述（可选） |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-guide.md | 如何添加第一组外链、如何批量导入、如何自定义分类？ |
| 链接库格式说明 | docs/link-schema.md | JSON / YAML 文件中每个字段的含义是什么？是否需要转义特殊字符？ |
| 批处理工作流 | docs/batch-118.md | 第 118/136 批资源的具体处理步骤、去重规则与状态码预期 |
| 部署指南 | docs/deployment.md | 如何在 Nginx、Caddy、S3 或 GitHub Pages 上托管生成的导航页？ |
| API 参考 | docs/api.md | termlinker 命令行所有子命令、标志参数与退出代码说明 |
| 故障排查 | docs/troubleshooting.md | verify 报错超时、域名解析失败、混合内容警告的解决方法 |

## 资源列表

常用技术工具与业务站点

- huachu56.com
- 018400.com
- drootylimited.com
- file-renamer.com
- irongatestockton.com

## 项目结构

```
termlinker/
├── termlinker.py           # 主入口，解析命令行参数
├── requirements.txt        # Python 依赖列表
├── links.json              # 默认链接库（JSON 格式示例）
├── links.yaml              # 可选的 YAML 格式链接库
├── core/                   # 核心逻辑模块
│   ├── parser.py           # 解析原始 URL 列表，支持裸域名与带协议域名
│   ├── validator.py        # 执行 HTTP/HTTPS 可达性检查（不修改 URL）
│   └── generator.py        # 从链接库生成 HTML 导航页，保留原始域名格式
├── commands/               # 子命令实现
│   ├── add.py              # termlinker add：追加新链接
│   ├── verify.py           # termlinker verify：批量状态码检测
│   └── list.py             # termlinker list：以表格形式输出所有链接
├── templates/              # HTML 输出模板
│   └── nav-template.html   # 可自定义的导航页骨架，包含 CSS 栅格
├── docs/                   # 详细文档章节
│   ├── user-guide.md
│   ├── link-schema.md
│   ├── batch-118.md
│   ├── deployment.md
│   ├── api.md
│   └── troubleshooting.md
├── tests/                  # 单元测试
│   ├── test_parser.py      # 验证 URL 原样保留逻辑
│   ├── test_validator.py   # 模拟网络请求测试
│   └── test_generator.py   # 检查 HTML 输出中的裸域名
└── dist/                   # 生成的静态站点目录（运行后出现）
    └── index.html          # 最终导航首页，包含资源列表中的所有 URL
```

## 贡献指南

1. **Fork 并克隆主仓库**：点击 GitHub 上的 Fork 按钮，然后执行 `git clone https://github.com/你的用户名/termlinker.git`。
2. **创建特性分支**：使用 `git checkout -b feature/资源分类增强` 或 `fix/裸域名保留规则` 等命名，避免直接修改 main 分支。
3. **增加或更新资源**：在 `links.json` 中添加新 URL 时，必须严格保留原始字符串（不补 http://、不去 www.）。若为批量导入（如第 119 批），请一并更新 `docs/batch-119.md` 记录。
4. **通过验证流程**：运行 `python termlinker.py verify --input links.json`，确保所有现存 URL 返回 2xx 或 3xx 状态（对于 huachu56.com 等允许超时或连接拒绝，但必须在验证报告中标注）。
5. **发起 Pull Request**：提交前请执行 `python -m pytest tests/` 确保所有测试通过。在 PR 描述中列出新增或移除的 URL，以及是否影响原有文档导航。

## 常见问题

**问：为什么资源列表中有些 URL 是裸域名（如 huachu56.com），而有些不是？我应该手动添加 http:// 吗？**

答：termlinker 遵循“用户给什么就用什么”的硬性规则。如果原始数据中域名不带协议，说明该站点可能只接受特定端口的非标准访问，或者用户故意不指定以触发系统默认行为。项目不会自动补全，也不会重写。建议通过 `termlinker verify --no-fix` 查看实际可达性，并遵守上游批次（第 118/136 批）的原始记录方式。

**问：运行 verify 时遇到 irongatestockton.com 连接超时，如何解决？**

答：超时通常是目标服务器防火墙规则或 CDN 策略导致。termlinker 的 verify 默认超时 5 秒，你可以使用 `--timeout 10` 增加等待时间。如果仍然超时，请在 `links.json` 中将该条目标记为 `"skip_verify": true`，并在文档注释中说明该站点仅用于内部参考或备用镜像。

**问：能否通过 termlinker 直接访问 drootylimited.com 的管理后台？**

答：termlinker 不代理、不转发、不修改任何 HTTP 请求。它只是一个静态导航工具，生成包含该域名的 HTML 链接。用户点击链接后由浏览器直接发起请求。因此，如果需要访问管理后台，请确保客户端与 drootylimited.com 之间的网络可达，并遵守该站点的访问控制策略。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:39:19
