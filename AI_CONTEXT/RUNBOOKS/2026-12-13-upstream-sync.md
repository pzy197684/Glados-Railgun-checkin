# 2026-12-13 上游同步

## 事实与裁决

- 个人 fork 原先位于 `db801ea`。2026-12-13 的 Actions 仍定时运行，但 `glados.cloud` 返回 `code=6, Bot check-in is not allowed.`，`railgun.info` 返回 `code=-2`，两项均失败。旧代码没有请求 `glados-facility.com`，业务失败仍以 0 退出。
- 原作者 `Devilstore/Glados-Railgun-checkin` 的 `master` 位于 `0cde8d0`，个人 fork 落后 21 个提交且是上游祖先。本地使用 `git merge --ff-only upstream/master` 快进到该提交，未改写上游代码。
- 新版候选域名包含 `glados-facility.com`，并增加 challenge 流程及浏览器扩展。`GLADOS_COOKIES` 仍兼容旧版 `&` 分隔，但更推荐带 `origin` 的 JSON 数组。当前无法读取 GitHub Secret 明文，也未在本地发起带用户凭据的签到。

## 验证

- `python -m py_compile checkin.py logging_config.py`：通过。
- 9 个不依赖发布临时文件的 `extension/test-*.js`：通过。
- `extension/test-docs.js`：失败，缺少仓库忽略的 `release-notes.md`；不能报告为全套测试通过。
- 尚未推送个人 fork，也尚未完成真实账号签到验证。

## 遗留

见 `../TODO.md`。代码 push 按全局规则需用户单独确认；推送后的工作流会尝试实际签到。
