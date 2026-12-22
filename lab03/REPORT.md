# 实验三报告：QQ邮箱采集（Selenium版）

- 班级：数据1241
- 姓名：高丁可
- 学号：112404260101
- 第1—2课时实验日期：2026-12-21
- 第3—4课时实验日期：2026-12-21
- 第5—6课时实验日期：2026-12-22
- 第7—8课时实验日期：2026-12-22
- 所用工具：Selenium
- 工具版本与运行环境：Selenium 4.27.1 + Chromium 151.0.7922.34，运行在课程 Docker 环境（`course-workspace` + `course-pwvisual-...-display`）的 JupyterLab 中，驱动为 `/home/pwuser/.cache/selenium/chromedriver/linux64/151.0.7922.138/chromedriver`
- 实验Notebook文件名：`qqmail_lab03.ipynb`
- GitHub原作业仓库链接：https://github.com/gdk112404260101/bigdata-collection-labs-112404260101
- 数据来源：本人自备邮箱（自用 QQ 邮箱，收件箱内的 GitHub / MathWorks / 各类通知邮件）
- 访问时间及结果：2026-12-21 22:05 首次扫码登录成功；2026-12-22 13:32 再次登录成功后完成四阶段采集
- 快照文件来源与文件名：不适用（在线采集）

> 四个阶段写在同一份报告中，最后统一提交一次。截图放在 `images/`，关键代码显示文件名、行号或单元位置，用红框标出，每项附2—3句话解释。只填写真实结果；未完成写明原因。截图、CSV和Notebook输出提交前脱敏，不展示登录凭据。

对应[学生指导书](实验指导书-Selenium版.md)。单元1—2为第一阶段，3—6为第二阶段，7—9为第三阶段，10—12为第四阶段；单元13为选做。

---

## 第一阶段：扫码登录（第1—2课时）

### 1. 环境和运行方式

- 使用的启动脚本：`start-course.bat`（课程环境）、`start-mysql.bat`（课程数据库）、以及 L07/L08 可视化增量包的 `install-visual.bat` 与 `start-course-visual.bat`（显示服务）
- 运行位置：Docker 内 JupyterLab 的 Notebook 代码单元（`/home/pwuser/workspace/lab03/`）
- 自己新建的Notebook文件名：`qqmail_lab03.ipynb`
- 所选工具版本：Selenium 4.27.1（浏览器为课程镜像内的 Chromium 151.0.7922.34）
- 启动或依赖问题及处理：
  1. 首次 `docker ps` 报 `failed to connect to the docker API`，是 Docker Desktop 未运行，手动启动后容器变为 `Up (healthy)`；
  2. 可视化连接需要 `course_visual.prepare()` 注入 `DISPLAY` 与 `XAUTHORITY`，否则 Chromium 起不来；
  3. QQ 邮箱的登录 Cookie 不是长期有效的，浏览器重启后会回到登录页，因此给浏览器加了 `--user-data-dir=/home/pwuser/.cache/qqmail_profile`，把登录态保存在本机（**只在本机，不上传仓库**），后续运行不必重复扫码。

**截图：** 环境成功运行和工具版本，注意遮挡可视化连接中的认证信息。

![环境与工具版本](images/01_env_tools.png)

### 2. 扫码与登录判断

- 人工完成的操作：在可视化浏览器画面中用手机 QQ 扫描登录页二维码，扫码后在手机上点「确认登录」；随后页面要求输入 **QQ邮箱独立密码**（不是 QQ 登录密码），在浏览器画面里输入后完成登录。
- 登录成功控件的定位方式和选择器：`By.XPATH, '//span[text()="收件箱" or text()="Inbox"]'`（左侧边栏第一个菜单项；QQ 邮箱界面语言跟随账号设置，可能显示中文也可能显示英文，所以两种文字都匹配）
- 等待条件与最长等待时间：`WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))`，最长 600 秒，元素可点击即立即继续
- 本次实际结果：**登录成功**，程序打印「登录成功」，并进入收件箱（`https://wx.mail.qq.com/...#/list/1`）

**截图：** 登录判断代码和真实成功输出；若失败，附实际报错。

![扫码登录判断](images/02_login.png)

![登录二维码（本人扫描用）](images/login_qr.png)

