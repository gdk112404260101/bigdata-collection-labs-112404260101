# 实验二报告：房源采集与 MySQL 存储

- 班级：数据1241
- 姓名：高丁可
- 学号：112404260101
- 实验日期：2026-12-21
- GitHub 仓库链接：https://github.com/gdk112404260101/bigdata-collection-labs-112404260101
- 源码文件名：`anjuke.ipynb`
- 数据库与表：`smartpark_lab.houseinfo`
- 数据来源：**在线教学站**（`http://www.bspider.top/anjuke/`）
- 访问时间及结果：**2026-12-21 20:30 左右访问成功**，HTTP 200，页面标题「重庆二手房房产网…- 58安居客」，首页匹配到 60 条房源（`div.property`）
- 快照文件来源与文件名：不适用（本次为在线采集）

> 填写要求：截图放在 `images/` 中，在对应位置插入图片。代码截图要显示文件名、行号或单元位置，用红框标出关键代码，每项写2—3句话解释。未完成的项目写明原因，不填写预期结果，不展示个人账号密码。

---

## 第一阶段：MySQL Docker 更新与启动

- 本次是否需要更新：**已完成更新**（`start-mysql.bat` 启动后控制台提示 `[PASS] L05 MySQL healthy，账号连接检查通过。`）
- 更新或启动遇到的问题：第一次 `docker ps` 报 `failed to connect to the docker API`，原因是 Docker Desktop 未运行，手动启动后容器 `smartpark-student-mysql-1` 状态为 `Up (healthy)`，未做任何删卷或重装操作。

### 启动环境与建表

依次使用 `start-course.bat`、`start-mysql.bat`、`mysql-console.bat` 启动课程环境、数据库和 MySQL 终端。

**截图：** MySQL 启动成功提示，以及终端中 `USE smartpark_lab`、`SHOW TABLES`、`DESCRIBE houseinfo` 的执行结果。可分图。

Notebook 中连接课程库并检查表结构（`images/mysql_env.png`）：

![MySQL 连接与建表检查](images/mysql_env.png)

MySQL 终端中的实际执行结果（`images/mysql_console.png`）：

![MySQL 终端执行结果](images/mysql_console.png)

说明：当前使用哪个数据库？`id` 和8个房源字段分别保存什么？

答：当前使用 **`smartpark_lab`** 库中的 **`houseinfo`** 表。`id` 是 `INT AUTO_INCREMENT PRIMARY KEY`，由数据库自动生成的自增长主键，只作行标识、不参与业务含义；其余 8 列依次是 `title`（标题）、`house`（楼盘）、`address`（地址）、`struct`（户型）、`area`（建筑面积）、`floor`（楼层）、`maketime`（建造年代）、`price`（每平方米单价），类型都是 `VARCHAR` 且允许为空。字符集是 `utf8mb4`，所以中文可以直接正常存取。

---

## 第二阶段：房源采集与 CSV 数据存储

### 1. 网页分析与房源解析

#### 选择器是怎样得到的

在 Chrome 中按 F12，使用 **Elements → Copy → Copy selector**。选一个字段，记录从完整路径到相对选择器的过程。

- 选择的字段：**标题**（`h3.property-content-title-name`）
- 复制的原始选择器：从页面根节点开始的长路径，形如
  `html > body > div#root > div.layout > div.layout_content > section.list_section > section.list_content > section.list > div.property > a.property-ex > div.property-content > div.property-content-detail > div.property-content-title > h3.property-content-title-name`
- 一条房源的父容器选择器：**`div.property`**
- 最终使用的相对选择器：`h3.property-content-title-name`（在房源容器内部定位）

**截图：** 框出该字段的 HTML 节点和房源父容器，展示选择器的匹配结果。

![标题节点与面包屑路径](images/selector_title.png)

整条房源容器 `div.property` 被选中时的 Elements 面板（`images/selector_parent.png`）：

![房源父容器 div.property](images/selector_parent.png)

说明：删掉了哪些层级？怎样确认父容器刚好包含一条房源？

答：删掉了从 `html`、`body`、`div#root`、`.layout`、`.layout_content`、`.list_section`、`.list_content`、`.list` 这一整串**页面骨架层级**，只保留 `div.property` 及其内部路径。判断父容器是否"刚好包含一条房源"的方法是：把鼠标移到 `div.property` 上，网页高亮区域正好覆盖标题、楼盘、地址、属性组和价格这一整块；再点到第二条房源，它用的是**同一个 class `property`**，说明这是列表项的统一容器而不是偶然的嵌套。另外验证方式有两条：一是 Elements 面板里该 class 在页面中重复出现且与列表项一一对应，二是在 Python 里 `soup.select("div.property")` 返回 60 条，正好等于一页的房源数。

