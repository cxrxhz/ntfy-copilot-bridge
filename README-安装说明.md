# Ntfy Copilot Bridge 0.0.5 发布包说明

本发布包包含三部分：

1. ntfy-copilot-bridge-0.0.5.vsix
   VS Code 扩展本体，负责手机消息注入 VS Code 聊天。
2. .github/hooks/ntfy-stop.js 与 .github/hooks/ntfy-stop.json
   Copilot Stop hook，负责会话结束后推送本轮回复到 ntfy 输出频道。
3. README-安装说明.md
   本说明文件。

## 安装步骤

1. 在 VS Code 安装 ntfy-copilot-bridge-0.0.5.vsix
2. 将本包中的 .github/hooks/ 整个目录复制到你的工作区根目录
3. 在 VS Code 设置中配置：
   - ntfyBridge.inputTopic: 手机 -> VS Code 输入频道
   - ntfyBridge.outputTopic: VS Code -> 手机完成推送频道
   - ntfyBridge.serverUrl: 可选，默认 https://ntfy.sh
4. 手机端需要订阅输出频道才能收到完成推送；仅向输入频道发消息并不代表已经订阅输出频道

## 默认配置

- 输入频道：default_in
- 输出频道：default

## 验证结论

0.0.5 版本已修复清单格式问题并通过重新打包，发布包可直接分发。