说明：程序如何区分“页面已打开”和“已经登录”？

答：程序**不看页面标题、也不看网址**，而是等一个只有登录成功后才存在的元素——左侧边栏的「收件箱」菜单项。登录页上没有边栏，`element_to_be_clickable` 会一直等下去；扫码并完成独立密码验证后，边栏渲染出来，等待条件立刻满足。所以 `wd.get("https://mail.qq.com/")` 返回 200 只说明页面打开了，而 `WebDriverWait` 抛出「登录成功」才说明**真的登录了**。另外这个等待是**最长 600 秒**而不是固定 sleep：固定等待要么等太久（登录慢了白等），要么等不够（网络慢就误判失败）。

---

## 第二阶段：采集10封邮件并保存CSV（第3—4课时）

### 1. 页面分析与字段提取

| 目标 | 实际使用的定位方式 | 取值方法 |
|---|---|---|
| 一封普通邮件 | `By.CSS_SELECTOR, "div.mail-list-page-item"`（节点上带 `data-mailid`） | `find_elements` 取全部，`get_attribute("data-mailid")` 取唯一ID |
| 发件人 | `By.CSS_SELECTOR, ".cmp-account-nick"` | 在行内 `find_element(...).text` |
| 发件人邮箱 | `By.CSS_SELECTOR, ".cmp-basic-email"` | 悬停发件人后卡片出现，从**整页**查找该元素并读 `.text` |
| 主题 | `By.CSS_SELECTOR, ".mail-subject"` | 行内 `find_element(...).text` |
| 列表时间 | `By.CSS_SELECTOR, ".mail-time"` | 行内 `find_element(...).text` |

- 如何识别并跳过聚合入口：手册给的 `AD_CSS = ".gg-unread-count"`，用 `row.find_elements(By.CSS_SELECTOR, AD_CSS)` 判断，返回非空说明这一行是广告聚合入口，直接 `return None` 跳过。本次运行中该类名在新版 QQ 邮箱里没有出现，因此**没有触发跳过**（实际跳过 0 条），采集到的 10 条都是普通邮件。
- 如何确保邮箱属于当前邮件，而不是上一封的卡片：先用 `ActionChains(wd).move_to_element(time_node).perform()` 把鼠标移到**时间**上，并 `wait.until(EC.invisibility_of_element_located((By.CSS_SELECTOR, EMAIL_CSS)))` 等上一张卡片**消失**；再 `move_to_element(sender_node)` 悬停**当前行**的发件人，最后 `wait.until(EC.visibility_of_element_located(...))` 等卡片**出现**再读值。邮箱卡片是页面级的（不在行内），所以必须靠"先消失、再出现"这一对等待把卡片和当前邮件对齐。

**截图：** 一封邮件的父容器、关键字段定位代码，以及正确解析的一条脱敏样本。

![关键选择器](images/03_selectors.png)

![列表解析函数](images/04_parse_fields.png)

说明：选择一个字段，解释从页面节点到自己代码中选择器的过程。

答：以**发件人邮箱**为例。在 Elements 面板里悬停列表中某一封的发件人，会弹出一张发件人信息卡片。卡片里的邮箱地址是渲染出来的元素，用 DevTools 选中后，Chrome 给出的选择器是形如
`div.xmail-cmp-account-basic-info > div.cmp-basic-account > div.cmp-basic-account-content > a.xmail-ui-hyperlink.cmp-email-address`
这种从页面根节点开始的长路径，页面结构一变就失效。我把选择器**缩短成卡片内邮箱字段自身的语义类名** `.cmp-basic-email`，理由是：这个类名只出现在「发件人卡片里的邮箱」这一处，语义唯一；而且它不需要依赖祖先层级，页面上其它地方不会误伤。取值用 `.text`，因为要的是渲染出来的可见文字（邮箱地址是链接文本）。**注意**：`.cmp-basic-email` 是页面级元素，不能在 `row` 里面找（行里没有卡片），必须 `wd.find_elements(...)` 在整页查找；这也是为什么必须先等上一张卡片消失——否则整页里可能同时存在多个 `.cmp-basic-email`，`find_element` 会取到上一封的邮箱。

### 2. CSV保存与回读

