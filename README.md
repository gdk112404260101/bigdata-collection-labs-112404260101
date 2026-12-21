# 大数据采集与处理实验

- 姓名：高丁可
- 学号：112404260101
- 班级：数据1241
- GitHub 用户名：gdk112404260101

课程仓库：`bigdata-collection-labs-112404260101`（后续实验继续使用同一个仓库）

## 目录结构

```text
bigdata-collection-labs-112404260101/
├── README.md
├── lab01/                      # 实验一：静态页面与 API 数据采集
│   ├── lab1_html_api.ipynb     # 完整代码（已执行，所有 cell 输出均已保留）
│   ├── REPORT.md               # 实验报告
│   ├── data/
│   │   ├── companies.json      # 采集到的 60 家企业
│   │   └── devices.json        # 采集到的 5000 台设备
│   └── images/
│       ├── 01_device_api.png    # DevTools 网络面板：选中的 /api/devices 请求
│       ├── 02_company_source.png # 查看网页源代码 + Ctrl+F 搜到企业名称
│       ├── 03_company_next.png  # DevTools 元素面板：选中的「下一页」<a> 元素
│       ├── 04_validation.png    # JupyterLab 运行结果：60 / 60 / 5000 / 5000 / 0
│       └── README.md            # 截图说明
├── REPORT (1).md               # 实验二报告：房源采集与 MySQL 存储
└── images/                     # 实验二配图
```

## Lab 1 结果速览

```text
Device  : API /api/devices?page&page_size  → 5000 条，唯一 device_id 5000（total=5000, page_size=50, 共 100 页）
Company : 静态 HTML article.company-card     → 3 页共 60 条，唯一 company_id 60
一致性  : Company–Device 不一致企业数 = 0
```

## 环境

- Python 3.11，`requests` + `beautifulsoup4`
- 站点 `https://115.159.159.82` 使用自签名证书，代码中需 `verify=False` 并关闭 `InsecureRequestWarning`