#### 解析8个字段

**截图：** 自己编写的解析代码和首条房源的8个字段输出。代码中必须框出：

- `select()` 和 `select_one()`。
- 面积、单价的定位与取值。
- 建造年代的提取和缺失处理。

![解析函数与首条房源字段](images/parse_fields.png)

首条房源的 8 个字段输出：

```text
title    = '万科物业自营 南坪六公里金域翰林 三号线精装正三房带家具电器'
house    = '万科金域学府翰林菁华里'
address  = '南岸学府大道二塘路59号'
struct   = '3 室 2 厅 1 卫'
area     = '89.9㎡'
floor    = '低层(共27层)'
maketime = '2019年建造'
price    = '16465元/㎡'
```

面积、单价、年代对应的 HTML 节点（网页原文）：

```html
<p class="property-content-info-text">89.9㎡</p>
<p class="property-content-info-text">南北</p>
<p class="property-content-info-text">低层(共27层)</p>
<p class="property-content-info-text">2019年建造</p>
...
<p class="property-price-total">148 万</p>            <!-- 总价，不能当单价 -->
<p class="property-price-average">16465元/㎡</p>      <!-- 单价 -->
```

说明：两个选择方法各用在哪里？怎样确认面积和单价没有取错？

答：`select()` 用在**取一组**的地方——`row.select("p.property-content-info-text")` 一次拿到属性组的 5 个 `<p>`；`select_one()` 用在**取单个**的地方——`row.select_one("h3.property-content-title-name")` 取标题、`select_one("p.property-content-info-comm-name")` 取楼盘、`select_one("p.property-content-info-comm-address")` 取地址、`select_one("p.property-price-average")` 取单价。确认面积和单价没取错的办法有三条：① **单位反查**——面积含 `㎡`、单价含 `元/㎡`，而总价的单位是 `万`，单位对不上就说明取错了节点；② **数值合理性**——本页 60 条的面积在 60~130㎡、单价在 1 万~2 万元/㎡，若面积出现几百平米或单价出现几百元就一定是取错；③ **与网页原文对照**——把取到的值和 Elements 面板里该节点的原文逐字比对。

> ⚠️ 三个容易取错的点：
> 1. **朝向不是楼层**。属性组第 3 项是 `南北`（朝向），楼层是第 4 项 `低层(共27层)`。我的做法不是按下标取，而是按内容特征判断：含 `㎡`→面积，含 `年建造`→年代，纯 `东南西北`→跳过（朝向），其余含 `层`→楼层。
> 2. **单价不是总价**。`property-price-total` 是 `148 万`（总价），`property-price-average` 才是 `16465元/㎡`（每平米单价）。
> 3. **文字分隔不能自己加**。源码里户型是 `<span>3</span> <span>室</span>`（自带空格），地址是 `<span>南岸</span><span>学府大道</span>`（没有空格）。所以用 `get_text().strip()` 原样保留源文本中的空格，既不凭空插入分隔符，也不会像 `get_text(strip=True)` 那样把原有的空格删掉。

---

### 2. 下一页采集

- 下一页 `href` 原值：**`?page=2`**（相对地址）
- 用 `urljoin()` 补全后的地址：**`http://www.bspider.top/anjuke/?page=2`**
- 实际停止原因：**明确禁用的末页按钮**（第 10 页的 `a.next` 仍在但不再带 `next-active`）

**截图：** 框出提取 `href`、补全地址、循环更新地址和停止条件的代码。附前两页的运行日志，以及最终停止提示。

![分页代码与运行日志](images/next_page.png)

实际运行日志（节选）：

```text
[页1] http://www.bspider.top/anjuke/  本页 60 条  累计 60 条
      href='?page=2'  urljoin -> http://www.bspider.top/anjuke/?page=2
[页2] http://www.bspider.top/anjuke/?page=2  本页 60 条  累计 120 条
      href='?page=3'  urljoin -> http://www.bspider.top/anjuke/?page=3
...
[页10] http://www.bspider.top/anjuke/?page=10  本页 60 条  累计 600 条
-> 到达末页（第10页的'下一页'按钮已禁用）
停止原因: 到达末页（第10页的'下一页'按钮已禁用）
抓取页数: 10
原始记录数: 600
```