- 原始CSV本地路径：`private_data/mail_basic.csv`
- 公开CSV路径：`data/mail_basic_public.csv`
- 实际表头：`发件人, 邮箱, 主题, 时间`（4 列）
- 成功采集的普通邮件数：**10**
- CSV回读数据行数（不含表头）：**10**
- 是否为10条、每条4字段；若不符，说明原因：符合。10 条、每条 4 字段，表头顺序与 `BASIC_COLUMNS` 一致。

**截图：** 框出 `pd.DataFrame()`、`to_csv()`、`read_csv()`，以及 `index=False`、编码和条数统计。

![pandas 保存与回读](images/05_csv_save.png)

### 3. 样本核对

选第一封、中间一封和最后一封，逐字段对照页面与CSV。

| 样本 | 邮件位置或脱敏代号 | 发件人、邮箱、主题、时间是否一致 | 差异与处理 |
|---|---|---|---|
| 1 | 第 1 行（今天 12:20 的 GitHub 通知） | 一致（发件人 G*****、邮箱 n***@github.com、主题首句与列表一致、时间 Dec 21 12:20） | 无差异；发件人/邮箱在公开副本中已掩码 |
| 2 | 中间一条（MathWorks 试用到期通知） | 一致 | 无差异 |
| 3 | 最后一条（第 10 行，GitHub 通知） | 一致 | 无差异 |

**截图：** 脱敏后的3条核对证据。

![采集结果与样本](images/05_csv_save.png)

### 第二阶段检查记录

- [x] 扫码登录和登录状态判断完成。
- [x] 10封普通邮件采集、CSV保存和核对完成。
- [x] 源码、原始数据、截图和本报告已在本地保存。

未完成项与下一次需要继续的工作：无。

---

## 第三阶段：滚动采集与邮件ID去重（第5—6课时）

### 1. 滚动与等待

- 滚动容器选择器：`SCROLL_CSS = ".ui-float-scroll-body:has(.mail-list-page-item)"`
  页面上有两个 `.ui-float-scroll-body`（一个属于左侧边栏、一个属于邮件列表区），用 `:has(.mail-list-page-item)` 精确选中**里面装着邮件行**的那一个。
- 每批开始位置如何记录：`top = wd.execute_script("return arguments[0].scrollTop", get_box())`，在**每批开始时**记录一次
- 下一屏位置如何计算：`next_top = min(top + height, full_height - height)`，其中 `height = clientHeight`、`full_height = scrollHeight`（都在本批开始位置的基础上算，因为悬停会自动滚动列表）
- 怎样判断新一批已更新：滚动后等待列表首行ID发生变化——`WebDriverWait(wd, 60).until(lambda d: get_ids()[:1] != old_ids[:1])`
- 实际停止原因（完成3批 / 末尾 / 异常，说明）：**完成3批**。运行日志：`第1批，新增25，累计25` / `第2批，新增20，累计45` / `第3批，新增4，累计49`。第 3 批后按循环 `batch == 2` 正常结束。

**截图：** 滚动、等待列表ID变化、停止条件的代码与真实日志。

![滚动与批次循环代码](images/06_scroll_code.png)

![三批采集日志](images/07_batch_log.png)

### 2. 邮件ID与去重

- 邮件ID来自哪个属性：邮件行节点上的 **`data-mailid`** 属性（`row.get_attribute("data-mailid")`），每封邮件一个唯一值
- `seen_ids` 在哪里创建，怎样跨批次共用：在 `collect_batches()` 内部 `records, seen_ids = [], set()`，**一轮采集只建一次**，3 个批次共用同一个集合
- ID何时加入集合：`parse_batch()` 里成功解析出记录后立刻 `seen_ids.add(mail_id)`；同时循环开头先 `if mail_id in seen_ids: continue`，已在集合里的直接跳过，不会重复采集

**截图：** ID读取、重复跳过和集合更新代码。

![ID 读取与去重代码](images/08_dedup.png)

| 批次 | 本批新增唯一邮件数 | 累计唯一邮件数 |
|---|---|---|
| 1 | 25 | 25 |
| 2 | 20 | 45 |
| 3 | 4 | 49 |

