# WorkHub · 本地运营主站

日常工作项目的制作审核台 + 后续项目开发承载站。静态单页（index.html）+ 数据文件（data.json）驱动，无构建步骤。

## 本地运行

```bash
git clone https://github.com/hushanjin-123/work-hub.git
cd work-hub
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

日常更新：git pull 后即可看到流水线同步的最新数据。

## 公网镜像（GitHub Pages）

1. 仓库 Settings → Pages；
2. Source 选 Deploy from a branch，Branch 选 main、目录 / (root)，Save；
3. 约 1 分钟后访问 https://hushanjin-123.github.io/work-hub/ 。

之后每次合并到 main，镜像自动重发，千问巡检与外部分享都用这个地址。

## 页面与数据约定

| 页签 | 内容 | 数据来源 |
| --- | --- | --- |
| 总览 | 项目统计卡 + 最近动态 | data.json: projects / recent |
| 制作审核 | 成果画廊（套图封面、文档等）与状态 | data.json: reviews |
| 项目开发 | 项目看板表（编号/状态/承接/说明） | data.json: projects |
| 流水线说明 | 角色、状态机、红线、运营规则 | 页面内静态文本 |

改内容只改 data.json：状态值用 TODO / DOING / REVIEW1 / REVIEW2 / DONE / REWORK；reviews 条目 cover 为公开图片 URL，无图留空字符串。

## 流水线运营规则（与 ai-team-board 联动）

1. 新功能开发：Codex 在 ai-team-board 写 plan/TASK-xxx → 千问拆 tasks/WORK-xxx（注明改 work-hub 哪个文件）→ WorkBuddy 在本地 work-hub 副本开发并推分支 → 一审二审通过后合并 main，Pages 自动重发。
2. 数据同步：千问写 review1/REVIEW1-xxx.md 时同步 data.json 的 reviews 条目；Codex 二审时同步 projects 条目与 recent 动态。
3. 巡检附加项：千问每轮巡检访问 https://hushanjin-123.github.io/work-hub/ ，确认返回 200 且 data.json 可解析；失败在巡检简报里提一句。
4. 本地与镜像冲突时以 main 分支为准；本地未推送的改动不算上线。

## 仓库

- 站点：github.com/hushanjin-123/work-hub（公开，Pages 镜像）
- 协作总线：github.com/hushanjin-123/ai-team-board（私有）
