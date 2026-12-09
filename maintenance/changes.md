# 当前定制与验证范围

## Udiskie 0.1.3（2026-12-09）

按用户决定，将功能收敛为 PR #1248 的最小修复（提交 `475d13837d27dbd03cb554e44b5ac13c4ddf64ea`）：

- Eject 仅在 `isEjectable` 为真时显示，Power Off 仅在 `isDetachable` 为真时显示；保留原按钮样式和处理函数。
- 服务在调用 `udiskie-info` / `udiskie-mount` / `udiskie-umount` 时前置 `LC_ALL=C LANGUAGE=C`，绕过 `udiskie 2.6.2` 简体中文翻译将 Python logging 格式串 `%(message)s` 误翻为 `%(信息)s` 导致的 `KeyError` 日志崩溃，并保持英文 `stderr` 以供 `cleanError()` 解析。
- 其余服务命令参数、超时和 README 恢复上游基线。撤回统一安全移除、串行操作锁、额外能力查询、持久路径和无关颜色修改。
- 保留 53 个简体中文翻译键，删除旧功能独有的 4 个键；英文、西班牙文恢复上游。
- 上游基线 SHA 仍保持原值，PR 补丁来源单独记录，不把未合入的 PR 记为上游基线。
- PR 精简版已在 Niri 验证 T7 Shield 隐藏 Eject、保留 Power Off，另一台支持两种能力的设备显示两个按钮；实际弹出/断电未作为此次界面验证内容。
- 当前中文版本的现有 `make test` 全部通过；Niri 实际面板已确认显示中文，T7 Shield 仍隐藏 Eject、保留 Power Off。
- 在真实设备（Ventoy U 盘 `/dev/sde`）复现并确认：中文 locale 下 `udiskie 2.6.2` 的 `zh_CN` 翻译会导致 `KeyError: '信息'` 日志崩溃；前置 `LC_ALL=C LANGUAGE=C` 后可正常显示真实英文报错（如 `Cannot eject drive in use: Device /dev/sde1 is mounted`），卸载 `/dev/sde1` 后 `udiskie-umount -e /dev/sde` 正常弹出。
- 现有 `make -C udiskie test` 全部通过（翻译检查、Noctalia v5.6.0 lint、官方清单校验、`git diff --check`）。

以下 0.1.2 记录为历史状态，其中复杂移除流程已撤回。

## Udiskie 0.1.2（2026-11-01）

基于上游 0.1.1，保留 `aristides/udiskie`，原作者 aristides、MIT 许可证。运行文件从本机已部署定制版迁入，未改变设备操作逻辑。

- 根据设备能力显示安全移除；分区保留明确的卸载按钮。
- 先重新查询设备能力，再递归卸载；成功后才弹出或断电。
- 插件内设备变更串行执行，超时或失败后不自动重试；尽可能使用持久设备路径。
- 旧 eject/detach IPC 保留明确语义，增加能力检查和卸载前置步骤。
- 保留简体中文和西班牙文补充，以及错误页颜色修正。
- 通用修复见 [Issue #1247](https://github.com/noctalia-dev/community-plugins/issues/1247) 和 [Draft PR #1248](https://github.com/noctalia-dev/community-plugins/pull/1248)。上游 PR 的非英文改动已拆除，自用源仍保留。

现有翻译检查、Noctalia lint 和上游清单校验通过；此前已验证 Niri 上服务加载与面板打开。源码与迁移后的运行副本做一致性检查。未新增测试代码。

仍待真实设备验收：卸载与断电、多分区忙碌、LUKS、可弹出介质、无分区文件系统、长时间卸载、操作期间拔插。仓库迁移不触发设备操作，也不构成这些场景的验收。thumbnail.webp 沿用上游，尚未随新界面更新。

## 工具来源

`.github/workflows/scripts/` 下两个 Python 工具原样来自来源记录中的上游提交。`udiskie/tests/check_translations.py` 和插件 Makefile 是已有上游文件，未新增测试实现。新增 `scripts/` 仅负责同步准备及索引生成入口。