- 原始CSV：`private_data/mail_pages.csv`
- 公开CSV：`data/mail_pages_public.csv`
- CSV列数及表头（应为5列：邮件ID、发件人、邮箱、主题、时间）：**5 列**，`邮件ID, 发件人, 邮箱, 主题, 时间`
- CSV数据行数：**49**
- 唯一ID数量：**49**
- 重复ID数量：**0**
- 在同一运行中重复采集已有批次，新增条数：**0**（重放前 5 个已采集ID，`parse_batch(replay_ids, seen_ids)` 返回空列表）
- 重复采集后，CSV是否增加记录：**否**，重写前后文件字节完全相同（`before == page_path.read_bytes()` 为 `True`）

**截图：** 回读数量、ID唯一性核对，以及同一次运行中重复采集新增0条的证据。

![重复采集新增 0 条](images/08_dedup.png)

说明：为什么这项验证能证明去重，而仅仅关闭程序后重新覆盖CSV不能证明？

答：因为「重复采集新增 0 条」是在**同一次运行、同一个 `seen_ids` 集合**里完成的：先真实采集 49 封（`seen_ids` 里已有 49 个ID），再把这 5 个ID原样喂回 `parse_batch()`，它逐个检查 `if mail_id in seen_ids: continue`，全部被跳过，因此新增 0 条。这验证的是**程序的去重逻辑本身**在起作用。而「关掉程序再重新覆盖 CSV」只能证明文件被写了一遍——程序重启后 `seen_ids` 是空的，它会把同样的 49 封再采一遍写进去，条数不变（还是49），看上去像「没重复」，其实**去重逻辑一次都没被触发**。换句话说，前者检验的是逻辑，后者检验的是文件；真正能区分「去重生效」和「根本没采到新数据」的，是**同一进程内往集合里塞一个已知ID，看它是否被拒**。

---

## 第四阶段：邮件详情与正文采集（第7—8课时）

### 1. 进入详情并返回

- 试采CSV本地路径：`private_data/mail_details_trial.csv`（仅本地核对，不要求提交）
- 先行测试的3封邮件代号：第 1 封 GitHub OAuth 通知（正文 490 字符）、第 2 封 GitHub 登录验证（933 字符）、第 3 封 GitHub PAT 通知（392 字符）
- 点击详情的定位方式：行内 `By.CSS_SELECTOR, ".mail-subject"`，用 `wd.execute_script("arguments[0].click()", subject_node)` 触发（JS 点击不受遮挡影响）
- 正文容器选择器：`BODY_CSS = ".mail-detail-content"`
- 返回列表和恢复位置的方法：`_go_back()` 用多个定位器依次尝试「返回 / Back」按钮，再退到 shadow DOM 里用 JS 查找并点击，最后兜底 `wd.back()`；返回后 `wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, SCROLL_CSS)))` 等列表回来，再 `execute_script("arguments[0].scrollTop = arguments[1]", get_box(), top)` 把滚动位置恢复到打开详情前
- 怎样重新定位滚动后的元素：QQ 邮箱列表是**虚拟渲染**的，滚出视口的邮件行会从 DOM 里消失。所以用 `scroll_to_mail(mail_id)` 先滚动容器直到 `f'{ROW_CSS}[data-mailid="{mail_id}"]` 重新出现在 DOM 里，再操作；`get_row()` 也始终按 ID 重新定位，而不是复用旧节点。

**截图：** 进入详情、读取正文、返回和恢复列表位置的关键代码。

![详情正文处理函数](images/09_detail_code.png)

### 2. 接入批次循环并核对

- 计划采集批次（通常3批；提前到末尾时说明）：**3 批**，与第三阶段一致（第1批 25、第2批 20、第3批 4）
- 正文CSV列数及表头（应为7列：邮件ID、发件人、邮箱、主题、时间、正文、附件文件）：**7 列**，`邮件ID, 发件人, 邮箱, 主题, 时间, 正文, 附件文件`
- 实际保存正文记录数：**49**
- 有可见文字的正文数：**49 / 49**（全部非空）
- 空正文或失败数及原因：**0**。个别邮件（如 GitHub 的纯文本通知）正文只有一两句，但没有空的。
- 与阶段3邮件ID范围不同的原因（相同时写"一致"）：**一致**——同一批 49 封，同样的 49 个ID，重复ID数 0。
- 原始CSV：`private_data/mail_details.csv`
- 公开CSV：`data/mail_details_public.csv`