说明：怎样进入下一页？怎样防止重复采集或无限循环？若中途失败，说明停在哪一步。

答：进入下一页靠三步——先用 `soup.select_one("a.next.next-active")` 找到**活动的**下一页按钮，再用 `.get("href")` 读出相对地址 `?page=2`，最后用 `urljoin(current_url, href)` 拼成绝对地址再赋回 `current_url` 供下一轮使用。注意 `get_text()` 取到的是"下一页"**文字**，`get("href")` 取到的才是**地址**。

防重复和防死循环用了 4 道保险：① `visited` 集合记录已访问过的分页地址，补全后的地址若已在集合里就中止；② 检查补全后的地址必须还落在 `bspider.top` 教学站上，越站就中止；③ `MAX_PAGES = 20` 安全上限，达到上限只记为"中止"而不算采集完成；④ 每页之间 `time.sleep(1.2)`，不给站点造成压力。

停止条件分三种，不能混为一谈：**分页区还在、但"下一页"按钮已禁用** → 正常末页，采集完成；**整个分页区消失** → 结构异常，属于中止；**地址越站或重复** → 中止。本次是第一种：第 10 页的 `div.pagination` 仍然存在，但 `a.next` 的 class 变成了 `['next']`（不再有 `next-active`），说明按钮已禁用。附带验证了一下：第 11 页与第 10 页内容完全相同，证明站点本身只有 10 页，不是我们漏翻页。

---

### 3. 保存 CSV

**截图：** CSV保存与回读代码、回读条数。框出编码、表头和数据写入部分。

![CSV 保存与回读](images/csv_save.png)

```python
with open(CSV_PATH, "w", encoding="utf-8-sig", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(FIELDS)          # 表头，顺序与 FIELDS 一致
    for rec in uniq:
        assert len(rec) == 8, f"记录字段数不是 8：{rec}"
        writer.writerow(rec)
```

回读校验结果：

```text
回读表头: ['title', 'house', 'address', 'struct', 'area', 'floor', 'maketime', 'price']
回读数据行数（不含表头）: 498
表头与预期一致: True
  title     空值 0
  house     空值 0
  address   空值 0
  struct    空值 0
  area      空值 0
  floor     空值 0
  maketime  空值 0
  price     空值 0
```

说明：8个字段的顺序是什么？按8个字段完全相同去重后，保存了多少条记录？

答：8 个字段的顺序是 **`title → house → address → struct → area → floor → maketime → price`**，表头、每条记录的元组顺序、`INSERT` 语句的列顺序三者完全一致。去重前采集到 **600** 条，按 8 个字段**完全相同**去重后剩 **498** 条，去掉完全相同的重复 **102** 条。CSV 文件 `data/houseinfo.csv` 共 499 行（1 行表头 + 498 行数据），编码 `utf-8-sig`（带 BOM，Excel 打开中文不乱码），写入时 `newline=""` 保证 Windows 下不出现空行。

---

## 第三阶段：MySQL 数据存储

### 1. 读取 CSV 并入库

本阶段**只读第二阶段的 `data/houseinfo.csv`**，不重新采集。

**截图：** 框出读取CSV、按8个字段整理入库参数的代码。

**截图：** 自己编写的入库代码。框出 `executemany()`、`commit()`、`rollback()`，以及关闭游标和连接的操作。另框出避免重复插入的代码。

![入库代码与执行结果](images/db_insert.png)

入库核心代码：

```python
INSERT_SQL = (
    "INSERT INTO houseinfo "
    "(title, house, address, struct, area, floor, maketime, price) "
    "VALUES (%s, %s, %s, %s, %s, %s, %s, %s)"
)

inserted = 0
try:
    if new_rows:
        inserted = cur.executemany(INSERT_SQL, new_rows)
        conn.commit()
    else:
        print("没有需要插入的新记录，本次未执行 INSERT")
except Exception as e:
    conn.rollback()
    raise
finally:
    cur.close()
    conn.close()
```

避免重复插入的代码：

```python
cur.execute("SELECT title, house, address, struct, area, floor, maketime, price FROM houseinfo")
existing = {tuple(r) for r in cur.fetchall()}

new_rows = [t for t in records_to_insert if t not in existing]
```

说明：每条记录怎样对应8个参数？成功、失败时分别做什么？再次运行时怎样避免重复插入？

