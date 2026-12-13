# 待办

- [x] 经用户确认后推送上游同步到个人 fork，并检查触发的 Actions 日志：运行 `49082494174` 成功执行，但签到失败。
- [x] 用户已自行更新 `GLADOS_COOKIES`；运行 `49109263680` 确认命中 `glados-facility.com` 登录状态，但服务端要求 Turnstile 并返回 `code=6, Bot check-in is not allowed.`，Actions 纯 HTTP 版仍失败。
- [ ] 若需自动签到，在用户确认扩展权限后，按上游说明于本机已登录浏览器安装和验证扩展；浏览器必须在签到时运行。不要在仓库、日志或聊天中发送凭据明文。
- [ ] 上游 `extension/test-docs.js` 读取未跟踪的 `release-notes.md`，当前仓库直接运行会报 `ENOENT`；确认其预期测试输入或修正测试。
