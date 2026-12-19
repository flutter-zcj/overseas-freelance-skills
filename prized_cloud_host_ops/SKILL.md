---
name: prized_cloud_host_ops
description: Prized（prized.dev）云主机开通与 MCP 连接：Google 登录、Nano 2核2G 3个月免费主机、永久 API key、@prized/mcp 指令。触发：prized、云主机、Nano、MCP 连接主机。
---

# Prized 云主机开通与 MCP 连接

## 目标
在 prized.dev 开通免费云主机，并通过官方 MCP 让 AI 操作主机（跑命令、读写文件、暂停/恢复）。

## 已验证流程（2026-12-19 实测）
1. 登录：prized.dev 只有 Continue with Google / Continue with GitHub，无邮箱密码。新账号送 $30 额度、不用绑卡。
2. Google 验证：可能要求通行密钥或手机点“是”+数字（YouTube 应用提示）。没有密码/短信/邮箱验证码选项。数字以页面显示为准，让用户在手机确认。
3. 选主机：Nano，2 vCPU、2 GB 内存、40 GB 磁盘，页面标注 3 months free，用 $30 赠送额度，未绑卡。实例名系统生成（如 peach），区域 us-west-2，空闲 30 分钟自动暂停。
4. 创建 API key：控制台 https://prized.dev/dashboard/workspace/api-keys ，名称自定，权限 Full access（全权限一次开满），有效期选 No expiry = 永久（页面提示 It works until you revoke it）。默认 90 天不要选。key 只显示一次，立即复制保存；Rotate 只换密钥不改有效期，要改有效期必须新建。
5. MCP 连接：官方包 `@prized/mcp`，Node 20+，stdio 方式：
```json
{
  "mcpServers": {
    "prized": {
      "command": "npx",
      "args": ["-y", "@prized/mcp"],
      "env": { "PRIZED_API_KEY": "<key>" }
    }
  }
}
```
6. 实测验证：initialize 后调用 list_boxes，能列出主机名、状态、规格、区域即连接成功。key 可存 ~/.config/prized/cp.token（0600），MCP 无 env 时读该文件。

## MCP 指令（16 个，实测 tools/list）
主机：list_boxes 列主机、create_box 创建、run_on_box 跑命令（自动唤醒）、write_box_file 写文件、read_box_file 读文件、pause_box 暂停关机省电、resume_box 恢复开机。
沙盒：create_sandbox、run_command、write_file、read_file、list_sandboxes、fork_sandbox、pause_sandbox、resume_sandbox、delete_sandbox。
无删除主机工具，删主机走控制台。

## 关键决策与纠正
- key 有效期必须新建时选 No expiry 永久，不要先建 90 天再改，改不了。
- 权限一次开 Full access，避免缺权限重做。
- key 不要发聊天里，走安全卡；已暴露的 key 应新建替换并撤销旧的（撤销不可逆，执行前确认用户没改主意）。
- 创建/唤醒主机花额度，操作前确认；暂停不花钱。
- 直接调 api.prized.dev 未实测通，用官方 MCP 包。

## 未验证
- GitHub 登录路径、其他规格价格、3 个月后续费价格、沙盒计费细节。