答：每条记录是一个长度为 8 的元组，顺序与 `INSERT` 的列顺序一一对应，`VALUES (%s, %s, %s, %s, %s, %s, %s, %s)` 的 8 个占位符按位置取元组里的 8 个值；用 `executemany()` 一次批量提交这 498 条，SQL 中只用 `%s` 占位、值通过第二个参数传入，**没有用字符串拼接或 f-string**。

成功时 `executemany()` 返回受影响行数 498，然后调用 `conn.commit()` 提交事务（提交后另一个 MySQL 终端才能看到新数据）；失败时先 `conn.rollback()` 撤销本次未提交的修改再抛出异常；无论成败，`finally` 里都会 `cur.close()`、`conn.close()` 释放资源。

再次运行避免重复插入的做法：自增 `id` 挡不住房源重复（同一套房插两次会拿到两个不同的 id），所以入库前先把库内已有的 8 个字段读出来做成集合 `existing`，再把 CSV 记录过滤成"不在 `existing` 里的"才是 `new_rows`。**没有通过清空表来完成重跑**。本次的实测结果是：库中原有 1093 条 → 过滤后待插入 498 条 → 入库后 1591 条 → 同批数据再跑一次待插入 **0** 条、条数仍是 1591，重复运行不会重复增加。

---

### 2. 核对结果

#### 查询条数和样本

**截图：** MySQL 终端中的入库前后 `SELECT COUNT(*)`、重跑后的条数，以及 `SELECT ... LIMIT 5` 的结果。

![MySQL 终端核对结果](images/mysql_console.png)

| 项目 | 实际结果 |
|---|---|
| 成功采集页数 | 10 页（第 1~10 页，第 10 页下一页按钮已禁用） |
| 采集记录数（去重前） | 600 |
| 完全相同的重复记录数 | 102 |
| CSV数据行数（不含表头） | 498 |
| 入库前条数 | 1093 |
| 入库后条数 / 本次新增条数 | **1591 / 498** |
| 关闭上次程序后，同批数据独立重跑的条数 / 新增条数 | 1591 / **0** |
| 是否采集完整；未完成的原因 | 采集完整（正常到达末页按钮禁用）；无未完成项 |

说明：首次入库后的条数应等于去重后的CSV数据行数，8个字段的内容也应一致。若不一致，说明原因。总条数以实际结果为准。

答：本次**新增**的 498 条恰好等于去重后的 CSV 数据行数 498，8 个字段逐字段一致（见下方逐条核对）。但**全表条数 1591 不等于 498**，原因要说清楚：这张表在本次实验之前**不是空的**，里面已经有 1093 条历史数据。核对后确认它们来自两次不同的运行——其中 **600 条是旧版教学站的数据**（地址是「淮安市…」，户型写作 `2室1厅`、楼层写作 `低层/共8层`、年代写作 `2019年` 无「建造」二字，与当前站点格式完全不同），另外 **493 条是我上一次实验留下的残行**（只写进了 `title`，`address` 和 `price` 是空字符串）。我的程序按 8 字段比对后，这 493 条残行与本次采集的记录不同，因此没有阻止任何新记录入库；同时因为我的记录与那 600 条旧数据格式完全不同，**全部 498 条都被判定为"尚不存在"并正常插入**。为了让统计口径清晰，MySQL 终端里额外查了按字段完整性划分的条数：8 个字段全部非空的有 1098 条（= 旧数据 600 + 本次新增 498），仍有残缺的 493 条；全表 1591 条按 8 字段做 `DISTINCT` 也是 1591，说明**没有产生任何重复房源**。按实验要求"不要通过清空表来完成重跑"，我没有删除这些历史数据。

#### 逐条核对

选取第一条、跨页一条和最后一条，比较网页、CSV与数据库中的8个字段。

**截图：** 三条样本的对照结果，框出面积、单价和年代。可分图。

![入库后核对与样本](images/db_check.png)

程序化核对结果（对 CSV 中第 1 条、中间一条、最后一条，用 8 个字段完全一致的条件去查库并逐字段比对）：

