# 项目总表 · PROJECTS_REGISTRY

中央管控库。Cooper 维护总表，DSH 维护各项目黑板。分级：A 主力独立库+五件套+_hq/；B 轻量占一行或三件套；C 废弃封存。

| 项目 | 等级 | 状态 | 仓库 | 当前阶段 | Pending 指令 | 最后推送 | 卡点/需 Sato 拍板 | 下一步 |
|---|---|---|---|---|---|---|---|---|
| 余量 | A | ACTIVE | kwisazt629-pixel/Yuliang | v95a，下一步 v96 | 0 | 待巡检 | 试用链接未供、token 轮换未确认 | DSH 按施工单做 v96 |
| 骑行直播 AI 旁白 | A | ACTIVE | kwisazt629-pixel/riding-narrator | 第一层 20%，验收 5/22（WO 加入分母） | 0（DIR-20261213-01 已 ACK 合并，cd3182c） | 2026-12-13 23:22 | WO-1 CER 实测未做 | DSH 做 WO-1，Sato 实测反馈后放行 WO-2 |
| DSH 本地其他项目 | 待盘点 | UNKNOWN | 手机本地 workspace | 未盘点 | - | - | 黑盒 | 全局盘点施工单扫描后分级 |

巡检信号：pushed_at、pending 数量、HANDOFF 一致性、session_clean_exit。红警即报，黄警每日汇总，绿静默。

## 分级定案（2026-12-14 Sato 拍板）

Tier A：Yuliang（ai-jizhang 并入备注，本地 1 条未 push 待推）、riding-narrator。
Tier B：AI记忆库-存档系统、本地配送、求职陪跑、电摩改装件、万事达卡/Gemini会员、dsh-workbuddy-ppt-local。
Tier C：xinsong、dsh-preset-save-flow、workbuddy-ppt-test、PPT-在线文档急单、骑行直播AI旁白-旧版本、起标题插件 session-title、花费插件 local-cost-meter、需求收集组件、回复内提问。

记忆治理：后台记忆无关闭/过滤开关，死守 6K 警戒 / 8K 红线，冷备后出 Diff 审批单 Sato 批。
