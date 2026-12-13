# Codex Remote · Android · 项目演变与接手指南

用于从手机查看并继续远端 Codex 任务的 Android 客户端。项目分组取自远端任务的工作目录，本机安装应用并不等于迁移会话。

**接手分支**：[`main`](https://github.com/YM040923/codex-remote-android/tree/main) · [核对时的文件树 `dc12513a`](https://github.com/YM040923/codex-remote-android/tree/dc12513aad39bf6e5a9cc29ee020dc2f6667f360) · 可对照的发行标签：[v0.2.3](https://github.com/YM040923/codex-remote-android/releases/tag/v0.2.3)

上游：[liuhao-labs/codex-remote-android](https://github.com/liuhao-labs/codex-remote-android)。以下区分继承能力和本分支的维护记录，原许可及署名见仓库。

## 为什么这样做

移动端的重点是把远端已有任务呈现得易读、可续。界面、任务所属目录和安装包签名是三件独立的事。

## 关键变化

日期按 Git 记录的 UTC 提交日排列；分支并行时，以对应提交和文件树为准。

### 2026-10-20

- **保留 0.2.3 应用基线** · [`a9cdbc9`](https://github.com/YM040923/codex-remote-android/commit/a9cdbc9c99ab90abe5c7130f9175b3d3d8d0e16c)  
  给后续交互改版一个可对照的版本。
- **整理发行与签名组** · [`67101e3`](https://github.com/YM040923/codex-remote-android/commit/67101e3ee0b35cf038ea52bd1b9c90b71785c863)  
  为判断安装升级能否衔接提供记录，不能只比较版本号。

### 2026-10-21

- **重写中性主题** · [`dcb35ff`](https://github.com/YM040923/codex-remote-android/commit/dcb35ff11bf5e17eda5e371891c70dc79c5ed7b1)  
  调整对话页的视觉基础。
- **拆分对话页面** · [`9aae857`](https://github.com/YM040923/codex-remote-android/commit/9aae8570b229ce712dba4abda132c1204fe7c1be)  
  将对话布局拆到独立模块，让列表、消息与输入区可分别维护。
- **补上设备测试** · [`dc12513`](https://github.com/YM040923/codex-remote-android/commit/dc12513aad39bf6e5a9cc29ee020dc2f6667f360)  
  修复三个设备测试；这不是所有设备都已验收的证明。

## 从哪里读起

以下链接固定到核对时的版本。开始修改前请比较接手分支的后续变化。

- [`app`](https://github.com/YM040923/codex-remote-android/tree/dc12513aad39bf6e5a9cc29ee020dc2f6667f360/app)
- [`docs/ARCHITECTURE.md`](https://github.com/YM040923/codex-remote-android/blob/dc12513aad39bf6e5a9cc29ee020dc2f6667f360/docs/ARCHITECTURE.md)
- [`docs/FEATURE_PARITY.md`](https://github.com/YM040923/codex-remote-android/blob/dc12513aad39bf6e5a9cc29ee020dc2f6667f360/docs/FEATURE_PARITY.md)
- [`docs/RELEASE_INDEX.md`](https://github.com/YM040923/codex-remote-android/blob/dc12513aad39bf6e5a9cc29ee020dc2f6667f360/docs/RELEASE_INDEX.md)
- [`tools`](https://github.com/YM040923/codex-remote-android/tree/dc12513aad39bf6e5a9cc29ee020dc2f6667f360/tools)

## 下一次怎样验证

用隔离的测试会话检查目录分组、已有历史、长回复和输入框，然后验证重连后的显示。更新前对照发行表和签名组，不要为验证升级而清掉用户数据。

记录整理于 2026-12-14。本页描述版本证据和建议验证方法，不代表重新构建、部署或验收。