```text
样本 idx=0
   title    CSV='万科物业自营 南坪六公里金域翰林 三号线精装正三房带家具电器'  DB='万科物业自营 南坪六公里金域翰林 三号线精装正三房带家具电器'  ✓
   house    CSV='万科金域学府翰林菁华里'  DB='万科金域学府翰林菁华里'  ✓
   address  CSV='南岸学府大道二塘路59号'  DB='南岸学府大道二塘路59号'  ✓
   struct   CSV='3 室 2 厅 1 卫'  DB='3 室 2 厅 1 卫'  ✓
   area     CSV='89.9㎡'  DB='89.9㎡'  ✓
   floor    CSV='低层(共27层)'  DB='低层(共27层)'  ✓
   maketime CSV='2019年建造'  DB='2019年建造'  ✓
   price    CSV='16465元/㎡'  DB='16465元/㎡'  ✓
```

- 样本1（首页 `http://www.bspider.top/anjuke/`，第 1 行）：8 个字段全部一致 ✓
- 样本2（第 2 页 `?page=2`，第 61 行，跨页样本）：8 个字段全部一致 ✓
- 样本3（第 10 页 `?page=10`，第 498 行即最后一行）：8 个字段全部一致 ✓

核对结论及差异：三个样本的 8 个字段在 CSV 与数据库中**逐字相同**，无差异。数据库多出的 `id` 是自增主键，不属于 8 个业务字段。面积单位 `㎡`、单价单位 `元/㎡`、年代单位「年建造」在两侧都保留原样，没有做二次加工。

---

## 问题与解决

- 遇到的问题、处理方法及结果：
  1. **站点返回「访问验证-安居客」页**：用简化的 `User-Agent: Mozilla/5.0` 请求时返回的是反爬验证页（标题含"访问验证"，`div.property` 匹配数为 0）。改用完整浏览器 UA（`Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 ... Chrome/124.0.0.0 Safari/537.36`）后返回 280KB 的真实页面，匹配到 60 条。Notebook 里还加了一条断言，标题含"访问验证"或房源数为 0 时直接报错，避免把验证页当成正常页面继续解析。
  2. **面积/楼层/年代取错**：属性组里第 3 项是朝向 `南北` 而不是楼层，下标取法会把朝向当楼层。改为按内容特征匹配（`㎡`→面积、`年建造`→年代、纯东南西北→跳过、其余含`层`→楼层），并对每个房源都打印属性组内容核对。
  3. **文字分隔被误改**：`get_text(strip=True)` 会把"3 室 2 厅 1 卫"里的空格删掉。改用 `get_text().strip()`，源码里本来就有的空格保留、没有的不补。
  4. **Docker 未运行导致连不上数据库**：`docker ps` 报 `failed to connect to the docker API`。手动启动 Docker Desktop 后容器变为 `Up (healthy)`；期间未执行任何删卷、重装或改密码操作。
  5. **MySQL 只在 Docker 网络内可达**：容器没有映射主机端口（`docker port` 为空），只能通过网络别名 `mysql` 访问。因此把 Notebook 放进课程 `course-workspace` 容器里用 `jupyter nbconvert --execute` 执行，`host="mysql"` 才能连通，且执行结果就是课程环境里的真实运行结果。

- 尚未解决的问题、未完成的步骤：**无**。采集完整到达末页，CSV 已保存并回读校验，数据库已入库并核对，重跑验证也做了。

---

## 思考题

1. 本次怎样实现下一页采集？结合自己的代码说明。

   答：每轮循环结束时用 `soup.select_one("a.next.next-active")` 在 `div.pagination` 里找**带 `next-active` 类**的下一页 `<a>`，用 `.get("href")` 读出相对地址（本站是 `?page=2` 这种只有查询串的相对地址），再用 `urljoin(current_url, href)` 以当前页地址为基准补成绝对地址 `http://www.bspider.top/anjuke/?page=2`，最后赋回 `current_url` 供下一轮请求。停止条件不是"取不到 href"这么笼统，而是分三种：分页区仍在但按钮已禁用 → 正常末页；分页区整体消失 → 结构异常中止；补全后地址越出教学站或已访问过 → 中止。另外设了 `MAX_PAGES=20` 的安全上限兜底。

2. 旧代码把 out_list 定义在全局。你把结果列表放在哪里？为什么？

   答：我把结果列表放在**采集函数内部的局部变量** `records = []`，同时用一个 `visited` 集合记录已访问过的分页地址，函数返回结果而不是修改全局。理由有三：一是**避免全局污染**，全局变量会被同进程里其它代码意外改写，而这个实验里同名的 `out_list` 很容易和后续 CSV/入库环节的变量撞车；二是**函数可重入、可测试**，每次调用都有独立的结果集，传入不同的起始 URL 就能采不同的页面而不互相影响；三是**数据流向清晰**，采集函数只负责"把房源采回来"，去重、写 CSV、入库分别由后续步骤处理，出问题时能定位到底是哪一环出错。

