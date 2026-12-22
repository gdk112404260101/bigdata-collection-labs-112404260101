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
├── lab02/                      # 实验二：房源采集与 MySQL 存储
│   ├── anjuke.ipynb            # 完整代码（在课程 JupyterLab 容器内真实执行）
│   ├── REPORT.md               # 实验报告
│   ├── data/
│   │   └── houseinfo.csv        # 采集到的 498 条房源（8 字段，utf-8-sig）
│   └── images/                  # 9 张证据截图（选择器 / 解析 / 分页 / CSV / 入库 / MySQL 终端）
├── lab03/                      # 实验三：QQ邮箱采集（Selenium版）
│   ├── qqmail_lab03.ipynb      # 完整代码（在课程 JupyterLab 容器内真实执行）
│   ├── REPORT.md               # 实验报告
│   ├── data/                   # 三份【脱敏】公开 CSV（原始邮件只保留在本机，不上传）
│   │   ├── mail_basic_public.csv    # 10 行 4 列
│   │   ├── mail_pages_public.csv    # 49 行 5 列
│   │   └── mail_details_public.csv  # 49 行 7 列
│   └── images/                 # 12 张证据截图（环境 / 登录 / 选择器 / 解析 / CSV / 滚动 / 去重 / 正文）
└── archive/
    └── 实验二-首次尝试/          # 实验二早期版本（字段只抓到 title），仅作留档
```

## Lab 1 结果速览

```text
Device  : API /api/devices?page&page_size  → 5000 条，唯一 device_id 5000（total=5000, page_size=50, 共 100 页）
Company : 静态 HTML article.company-card     → 3 页共 60 条，唯一 company_id 60
一致性  : Company–Device 不一致企业数 = 0
```

## Lab 2 结果速览

```text
数据源  : 在线教学站 http://www.bspider.top/anjuke/（需完整浏览器 UA，否则返回「访问验证」页）
采集    : div.property 容器，10 页 × 60 条 = 600 条，按 8 字段完全相同去重后 498 条
CSV     : data/houseinfo.csv，498 行数据，8 字段无空值、无重复
入库    : smartpark_lab.houseinfo  1093 → 1591（本次新增 498），同批数据重跑新增 0
一致性  : 全表按 8 字段 DISTINCT = 1591，与总行数相同，无重复房源
```

## Lab 3 结果速览

```text
工具    : Selenium 4.27.1 + Chromium 151.0.7922.34（课程 Docker 可视化环境）
阶段1   : 扫码 + 独立密码登录，等「收件箱」可点击即继续（最长 600 秒）
阶段2   : 采集 10 封，CSV 10 行 4 列（发件人 / 邮箱 / 主题 / 时间）
阶段3   : 滚动 3 批 25+20+4 = 49 封，唯一 ID 49、重复 0；重放已采集 ID → 新增 0、CSV 字节不变
阶段4   : 49 封正文全部非空（试采 3 封：490 / 933 / 392 字符），重复 ID 0
脱敏    : 公开 CSV 中发件人、邮箱、正文（邮箱 / 验证码 / 账号 / 用户名）均已替换
```

## 环境

- Python 3.11，`requests` + `beautifulsoup4` + `pymysql`
- 实验一站点 `https://115.159.159.82` 使用自签名证书，代码中需 `verify=False` 并关闭 `InsecureRequestWarning`
- 实验二在课程 JupyterLab 容器内运行，MySQL 通过 Docker 网络别名 `mysql:3306` 访问
