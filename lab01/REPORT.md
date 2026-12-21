# Lab 1 实验报告

## 学生信息

- **姓名：** 高丁可
- **学号：** 112404260101
- **班级：** 数据1241
- **GitHub 用户名：** gdk112404260101
- **仓库地址：** https://github.com/gdk112404260101/bigdata-collection-labs-112404260101

> 文件位置：`lab01/REPORT.md`
> 完整代码保存在 `lab1_html_api.ipynb`（已完整执行，所有 cell 输出均已保留）。
> 本报告只填写关键发现、关键代码、结果和指定截图，**没有把整份 Notebook 复制进来**。

---

# 任务 1：判断数据加载方式

## 1.1 Device：判断动态加载并找到 API

### 判断结果

- 页面：`/devices`
- 数据加载方式：**动态加载**
- 判断依据：

  1. 在"查看网页源代码"中**搜索不到**页面上的设备名称。Notebook 中程序化复核：源码（2949 字符）里 `"循环泵-000001-001"`、`"D00000001"`、`"device_id"`、`"rated_power_kw"` 全部为 `False`，用正则 `D\d{8}` 匹配到的设备编号个数为 **0**；表格区域 `<tbody id="device-rows">` 里只有一行占位内容 `<tr><td colspan="8" class="loading-cell">正在加载…</td></tr>`。
  2. 在 Network 的 Fetch/XHR 中**找到**了返回设备数据的请求：`GET /api/devices?page=1&page_size=50`，Response 为 `application/json`。

> ⚠️ 一个容易误判的细节：源码里确实能搜到"循环泵"三个字，但那只是筛选下拉框 `<option value="pump">循环泵</option>` 的选项文字，**不是设备记录**。判断时必须搜完整设备名或设备编号（如 `循环泵-000001-001`、`D00000001`），否则会得出错误结论。

### API 信息

- **Request URL：** `https://115.159.159.82/api/devices`
- **Request Method：** `GET`
- **Query 参数：** `page=1`、`page_size=50`（分页参数由站点 `common.js` 中的 `SP.query()` 统一拼上）

补充定位过程（不依赖 F12 也能找到）：页面引用的 `/static/js/devices.js` 里写着

```javascript
fetch(`/api/devices?${SP.query(form,page)}`)
```

### 【截图 1】Device API 发现证据

文件名：`images/01_device_api.png`

![Device API 发现证据](images/01_device_api.png)

---

## 1.2 Company：判断静态加载

- 页面：`/companies`
- 数据加载方式：**静态加载**
- 判断依据：

  使用"右键 → 查看网页源代码"后，`Ctrl + F` 搜索页面上真实显示的企业名称 **可以搜到**。Notebook 中程序化复核：初始 HTML（11331 字符）中 `"临港精工001有限公司"` → `True`，且 `class="company-card"` 出现 **20** 次，说明 20 条企业记录随 HTML 一起返回。

  对比 `/devices`：整页源码只有 2949 字符且不含任何设备记录，两者差异非常明显。

### 【截图 2】Company 静态加载证据

文件名：`images/02_company_source.png`

![Company 静态加载证据](images/02_company_source.png)

---

# 任务 2：Device API 分页采集

## 2.1 API 分页结构

| 含义 | JSON 字段 |
|---|---|
| 当前页 | `page` |
| 每页条数 | `page_size` |
| 设备总数 | `total` |
| 设备列表 | `items` |

第一页实际返回：

```text
page      : 1
page_size : 50
total     : 5000
items     : 50 条
```

一条真实设备记录（`data["items"][0]`）：

```json
{
  "device_id": "D00000001",
  "company_id": "C000001",
  "device_name": "循环泵-000001-001",
  "device_type": "pump",
  "model": "SP-PUM-800",
  "zone": "智造一区",
  "install_date": "2021-09-19",
  "rated_power_kw": 71.2,
  "sampling_interval_s": 30,
  "protocol": "mqtt",
  "status": "running",
  "updated_at": "2026-09-01T03:58:00"
}
```

---

## 2.2 关键代码

