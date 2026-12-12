# TODO

- [ ] 清理代码注释、测试与 README 中的非中性项目名和示例变量名，统一改为通用表述（出处：`internal/server/server.go:3,103`、`internal/server/server_test.go:107`、`internal/feishu/client.go:4,36-37`、`internal/feishu/client_test.go:114`、`README.md:9`）
- [ ] 加固 `inbox.json` 与 `spool.json` 持久化并避免启动阻断：写入前补充 `fsync`，启动读取损坏 JSON 时备份为 `.corrupt` 并以空状态降级启动（出处：`internal/inbox/inbox.go:49-51,128-147`、`internal/spool/spool.go:63-65,98-117`）
- [ ] 为重试队列 `RetryDue` 增加单轮处理上限、循环内 `ctx.Err()` 退出检查及单条发送超时兜底，避免队列积压叠加超时拖慢整轮重试或阻塞退出（出处：`internal/spool/spool.go:131-134`）
- [ ] 支持调用方/接收方 token 清单热重载（SIGHUP 或独立配置文件）（待定）：减少增删调用方时的容器重启与长轮询中断（出处：`cmd/pushme/main.go:146-156`）
