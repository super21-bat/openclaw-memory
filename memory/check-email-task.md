# 任务指令

## 检查邮箱
当收到 "检查邮箱" 消息时：
1. 运行: `gog gmail search "newer_than:2h is:unread" --max 10 --json`
2. 如果有新邮件，使用 cron add 创建任务立即发送邮件摘要到 QQ：
   - `--name "邮箱摘要"`
   - `--at "+10s"` 或直接让 AI 回复
   - 注意：message 工具对 qqbot 通道有兼容性问题（报错 "to required"）
   - **备用方案**：让 AI 在当前会话直接回复（因为当前就是 QQ 私聊会话）

## 当前状态
- 2026-03-13: message 工具发送 QQ 消息失败，需要进一步调试
- cron add --announce 方式可以正常发送消息到 QQ