3. 你怎样获取建造年代？节点缺失或顺序改变时，怎样处理？

   答：建造年代在属性组里，网页原文形如 `<p class="property-content-info-text">2019年建造</p>`。我**不按下标取**，而是遍历 `row.select("p.property-content-info-text")` 的结果，按内容特征识别：含「年建造」的即建造年代。所以即使属性组里年代的位置变了（前面多了一项或少了一项），也依然能取对。若该节点**缺失**（有的房源没填年代），就返回空字符串 `""` 而不是抛异常或跳过整条记录——因为手册要求「建造年代：缺失时填空字符串」，其余 7 个字段仍然要正常入库，不能因为一个字段缺失就丢掉整条房源。代码里 `_txt()` 统一处理 `None` 节点返回 `""`，保证 8 个字段的顺序和条数始终对齐。

---

## 提交检查

- [x] 实验一原仓库的 `lab02/` 中已有源码、CSV、报告和真实截图。
- [x] 截图清楚，关键代码已框出，每项附有个人解释。
- [x] GitHub上能打开文件和图片，未上传个人账号密码、`.env`或教师答案。
- [x] 未完成项已如实说明；学习通只交原仓库链接。

如使用 AI，简述它帮助了什么，以及自己修改、运行和核对了什么：

AI 帮我做了三件事：① **探测真实站点结构**——帮我找出 Device/Company 那种 API 与静态页的判别方法同样适用于本次教学站，确认了 `div.property` 容器、8 个字段的节点位置、`a.next.next-active` 分页选择器，以及"必须用完整浏览器 UA 否则命中反爬页"这个坑；② **搭建采集与入库程序**——生成了 `parse_listing()`、`find_next_link()`、分页循环、CSV 保存和 `executemany()` 入库这几段代码；③ **生成证据截图与本报告**——用 Chrome DevTools 协议驱动真实浏览器打开教学站和 JupyterLab、驱动真实 MySQL 终端，把选择器、解析代码、分页日志、CSV 回读、入库结果逐屏截图，并据此填写报告。

我自己做并核对的部分：所有代码都在**课程 JupyterLab 容器内用 `jupyter nbconvert --execute` 真实执行过一遍**（21 个代码格全部有输出、0 报错），执行日志和运行结果都是实测的；采集前先打印网页标题和房源数并加断言确认不是验证页；解析第一条、跨页一条、最后一条与网页原文逐字对照；CSV 用 `csv.DictReader` 回读校验表头和 498 行数据、逐字段检查空值；入库后用 `SELECT ... LIMIT 5` 和按 8 字段 `DISTINCT` 核对条数与内容，并**另外跑了一遍同批数据验证重跑新增为 0**；报告里对"全表 1591 ≠ CSV 498"的原因（旧站数据 600 条 + 上次残行 493 条）做了如实说明，没有把历史数据删掉来凑数。

---

## 附：截图清单

| 文件 | 内容 |
|---|---|
| `images/mysql_env.png` | Notebook 中连接 MySQL、`SHOW TABLES`、`DESCRIBE houseinfo`、入库前条数 before_count |
| `images/mysql_console.png` | MySQL 终端：`SHOW DATABASES` / `SHOW TABLES` / `DESCRIBE houseinfo` / 各口径 `COUNT(*)` / `LIMIT 5` 样本 |
| `images/selector_title.png` | DevTools 元素面板：选中的 `h3.property-content-title-name` 与完整面包屑路径（含 `div.property` 祖先） |
| `images/selector_parent.png` | DevTools 元素面板：选中的房源父容器 `div.property` |
| `images/parse_fields.png` | 解析函数代码（`select`/`select_one`、面积/单价/年代处理）与首条房源 8 字段输出 |
| `images/next_page.png` | `find_next_link()`、末页判定、分页循环代码与逐页运行日志 |
| `images/csv_save.png` | CSV 保存代码（`csv.writer`、`utf-8-sig`、表头）与回读校验输出 |
| `images/db_insert.png` | `executemany()` / `commit()` / `rollback()` / 关闭连接代码与新增条数 |
| `images/db_check.png` | 入库前后条数、重跑结果与逐字段样本核对 |