```python
# 从第一页响应中读取分页信息
total = data["total"]
page_size = data["page_size"]

total_pages = (total + page_size - 1) // page_size

devices = []

for page in range(1, total_pages + 1):
    r = requests.get(
        API_URL,
        params={
            "page": page,
            "page_size": page_size
        },
        timeout=20,
        verify=False
    )
    r.raise_for_status()

    page_data = r.json()
    page_items = page_data["items"]
    devices.extend(page_items)          # 把本页设备加入总列表
```

---

## 2.3 采集结果

- 每页条数：**50**
- 设备总数：**5000**
- 程序计算得到的总页数：**100**（`(5000 + 50 - 1) // 50 = 100`）
- 最终采集设备数：**5000**
- 唯一 `device_id` 数：**5000**（无重复）

> 为什么总页数应由 API 返回的 `total` 和 `page_size` 计算，而不是直接在代码里写死？

**答：** `total` 和 `page_size` 是**服务器端权威返回的真实数据规模**，写死的页数只是"当时的猜测"。

- **正确性**：数据总量变化时（新增设备、测试环境重置、接口改成每页 20 条），写死 100 页会漏采或空采；用 `(total + page_size - 1) // page_size` 计算则始终自洽。
- **健壮性**：向上取整公式能正确处理 `total` 不能被 `page_size` 整除的情况，不会少采最后一页。
- **可维护性**：换接口、换站点时只需要改 URL 和字段名，逻辑不用动。
- **代价**：会多发 1 次请求去拿分页信息，但这完全可以接受。

---

# 任务 3：Company HTML 解析

## 3.1 企业记录 Selector

- 企业记录 selector：**`article.company-card`**
- 第 1 页企业记录数：**20**

说明为什么选择这个 selector：

- **主要使用了 `class`（配合 `data-*` 属性）**，没有使用 `id`、没有使用父子层级、也没有使用位置关系。
- **没有照抄浏览器 Copy selector**。浏览器给出的路径形如 `main > section > article:nth-child(3)`，虽然能跑，但把"第几个"绑死在 DOM 结构上：只要前面插入一个 banner 或调整排序，采集结果就会整体错位而且不易察觉。
- **最终写法**：`article.company-card` 中的 `article` 标签本身带语义（一条企业记录 = 一个 `<article>`），`company-card` 是语义明确的 class；两者组合不会误伤页面上的其它节点。`data-company-id` 则用来取 `company_id`，它正好落在同一条记录的最外层节点上，一一对应，天然稳定。

> 这个选择器还有一个好处：它同时体现了"记录定位"和"字段定位"两级。先用 `soup.select("article.company-card")` 拿到 20 条记录，再在 `cards[0]` **内部**取字段，避免全页搜索导致串行。

---

## 3.2 关键代码

```python
cards = soup.select("article.company-card")

card = cards[0]

company_id = card.get("data-company-id")
name = card.select_one("h2 a").get_text(strip=True)
status = card.select_one(".company-card-top .badge").get_text(strip=True)
```

行业、区域、设备数量使用 `dt/dd` 结构，最终写法：

```python
# 先把 dt/dd 结构转成字典
details = {}
for item in card.select("dl > div"):
    key = item.select_one("dt").get_text(strip=True)
    value = item.select_one("dd").get_text(strip=True)
    details[key] = value

industry = details.get("所属行业")
zone = details.get("所在区域")
device_count = int(details.get("设备数量").replace("台", "").strip())
```

实际结果：

```text
details = {'所属行业': '汽车零部件', '所在区域': '智造一区', '员工规模': '88 人', '设备数量': '6 台'}
company_id  : C000001
name        : 临港精工001有限公司
status      : 运营中
industry    : 汽车零部件
zone        : 智造一区
device_count: 6
```

---

## 3.3 字段来源说明

选 2 个有代表性的字段说明：

1. 字段：**`company_id`**
   - 来自：**HTML 属性**
   - 使用的方法：使用 `card.get("data-company-id")` 直接读取 `<article class="company-card" data-company-id="C000001">` 上的 `data-*` 属性。这是页面专门为程序预留的字段，语义唯一、格式规范（`C` + 6 位数字），比从可见文本里正则抠编号可靠得多；也不必解析卡片内部那一行重复显示的编号。

