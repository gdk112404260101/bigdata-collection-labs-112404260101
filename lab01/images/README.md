# Lab 1 截图说明

本目录下的 4 张截图均为**真实浏览器 / 真实 JupyterLab 运行结果**，未经 PS 拼合。

| 文件 | 内容 | 来源 |
|---|---|---|
| `01_device_api.png` | DevTools「网络」面板：左侧请求列表中 `devices?page=1&page_size=50` 被选中，右侧「标头」显示 **请求地址 `https://115.159.159.82/api/devices?page=1&page_size=50`**、请求方法 GET、状态代码 200 OK、响应标头 `Content-Type: application/json` | Chrome DevTools |
| `02_company_source.png` | `view-source:https://115.159.159.82/companies` 的网页源代码，右上角 Ctrl+F 搜索框中输入 `临港精工001有限公司`（显示 1/1 命中），源码第 29 行该企业名称被高亮 | Chrome「查看网页源代码」 |
| `03_company_next.png` | DevTools「元素」面板：DOM 树中 `nav.pagination` 下的 `<a href="/companies?page=2">下一页</a>` 被选中（高亮），底部面包屑显示 `html > body > main#main.page-shell > nav.pagination > a`，右侧「样式」面板可见该元素属性 | Chrome DevTools |
| `04_validation.png` | JupyterLab 打开 `lab1_html_api.ipynb` 的运行结果，一屏同时显示 **Company 总数 60 / 唯一 company_id 60 / Device 总数 5000 / 唯一 device_id 5000 / Company–Device 不一致数 0** | JupyterLab 4.7 |

## 重新截图（可选）

如果需要用自己的浏览器重新截这 4 张图：

```text
01  打开 https://115.159.159.82/devices
    → F12 → 网络 → 刷新 → 点选 devices?page=1&page_size=50 这一条
    → 确认右侧「标头」出现 请求地址 / 请求方法 / 查询字符串参数
02  打开 https://115.159.159.82/companies
    → 右键 → 查看网页源代码 → Ctrl+F 搜索「临港精工001有限公司」
03  打开 https://115.159.159.82/companies
    → F12 → 元素 → 在 Elements 中点选底部「下一页」的 <a>
04  在 JupyterLab 打开 lab1_html_api.ipynb
    → 运行到「最终验证结果汇总」那一格 → 截图（5 个数字要同屏）
```

## 注意事项

- 站点使用自签名证书，浏览器会提示"不安全"，点「高级 → 继续前往」即可。
- 截图请裁掉浏览器地址栏以外的无关区域，但 **DevTools 面板 / JupyterLab 界面必须完整可见**。
- 不要用代码截图冒充 DevTools 证据图。
