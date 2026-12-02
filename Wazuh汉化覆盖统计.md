# Wazuh v4 汉化覆盖情况

下面这些数字就是脚本里词条的来历：界面文案是从 v4 的 14 个目录里一个文件一个文件扫出来的（`_harvest2.json`），规则和策略说明取自服务端 ruleset（`_texts.json`）。

| 目录 | 说明 | 文件数 | 可译文案 | 已覆盖 | 覆盖率 |
|---|---|---|---|---|---|
| `plugins/wazuh` | Wazuh 主插件 | 161 | 3493 | 3493 | 100.0% |
| `plugins/wazuhCore` | Wazuh 核心 | 29 | 235 | 235 | 100.0% |
| `plugins/wazuhCheckUpdates` | 检查更新 | 30 | 237 | 237 | 100.0% |
| `plugins/securityDashboards` | 安全 | 46 | 669 | 669 | 100.0% |
| `plugins/indexManagementDashboards` | 索引管理 | 56 | 1081 | 1081 | 100.0% |
| `plugins/alertingDashboards` | 告警 | 54 | 2361 | 2361 | 100.0% |
| `plugins/notificationsDashboards` | 通知 | 27 | 514 | 514 | 100.0% |
| `plugins/customImportMapDashboards` | 地图 | 53 | 1588 | 1588 | 100.0% |
| `plugins/ganttChartDashboards` | 甘特图 | 13 | 1627 | 1627 | 100.0% |
| `plugins/anomalyDetectionDashboards` | 异常检测 | 52 | 3418 | 3418 | 100.0% |
| `plugins/reportsDashboards` | 报表 | 41 | 620 | 620 | 100.0% |
| `src/plugins` | 内核插件 | 1488 | 3831 | 3831 | 100.0% |
| `src/core` | 内核 core | 382 | 337 | 337 | 100.0% |
| `src/legacy` | 内核 legacy | 44 | 17 | 17 | 100.0% |
| **合计** | — | 2476 | 20028 | 20028 | 100.0% |

按这张表算，扫出来的 20028 条界面文案全进了脚本，覆盖率 100%。规则和策略说明 4811 条，也是全部翻完。

脚本里分两段存词条：UI 段 14825 条，RULES 段 4811 条。