| 样本 | 邮件代号 | 正文实际字符数 | 与详情可见文字是否一致 | 返回后能否继续 |
|---|---|---|---|---|
| 1 | 第1封 GitHub OAuth 通知 | 490 | 一致 | 能，正文以「Hey …」开头，与详情页可见文字相同 |
| 2 | 第2封 GitHub 登录验证 | 933 | 一致 | 能 |
| 3 | 第3封 GitHub PAT 通知 | 392 | 一致 | 能 |

**截图：** CSV回读数量、正文长度及脱敏后的正文核对样本。不要展示私人正文原文。

![正文采集结果](images/10_detail_result.png)

说明：怎样确认保存的是正文，而不是主题、摘要或整个页面？正文含换行时怎样统计邮件记录数？

答：① **确认是正文而不是摘要**：列表页里的 `.mail-subject` 只有主题一句话，详情页的正文容器 `.mail-detail-content` 里除了正文，还包含「以网页方式查看该邮件」之类的引用块。我用三重办法交叉验证：一是比较字数——列表摘要只有几十字，正文是几百字；二是看**开头**——正文以「Hey …」「您好，」「Reset your GitHub password」这类正文首句开头，而不是以主题开头；三是程序化检查正文里**不包含**主题行（GitHub 那封的主题是 `[GitHub] A first-party GitHub OAuth application has been added to your account`，正文开头是 `Hey gdk…!`，两者明显不同）。另外页面级的容器（`.frame-body`、`.mail-list-body` 等）文字量都在 500~800 字且混着侧边栏和工具栏文字，只有正文容器是干净的。
② **含换行时怎样统计条数**：**不能按文本行数数邮件**。正文里一个换行就是一行，一个邮件可能有好几十行。所以用 pandas 的 `read_records()` 回读 CSV，按**数据行**统计：`len(detail_df)` 得到 49（`csv` 的行结束符在 `utf-8-sig` + `newline=""` 下由 pandas 正确解析，正文里的 `\n` 被引号包裹，不会被当成行分隔符），再用 `detail_df["邮件ID"].nunique()` 交叉验证唯一性，两个数都是 49。

### 3. 选做：附件下载

- 是否选做：**未选做**
- 选做试采CSV：无
- 使用的无敏感练习附件类型：无
- 成功下载文件数：0
- 文件大小及完成状态：无
- 没有附件的邮件如何处理：正文中「附件文件」一列留空字符串，其余 7 列正常保存；本次 49 封里没有下载任何附件，避免把私人附件带出本机。

选做框架已写在 Notebook 单元13（`ATTACH_CSS = ".mail-detail-attach-card"`、`DOWNLOAD` 定位器、`download_attachments()` 函数），`DOWNLOAD_ATTACHMENTS` 保持 `False`，不执行。

---

## 问题与解决

- 遇到的问题、定位过程、修改及实测结果：
  1. **登录后页面元素取不到**：一开始只等 `WD` 打开页面就往下走，结果第二阶段采不到字段。原因是**页面打开 ≠ 已登录**。改为等左侧边栏的「收件箱」可点击（`EC.element_to_be_clickable`），最长 600 秒，扫码并完成独立密码验证后才继续。
  2. **QQ 邮箱登录态不持久**：浏览器重启后回到登录页。给浏览器加 `--user-data-dir=/home/pwuser/.cache/qqmail_profile` 把登录态存在本机配置目录（只在本机，未上传）。
  3. **界面语言不一致**：手册和中文写法用「收件箱」「返回」，而实际界面可能显示「Inbox」「Back」。定位方式改成 `//span[text()="收件箱" or text()="Inbox"]`、`//*[text()="返回" or text()="Back"]`，两种语言都能命中。
  4. **悬停不弹发件人卡片**（第一次运行在这里超时）：邮件列表是懒加载的，悬停时节点可能被重建，导致这一次鼠标移动没触发卡片。解决：悬停前先把鼠标移到时间上并等上一张卡片消失，卡片没出现就**重新定位该行再悬停**，最多试 3 次。
  5. **正文取不到**：`get_attribute("innerText")` 在新版 QQ 邮箱返回空字符串——正文被渲染在 **shadow DOM** 里，`textContent`、`innerText` 属性都取不到，只有 Selenium 的 `.text` 能拿到可见正文（实测 490/933/392 字符）。最终采用「先 `wd.find_element(...).text` 取正文容器可见文字，取不到再退回穿透 shadow DOM 逐行取文本」的两级策略，两种语种的邮件都能拿到完整正文。
  6. **滚动后判断不出新一批**：原来比较整批ID集合是否变化，但列表是虚拟渲染的，在同一屏内滚动时渲染窗口可能不变，整批集合却没变，导致等待超时。改为**只比较首行ID**，并把等待放宽到 60 秒。
  7. **正文里混进了私密内容**：采集到的正文包含账户用户名、邮箱地址和一次性验证码。脱敏规则因此从「≥7位数字」收紧到「**≥4位连续数字**」，邮箱、账号、用户名一并替换，公开副本里只剩可公开的部分。
