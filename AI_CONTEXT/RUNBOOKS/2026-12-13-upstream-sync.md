# 2026-12-13 上游同步

## 事实与裁决

- 个人 fork 原先位于 `db801ea`。2026-12-13 的 Actions 仍定时运行，但 `glados.cloud` 返回 `code=6, Bot check-in is not allowed.`，`railgun.info` 返回 `code=-2`，两项均失败。旧代码没有请求 `glados-facility.com`，业务失败仍以 0 退出。
- 原作者 `Devilstore/Glados-Railgun-checkin` 的 `master` 位于 `0cde8d0`，个人 fork 落后 21 个提交且是上游祖先。本地使用 `git merge --ff-only upstream/master` 快进到该提交，未改写上游代码。
- 新版候选域名包含 `glados-facility.com`，并增加 challenge 流程及浏览器扩展。`GLADOS_COOKIES` 仍兼容旧版 `&` 分隔，但更推荐带 `origin` 的 JSON 数组。当前无法读取 GitHub Secret 明文，也未在本地发起带用户凭据的签到。

## 验证

- `python -m py_compile checkin.py logging_config.py`：通过。
- 9 个不依赖发布临时文件的 `extension/test-*.js`：通过。
- `extension/test-docs.js`：失败，缺少仓库忽略的 `release-notes.md`；不能报告为全套测试通过。
- 用户确认后已推送个人 fork 至 `9666cad`。推送触发的 Actions 运行 `49082494174`（2026-12-13 15:34 北京时间）成功执行，但摘要为成功 0、失败 1、重复 0。该运行读取到 1 个旧格式账号，首先在 `glados.cloud` 命中登录状态，未继续探测 `glados-facility.com`；签到 challenge 要求 Turnstile，纯 HTTP 无法完成，随后返回 `code=6, Bot check-in is not allowed.`。工作流绿色只表示脚本正常退出，不表示签到成功。
- 因此，当前 Secret 对 `glados-facility.com` 是否有效仍未知；不能宣称该站点已验证成功。用户需要在自己账号中更新对应站点的 Secret，随后重新验证。不要记录凭据明文。

## 遗留

见 `../TODO.md`。上游 Python/Actions 版遇到 Turnstile 时无法完成验证，浏览器扩展是原作者提供的备选方式。本次未做独立模型审计，不能自宣最终安全。

## 后续验证

- 2026-12-13，用户确认已自行更新 `GLADOS_COOKIES` Secret。本记录不记录或读取 Secret 值。纯文档提交触发的运行 `49109263680` 于北京时间 20:25 完成：成功 0、失败 1；`glados-facility.com` 状态探测命中登录（剩余 11 天），签到 challenge 要求 Turnstile，随后服务端返回 `code=6, Bot check-in is not allowed.`。因此域名与 Cookie 已正确配置，Actions 纯 HTTP 版仍无法签到。
- 用户已在已登录浏览器的站点页面看到 “Done for today”，积分历史有当日 `checkin +2`；这证明当天已签到，不证明 Actions 自动签到成功。后续若需无人值守自动签到，需改为上游浏览器扩展方案并验证，且浏览器需保持运行。