2. 字段：**`device_count`**
   - 来自：**文本**
   - 使用的方法：先用 `card.select("dl > div")` 遍历描述列表，取 `<dt>` 的文字作为键、`<dd>` 的文字作为值，得到 `{"设备数量": "6 台", ...}`；再用 `int(details["设备数量"].replace("台", "").strip())` 去掉单位"台"和空白，转成整数 `6`。转成整数很关键——后面做 Company–Device 一致性比较时，字符串 `"6"` 和整数 `6` 不相等，会造成假不一致。

---

# 任务 4：Company "下一页"分页

## 4.1 下一页元素

- **"下一页" selector：** `nav.pagination` 容器 + 遍历其中的 `a`，按**链接文字**筛选（CSS 无法按文字选择，因此用"先定位容器、再按文本过滤"的方式）
- 第 1 页 `href` 示例：`/companies?page=2`（相对路径，需用 `urljoin` 拼接）

页面底部的实际结构：

```html
<nav class="pagination" aria-label="企业分页"><span>上一页</span><b>1</b><a href="/companies?page=2">下一页</a></nav>
```

从 Elements 面板可以看到，"下一页"这个 `<a>` **本身既没有 `id` 也没有 `class`**（只有 `href`），所以它无法用一条 CSS 选择器直接定位；能提供上下文的只有外层的 `nav.pagination` 容器。因此最终方案是：**先用 `nav.pagination` 圈定唯一的分页导航区域，再在区域内按链接文字挑出"下一页"**——既避开了 `nth-child` 之类的脆弱路径，也保证了不会点到页面上其它同名链接。

> ⚠️ **本实验最容易踩的坑（我在 Notebook 中专门加了一个 cell 做验证）**
>
> 第 1 页的"上一页"是 `<span>`（不可点击），从**第 2 页开始它会变成 `<a>`**：
>
> ```html
> <!-- 第 2 页 -->
> <nav class="pagination"><a href="/companies?page=1">上一页</a><b>2</b><a href="/companies?page=3">下一页</a></nav>
> ```
>
> 如果写成 `soup.select_one("nav.pagination a")`，第 1 页取到的正好是"下一页"，程序能正常翻到第 2 页；但在第 2 页，**第一个 `<a>` 变成了"上一页"**，程序会又跳回第 1 页，在 1、2 页之间反复弹跳。
>
> 这种 bug **条数校验查不出来**：最终仍然是 60 条，但唯一 `company_id` 只有 40 个（C000001–C000020 和 C000021–C000040 各被采了两遍）。所以必须**单独校验唯一 ID 数**。

### 【截图 3】Company "下一页"元素

文件名：`images/03_company_next.png`

![Company 下一页元素](images/03_company_next.png)

---

## 4.2 关键代码

```python
def find_next_link(soup):
    # 按文字定位"下一页"；末页时"下一页"变回 <span>，返回 None 兜底
    nav = soup.select_one("nav.pagination")
    if nav is None:
        return None
    for a in nav.select("a"):
        if a.get_text(strip=True) == "下一页":
            return a
    return None


next_link = find_next_link(soup)

next_href = next_link.get("href")

next_url = urljoin(
    current_url,
    next_href
)
```

> 你的程序如何完成"当前页 → 找下一页 href → 请求下一页 → 再解析"的循环？

**答：** 用一个 `for` 循环跑 3 次，每次循环体做三件事：① 用 `session.get(current_url)` 请求当前页并 `raise_for_status()`；② 用 `BeautifulSoup` 解析后 `select("article.company-card")` 取出本页的 20 条记录并逐条转成字典追加到 `companies`；③ 用 `find_next_link(soup)` 在 `nav.pagination` 里按文字找到"下一页"，取出 `href` 后用 `urljoin(current_url, href)` 拼成绝对 URL 赋回 `current_url`，作为下一轮的请求地址。循环固定跑 3 次，因此固定得到 3 页 60 条；若中途 `find_next_link` 返回 `None`（已到末页）则提前 `break` 退出。

---

## 4.3 三页采集结果

| 页码 | 企业数 |
|---|---:|
| 1 | 20 |
| 2 | 20 |
| 3 | 20 |
| **合计** | **60** |

