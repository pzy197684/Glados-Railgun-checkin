# 待办

- [x] 经用户确认后推送上游同步到个人 fork，并检查触发的 Actions 日志：运行 `49082494174` 成功执行，但签到失败。
- [ ] 用户在自己的仓库 Secret 中把 `GLADOS_COOKIES` 改为包含 `origin: glados-facility.com`、该站点完整 Cookie 与同一浏览器 User-Agent 的 JSON 账号配置，然后重跑；不要在仓库、日志或聊天中发送凭据明文。注意若该站要求 Turnstile，Actions 纯 HTTP 版仍可能失败。
- [ ] 若服务端继续拒绝自动签到，按上游说明使用浏览器扩展并在本机已登录浏览器中验证。
- [ ] 上游 `extension/test-docs.js` 读取未跟踪的 `release-notes.md`，当前仓库直接运行会报 `ENOENT`；确认其预期测试输入或修正测试。
