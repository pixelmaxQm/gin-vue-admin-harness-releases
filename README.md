<div align="center">
  <h1>GVA Harness</h1>
  <p><strong>gin-vue-admin 官方桌面端 AI 业务操作工作台</strong></p>
  <p>
    <a href="https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/pixelmaxQm/gin-vue-admin-harness-releases?label=Latest%20Release&color=2d66d9" alt="Latest Release" />
    </a>
    <a href="https://www.gin-vue-admin.com">
      <img src="https://img.shields.io/badge/Docs-gin--vue--admin.com-10b981" alt="Docs" />
    </a>
    <a href="https://vip.gin-vue-admin.com">
      <img src="https://img.shields.io/badge/Demo-授权版演示站-f59e0b" alt="Demo" />
    </a>
    <a href="https://plugin.gin-vue-admin.com/license">
      <img src="https://img.shields.io/badge/License-购买商业授权-d97706" alt="License" />
    </a>
  </p>
</div>

---

## 简介

**GVA Harness** 是 [gin-vue-admin](https://www.gin-vue-admin.com) 官方推出的桌面端 AI 业务工作台：

- **GVA 后台** 负责权限管控、数据治理与人工精细化管理；
- **GVA Harness** 作为面向业务人员、运营与开发者的纯 AI 操作入口，登录 GVA 账号后即可通过 **渐进式 MCP** 自动发现当前角色被授权的业务接口，用自然语言安全完成数据查询、报表分析、表单录入与批量运营任务。

> 本仓库仅用于分发官方预编译二进制安装包、发布版本说明与收集用户反馈，不包含客户端源码。如需企业私有化品牌定制与完整源码，请前往 [GVA 商业授权](https://plugin.gin-vue-admin.com/license)。

---

## 下载安装

- **自动识别系统一键下载页**：[https://pixelmaxqm.github.io/gin-vue-admin-harness-releases/](https://pixelmaxqm.github.io/gin-vue-admin-harness-releases/)（附加 `?auto=1` 可打开即自动触发对应系统下载）
- **全部历史版本与校验文件**：[Releases 页面](https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/releases/latest)

以下为**永久有效直链**（每次发版自动指向最新版本，无需替换链接）：

| 平台 | 架构 | 永久最新直链 |
| :--- | :--- | :--- |
| **macOS** | Apple Silicon（M1 / M2 / M3 / M4） | [GVA-Harness-mac-arm64.dmg](https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/releases/latest/download/GVA-Harness-mac-arm64.dmg) |
| **macOS** | Intel | [GVA-Harness-mac-x64.dmg](https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/releases/latest/download/GVA-Harness-mac-x64.dmg) |
| **Windows** | 64 位（x64） | [GVA-Harness-win-x64.exe](https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/releases/latest/download/GVA-Harness-win-x64.exe) |
| **Linux** | 64 位（x64） | [GVA-Harness-linux-x64.AppImage](https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/releases/latest/download/GVA-Harness-linux-x64.AppImage) |

每个版本均附带 `SHA256SUMS.txt` 校验文件，可用于核对安装包完整性。

> **macOS 首次打开提示说明**：若下载未公证测试版时系统提示“无法验证开发者”或“已损坏”，请先拖入「应用程序」目录后在终端执行一次：
> ```bash
> xattr -cr "/Applications/GVA Harness.app"
> ```

---

## 核心特性

- **渐进式 MCP 能力发现**：无需手动编排工具，登录 GVA 后自动按当前角色权限过滤可见业务模块与接口，并附带 Swagger 参数校验与自纠偏闭环。
- **分级风控与审批审计**：只读查询自动放行，写操作 / 破坏性操作弹出可视化审批确认卡片，完整记录本地调用审计日志。
- **多环境档案隔离**：支持开发 / 预发 / 生产多环境快速切换，凭据独立加密存储于系统钥匙串，生产环境常驻红色安全警示条。
- **多模型渠道与本地工作区**：支持 OpenAI、Anthropic、Gemini、DeepSeek、Ollama 及各类聚合网关；支持对话级受控工作文件夹、图表渲染与表格一键导出 CSV / Excel。
- **技能与扩展生态**：支持运营 SOP Skill、全局规范 Rules、GVA 技能市场一键安装、外部 MCP 工具接入、受控浏览器/桌面操控与本地定时巡检。

---

## 开源社区版 vs 商业授权版

GVA Harness 安装包同时兼容 **GVA 开源社区版** 与 **GVA 商业授权版**，登录后自动识别服务端能力：

| 能力维度 | 连接 GVA 开源社区版 | 连接 GVA 商业授权版 |
| :--- | :---: | :---: |
| 渐进式 MCP 发现与参数自纠偏 | ✅ | ✅ |
| 本地自配模型渠道（BYOK）与 AI 对话工作台 | ✅ | ✅ |
| 单角色 Casbin 权限过滤与写操作审批 | ✅ | ✅ |
| **企业加密托管 LLM 渠道（服务端代理，客户端零接触 Key）** | — | ✅ |
| **按用户 / 部门 / 角色 / 全员自动下发模型、Skill 与运营规范** | — | ✅ |
| **多角色权限并集（`multiRole`）与权限组版本发布 / 回滚** | — | ✅ |
| **行级 DataScope 数据权限隔离（自动按部门/本人范围过滤）** | — | ✅ |
| **API 精细风险注解治理与一次性安全票据一键免登后台** | — | ✅ |
| **无对话品牌水印 + 完整客户端与后端商业源码授权** | — | ✅ |

- 在线体验授权版：[https://vip.gin-vue-admin.com](https://vip.gin-vue-admin.com)
- 了解并购买商业授权：[https://plugin.gin-vue-admin.com/license](https://plugin.gin-vue-admin.com/license)

---

## 快速上手

1. **准备 GVA 后端**
   - 启动 GVA 主服务（默认端口 `8888`）及独立 MCP 服务（默认 `http://127.0.0.1:8889/mcp`；开源版请使用已包含渐进式 MCP 能力的最新版 `gin-vue-admin`）。
2. **连接并登录**
   - 打开 **GVA Harness**，填写 GVA 后台 API 地址（非本机地址强制要求 `HTTPS`），使用 GVA 账号密码或管理员签发的 API Token 登录。
3. **配置模型并开始使用**
   - **连接开源版**：点击「多渠道与模型设置」配置你的模型 API Key 或本地 Ollama；
   - **连接授权版**：登录即自动同步管理员下发的企业托管模型与基础运营技能，零配置开箱即用。

---

## 问题反馈与交流

- **Bug 反馈 / 功能建议**：请直接在本仓库提交 [GitHub Issue](https://github.com/pixelmaxQm/gin-vue-admin-harness-releases/issues)
- **官方文档**：[https://www.gin-vue-admin.com](https://www.gin-vue-admin.com)
- **插件与技能市场**：[https://plugin.gin-vue-admin.com](https://plugin.gin-vue-admin.com)
- **交流社区**：[https://support.qq.com/products/371961](https://support.qq.com/products/371961)