- 尚未解决的问题或未完成步骤：附件下载为选做项，本次未做（框架已写好，`DOWNLOAD_ATTACHMENTS=False`）。其余四阶段全部完成，无未完成项。

---

## 思考题

1. 人工扫码完成了什么？程序如何判断已经登录？为什么不能只用固定等待？

   答：人工扫码完成的是**身份认证**——扫码让 QQ 邮箱把这次访问和我的账号绑定，扫码后还要在手机上点「确认登录」，再输入邮箱的独立密码，这两步合起来才换回一个有效会话。程序判断已登录的依据是**登录成功后才存在的界面元素**（左侧边栏的「收件箱」菜单项），而不是标题、网址或 HTTP 状态码：登录页返回的也是 200。
   不能只用固定等待（`time.sleep(30)`）的原因有两个：一是**快慢不匹配**——网络好时 3 秒就登录好了，固定等 30 秒纯属浪费；网络慢或要查验证码时 30 秒又不够，程序会在还没登录时就往下走，后面取字段全部失败；二是**没有证据**——固定等待只能推测「大概登录好了」，而等待条件是程序**自己看到了**登录成功的标志才算数。所以正确做法是「最长等 600 秒 + 一旦条件满足立刻继续」，既不浪费时间，也不会误判。

2. 为什么按邮件ID去重，而不按发件人或主题？结合自己的实测说明。

   答：因为**发件人和主题都不唯一**。实测数据里 49 封里有 19 封来自同一个发件人（GitHub 的各种通知），还有多封主题完全相同（都是 `[GitHub] Please reset your password` 或 `[GitHub] Please verify your device`）。若按发件人去重，会把 49 封压成个位数；若按主题去重，同样会丢掉大量不同的邮件。
   邮件ID是 QQ 邮箱给每个邮件消息分配的 `data-mailid`，形如 `ZC0021_Q7fNC5WM~gcu8msAo0n9N10`，**一封一个、且终身不变**，即使同一发件人、同样的主题、同一天发出，也各不相同。实测：3 批采集共 49 条，`nunique()` 得 49、`duplicated().sum()` 得 0，条数与唯一ID数完全相等；把前 5 个ID重放一遍，新增 0 条、CSV 字节不变。这说明按 ID 去重既不会误删、也不会漏判。

3. 列表摘要和详情正文有什么区别？返回列表后如何避免失效元素和漏采？

   答：**列表摘要**是 `.mail-subject` / `.mail-time` 那一行，只有主题一句话和时间几十个字，渲染在列表行里；**详情正文**是打开邮件后 `.mail-detail-content` 里的内容，通常几百字、还带换行和引用块，两者长度差一个数量级。另外详情页的正文被放在 **shadow DOM** 中，普通属性读取取不到，必须用 Selenium 的 `.text`。
   返回列表后要解决两个问题：
   - **失效元素**：QQ 邮箱的列表是虚拟渲染的，滚出视口的行会从 DOM 里删除，之前拿到的 WebElement 引用就失效了（`StaleElementReferenceException`）。解决方式是**不长期持有节点**，任何时候都按 `data-mailid` 重新定位（`get_row(mail_id)`），并且在 `parse_batch()`、`collect_batches()` 里对失效异常做重试；打开详情前先用 `scroll_to_mail()` 滚动到目标行重新出现在 DOM 中。
   - **漏采**：进入详情会改变页面的滚动位置，如果不管，返回列表时位置已经变了，下一封可能根本不在视口里。解决方式是在 `read_detail()` 的 `finally` 块里**无论如何都执行返回**：先 `_go_back()` 回到列表，等列表容器重新出现，再把 `scrollTop` 恢复到打开详情前记录的 `top`，最后等这封邮件的行重新出现在 DOM 里，确认「回到原位」后才处理下一封。这样即使正文读取失败（抛异常），`finally` 也会把状态复原，采集不会中断、也不会跳过。

