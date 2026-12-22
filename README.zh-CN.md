# FrankQR MCP 服务

在支持 MCP 的 AI 助手中生成静态二维码，检查二维码链接是否可能失效，并计算合适的印刷尺寸。

- 服务地址：`https://frankqr.com/mcp`（Streamable HTTP）
- 无需账号，无需 API 密钥
- 文档（英文）：https://frankqr.com/api/

## 工具

| 工具 | 作用 |
| --- | --- |
| `generate_static_qr` | 将链接或文本（最多 1000 个字符）生成 PNG 或 SVG 格式的静态二维码。可设置尺寸、边距、颜色、纠错级别、六种码点形状和定位角样式。 |
| `check_qr_expiry_risk` | 将链接的域名与已知的动态二维码和短链接服务列表进行比对，不会打开链接。不在列表中的域名会显示为“未知”，而不是“安全”。 |
| `calculate_qr_print_size` | 根据扫描距离，给出建议的最小印刷尺寸（毫米、英寸和像素）。 |

三个工具均为只读。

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
