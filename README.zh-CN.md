# FrankQR MCP 服务

在支持 MCP 的 AI 助手中单个或批量生成静态二维码，检查二维码链接是否可能失效，并计算合适的印刷尺寸。如果您在 FrankQR 购买了可编辑二维码，还可以在对话中修改其链接。

- 服务地址：`https://frankqr.com/mcp`（Streamable HTTP）
- 生成和检查二维码无需账号，无需 API 密钥。只有管理已购二维码的两个工具需要在 frankqr.com 登录
- 文档（英文）：https://frankqr.com/api/

## 工具

无需登录（只读）：

- **`generate_static_qr`**：将链接或文本（最多 1000 个字符）、Wi-Fi 网络、联系人名片或邮件生成静态二维码。可添加说明文字和 PNG 徽标，并设置尺寸、边距、颜色、纠错级别、六种码点形状和定位角样式。返回 PNG 或 SVG；链接和文本二维码还提供 PNG、SVG、EPS 和 PDF 下载链接。
- **`generate_qr_batch`**：一次生成最多 48 个样式统一的二维码，每个可有自己的说明文字。每 12 个二维码提供一个 PDF 页面和一个包含 SVG 文件的 ZIP，每个二维码另有 PNG。
- **`check_qr_expiry_risk`**：将链接的域名与已知的动态二维码和短链接服务列表进行比对，不会打开链接。不在列表中的域名会显示为“未知”，而不是“安全”。
- **`calculate_qr_print_size`**：根据扫描距离，给出建议的最小印刷尺寸（毫米、英寸和像素）。

用于在 FrankQR 购买的可编辑二维码（需在 frankqr.com 登录）：

- **`list_my_codes`**：列出您的可编辑二维码及其链接和状态，并可按需显示扫描总数。只读。
- **`change_code_link`**：修改已印刷二维码指向的链接。所有印刷品会立即打开新链接。

如果您的应用支持 MCP 服务登录，它会为您打开 frankqr.com 的登录页面。请勿在对话中粘贴密钥或访问令牌。

## 配置

```json
{
  "mcpServers": {
    "frankqr": {
      "type": "streamable_http",
      "url": "https://frankqr.com/mcp"
    }
  }
}
```

联系邮箱：hello@frankqr.com