4. 结合所选工具，说明一次真实问题的定位与修改。若使用AI，写明哪些建议经过自己的运行核对。

   答：以**「悬停弹不出发件人卡片」**为例。现象是第二阶段采第 10 封左右时抛 `TimeoutException`，堆栈指向 `EC.visibility_of_element_located((By.CSS_SELECTOR, EMAIL_CSS))`。定位过程：
   - 先看堆栈定位到「等邮箱卡片可见」这一步，而不是「找行」或「取文字」；
   - 再单独写脚本，**逐行**悬停 25 行的发件人并记录卡片的 class 与可见性，结果 23 行正常、**第 16、17 行的卡片根本没出现**；
   - 对比正常行与异常行，发现异常行的发件人也是 `einvoice`，说明不是特定发件人的卡片结构不同，而是**这一次鼠标移动没生效**——列表懒加载会重建节点，刚 `find_element` 到的节点在下一次交互时可能已经换了。
   修改：悬停前先把鼠标移到时间上并等上一张卡片消失；卡片没出现就**重新定位该行再悬停**，最多 3 次；每次尝试前都重新取 `time_node` / `sender_node`。改完后重跑，49 封全部采到，0 失败。
   **AI 的建议与我的核对**：AI 建议用 `get_attribute("innerText")` 读正文（这也是手册示例），但在我的实测里它对新版 QQ 邮箱**恒为空串**（正文在 shadow DOM 中），所以我改成以 Selenium 的 `.text` 为主、以穿透 shadow DOM 逐行取文本为辅，并**用 3 封试采（490/933/392 字符）实际跑通才敢用于正式采集**。AI 建议用整批ID集合变化判断新一批，实测**不可靠**（虚拟渲染下集合可能不变导致超时），我改成比较首行ID并实测3批正常推进才采纳。AI 给出的滚动容器选择器在中文界面可用，但我这台机器的界面是英文，实测匹配不到，于是改用实测能用的 `.ui-float-scroll-body:has(.mail-list-page-item)`。**所有选择器和取值方式都经过本机实测，没有直接照搬。**

---

### 4. 收尾：生成脱敏公开 CSV

原始邮件只保存在本机 `private_data/`，仓库里只放 `data/` 下的脱敏副本。

![三份脱敏公开CSV](images/11_public_csv.png)

| 文件 | 行数 | 列数 | 说明 |
|---|---|---|---|
| `data/mail_basic_public.csv` | 10 | 4 | 第二阶段采集的 10 封（发件人/邮箱/主题/时间） |
| `data/mail_pages_public.csv` | 49 | 5 | 第三阶段 3 批滚动采集的 49 封，多了 `邮件ID` 列 |
| `data/mail_details_public.csv` | 49 | 7 | 第四阶段同样的 49 封，追加 `正文`、`附件文件` 两列 |

脱敏规则：发件人 `GitHub` → `G*****`，邮箱 `noreply@github.com` → `n***@github.com`，正文中的邮箱地址、**4 位及以上连续数字**（一次性验证码）、手机号、证件号、登录账号与用户名一律替换为占位文字。原始 CSV（含明文邮件内容）**保留在本机 `private_data/`，不上传仓库**。

---

## 最终统一提交检查

