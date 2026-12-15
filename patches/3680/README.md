# DS Bot 原生单聊候选补丁 · [上游 #3680](https://github.com/ccch1mneyyy/dsh-Go/issues/3680)

供维护者评估的 AI 辅助实现，不是官方版本或 APK。基于 v1.9.2 (`a043d6df6afbe773ac643c2e166096b5beec5675`)。这是**补丁存放分支**，请勿直接合并该分支。三个片段相互依赖，请一起应用到独立的干净工作树，再按需拆分、审查。没有修改后端、引擎权限或签名。

在上游仓库根目录，先查看补丁，再检查并应用：

```sh
git fetch https://github.com/alanxiaofeifei/dsh-Go.git refs/heads/patches/ds-bot-native-3680
p=$(mktemp) || exit 1
git show FETCH_HEAD:patches/3680/01-composer.patch > "$p" &&
git show FETCH_HEAD:patches/3680/02-chat.patch >> "$p" &&
git show FETCH_HEAD:patches/3680/03-drawer-approvals-client.patch >> "$p" &&
git apply --stat "$p" && git apply --check "$p"
# 审阅后再执行：git apply "$p"
```

- 单聊输入框复用附件选择和预览，按主机能力显示入口。支持纯附件、引用和移除；分步暂存、核验目标后一次发送，结果不明不自动重发。未覆盖群聊、大文件分块、产物下载。
- 抽屉保留团队入口，增加 Bot 快捷行；聊天内可切换 Bot，不直接打开底层隐藏会话。
- 附带两个独立评估点：DSH 与 DS Bot 待审批去重并复核，仍由用户决定；模型及推理档位保存前检查冲突、保存后回读，不保证跨端原子性。

## 验证边界

在 v1.9.2 上已对改动的 Dart 协议与新测试做静态分析，客户端离线测试 49 项通过（新增 8 项），双语资源合并检查通过。未运行 Flutter analyze、Widget 测试、Android 构建或真机验收。请重点复核断线及切换主机/会话时的附件隔离、审批失效/只读与去重、跨端模型更新；代码可能仍需调整。
