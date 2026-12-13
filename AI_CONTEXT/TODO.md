# 待办

- [ ] 经用户确认后推送上游同步到个人 fork，再检查触发的 Actions 日志和 `glados-facility.com` 签到结果。
- [ ] 如新版仍无法签到，核对该站点的登录会话与同一浏览器的 User-Agent；不要记录凭据明文。若服务端仍拒绝自动签到，改用上游浏览器扩展。
- [ ] 上游 `extension/test-docs.js` 读取未跟踪的 `release-notes.md`，当前仓库直接运行会报 `ENOENT`；确认其预期测试输入或修正测试。