- 唯一 `company_id` 数：**60**（= 总条数，说明没有重复采集到同一页）

---

# 任务 5：结果验证

## 5.1 最终结果

| 检查项 | 结果 |
|---|---:|
| Company 总数 | 60 |
| 唯一 `company_id` | 60 |
| Device 总数 | 5000 |
| 唯一 `device_id` | 5000 |
| Company–Device 不一致企业数 | 0 |

### 【截图 4】最终验证结果

文件名：`images/04_validation.png`

![最终验证结果](images/04_validation.png)

> Notebook 中已提供一个专门用于截图的汇总单元格（`====` 分隔的那一格），运行它即可一次性看到上面 5 个数字。

---

## 5.2 一致性检查关键代码

```python
from collections import Counter

device_counts = Counter(
    x["company_id"] for x in devices
)

mismatch_count = 0
mismatch_detail = []

for company in companies:
    cid = company["company_id"]
    expected = company["device_count"]        # 页面上写的设备数量
    actual = device_counts.get(cid, 0)        # 实际采集到的设备数量

    if expected != actual:
        mismatch_count += 1
        mismatch_detail.append((cid, expected, actual))

print("Company–Device 不一致企业数 =", mismatch_count)
```

实际运行结果：`Company–Device 不一致企业数 = 0`，`mismatch_detail` 为空，说明前 60 家企业页面上写的设备数量与全部 5000 台设备按 `company_id` 统计出的真实数量完全吻合，两个数据源相互印证。

> 为什么 `status_code == 200` 仍然不能说明"数据已经采集正确"？

**答：** `status_code == 200` 只说明**服务器成功返回了一个 HTTP 响应**，它管不了响应内容对不对。实际情况可能是：

- **返回了错误页面**：某些站点把错误页也包装成 200，或网关/CDN 把异常页统一返回 200，拿到的是 HTML 而非 JSON；
- **数据结构对但内容空**：`items` 为空数组、或字段名变了导致 `page_data["items"]` 取到空值，甚至直接抛 `KeyError`；
- **分页逻辑错了**：只采到第 1 页（50 条）也照样 200；
- **采到重复数据**：分页参数写错导致反复请求同一页，条数看着够、实际只有一半的唯一 ID；
- **数据被静默截断**：接口只返回了部分字段，或被限流后返回残缺数据。

所以必须**结合业务语义校验**：条数是否等于 `total`、ID 是否唯一、跨数据源（Company 页面上的 `device_count` vs Device API 统计值）是否一致。本实验中这三项分别得到 5000/5000/0，才能说明数据采集正确。

---

# 任务 6：保存采集结果

已生成以下文件：

```text
data/companies.json
data/devices.json
```

- `companies.json`：**已生成**（60 条，14,031 字节）
- `devices.json`：**已生成**（5000 条，1,977,612 字节）

保存代码：

```python
DATA_DIR = Path("data")
DATA_DIR.mkdir(exist_ok=True)

with open(DATA_DIR / "devices.json", "w", encoding="utf-8") as f:
    json.dump(devices, f, ensure_ascii=False, indent=2)

with open(DATA_DIR / "companies.json", "w", encoding="utf-8") as f:
    json.dump(companies, f, ensure_ascii=False, indent=2)
```

保存后又做了一次回读校验，确认文件真的写进去了：

```text
companies.json: 60 条 (期望 60) -> OK
devices.json: 5000 条 (期望 5000) -> OK
```

---

# 实验结论

本实验发现 `/devices` 是**动态加载**页：源码中搜不到设备记录，数据由 `/api/devices?page&page_size` 返回，需先定位接口再按页参数翻页，总页数由 `total` 与 `page_size` 计算；`/companies` 则是**静态加载**页，源码里能直接搜到企业名称，用 `requests` 取回 HTML 交给 BeautifulSoup 解析。API 分页靠构造带 `page` 参数的 URL，HTML 分页需解析"下一页"链接并**按文字定位**。验证时除核对条数，还校验了 ID 唯一性，并与 Company 的 `device_count` 交叉比对，最终 60/60、5000/5000、不一致 0。