- [x] 四阶段在同一份报告中，已区分必做和选做；未完成项如实说明。
- [x] 原仓库 `lab03/` 中包含自己补全的 `qqmail_lab03.ipynb`、三份公开CSV、报告和脱敏截图。
- [x] 原始邮件和私人附件保留在本地（`private_data/`，未上传），未上传Cookie、登录态文件、账号密码、`.env`或认证连接地址。
- [x] Notebook输出已检查（会话令牌 `sid`、登录账号、用户名均已替换为占位文字），GitHub上的图片和数据能正常打开。
- [x] 四阶段结束后统一上传实验三，学习通提交原作业仓库链接。

数据和截图的脱敏方法；各CSV之间怎样保持ID及字段对应关系：

- **脱敏方法**（`mask_name` / `mask_email` / `mask_body`）：发件人保留首字、其余替换为 `*`（`GitHub` → `G*****`）；邮箱保留首字符和域名（`noreply@github.com` → `n***@github.com`）；正文与主题中的邮箱地址、**4 位及以上连续数字**（一次性验证码、号码）、手机号、证件号一律替换为占位文字（`[邮箱已脱敏]`、`[数字已脱敏]`）。Notebook 的输出另行做了同样规则的清洗，URL 中的 `sid` 会话令牌、登录账号与用户名全部替换。截图只截浏览器内容区，不含地址栏。
- **三份CSV的对应关系**：三者同源，**邮件ID 是主键**。`mail_basic_public.csv`（10 行 4 列）是第二阶段的前 10 封；`mail_pages_public.csv`（49 行 5 列）是第三阶段 3 批滚动采集的列表数据，多了 `邮件ID` 列；`mail_details_public.csv`（49 行 7 列）是第四阶段在同样的 49 个ID 上追加 `正文`、`附件文件` 两列。三份的行序一致，`mail_pages` 与 `mail_details` 的邮件ID集合相同、顺序相同（阶段4复用阶段3的采集顺序），因此可以按ID一一对应回原始记录。

如使用AI，简述它帮助了什么，以及自己编写、修改、运行和核对了什么：

AI 帮我做了三件事：① **摸清页面真实结构**——用脚本在真实浏览器里逐项验证了邮件行、发件人、主题、时间、悬停卡片、滚动容器、正文容器、返回按钮共 8 个选择器，并记录了每个选择器的实际命中数量；② **改进了代码**——采用了我提供的「悬停失败重试」「逐级读取正文」「只比较首行ID判断新一批」「滚动到目标行再操作」四处加固写法；③ **生成脱敏与报告**——写出了脱敏函数并据此清洗了 Notebook 输出和公开 CSV。
自己做的部分：所有代码都在**课程 JupyterLab 容器内用 `jupyter nbconvert --execute` 真实执行**（14 个代码格全部有输出、0 报错），四阶段的运行日志（25+20+4=49、重复ID 0、重放新增 0、49/49 正文非空）都是实测输出；正文取值方式是我逐个候选元素实测 `innerText`/`textContent`/`.text` 后才定的；脱敏规则由我把「≥7位数字」收紧到「≥4位数字」，因为实测正文里出现过 6 位的一次性验证码；公开 CSV 是回读核对后才确认的（10/4、49/5、49/7 列，无明文验证码、账号与用户名）。

---

## 附：截图清单

| 文件 | 内容 |
|---|---|
| `images/01_env_tools.png` | 单元1：Selenium 版本、浏览器启动、显示服务就绪 |
| `images/02_login.png` | 单元2：扫码等待与「登录成功」输出 |
| `images/login_qr.png` | 本人扫描用的登录二维码 |
| `images/03_selectors.png` | 单元3：8 个关键选择器常量 |
| `images/04_parse_fields.png` | 单元4：`get_ids` / `read_list_mail` 解析函数 |
| `images/05_csv_save.png` | 单元5—6：采集 10 封 + pandas 保存与回读 |
| `images/06_scroll_code.png` | 单元7：滚动容器、批次解析与滚动循环 |
| `images/07_batch_log.png` | 单元8：3 批采集日志与条数核对 |
| `images/08_dedup.png` | 单元9：重放已采集ID，新增 0 条、CSV 未变 |
| `images/09_detail_code.png` | 单元10：`read_detail` / `_go_back` / `scroll_to_mail` |
| `images/10_detail_result.png` | 单元11—12：3 封试采正文长度与 49 封正式结果 |
| `images/11_public_csv.png` | 收尾单元：三份脱敏公开 CSV 的行数与列数 |
