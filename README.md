# aliyun-publish skill

一键将本地 HTML 文件发布到阿里云 ECS，通过 OpenResty 对外提供 HTTP 访问。

## 功能

- 自动上传本地 HTML 文件（支持单文件、多文件、整个目录）
- 自动检查并创建 Nginx 站点配置
- 自动重载 OpenResty，无需手动操作
- 发布完成后返回可访问的完整 URL

## 服务器环境

| 项目 | 值 |
|------|----|
| 公网 IP | `8.138.40.155` |
| 域名 | `wppmd.xyz` |
| Web 服务 | OpenResty（Docker 容器，1Panel 管理） |
| SSH 别名 | `aliyun-ecs` |

## 文件说明

| 文件 | 说明 |
|------|------|
| `SKILL.md` | Skill 主体，含完整发布流程和配置 |
| `settings.json` | 服务器配置与已发布页面记录 |

## 安装到 Claude Code

```bash
cp -r . ~/.claude/skills/aliyun-publish
```

## 触发方式

在 Claude Code 中直接描述意图即可触发：

- "发布这个 HTML 到服务器"
- "把 FTE 目录上传发布"
- "deploy this report"
- "上传网页"

## 已发布页面

| 页面 | URL |
|------|-----|
| FTE 决策报告 | http://wppmd.xyz/fte/fte_superiority_0501_0517_decision_report.html |
| FTE 品类汇总 | http://wppmd.xyz/fte/fte_superiority_0501_0517_category_summary.html |
| Skill 指南 | http://wppmd.xyz/skills/skill-guide.html |
