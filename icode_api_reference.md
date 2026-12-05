# iCode 后台接口速查

面向复用：这些接口来自 iCode 教师后台（`icode-admin.youdao.com`），全部由油猴脚本 `icode-oneclick-publish.user.js` 实测得出。

文档里每条接口都标了**脚本里的实际调用位置**，便于对照源码。

---

## 0. 基本约定

### 0.1 域名与鉴权

| 项 | 值 |
| --- | --- |
| API 域名 | `https://icodecontest-online-api.youdao.com` |
| 后台页面 | `https://icode-admin.youdao.com`（备用 `icode-admin-ext.youdao.com`） |
| 代码页 | `https://oj.youdao.com` |
| 鉴权 | 浏览器 Cookie，`credentials: 'include'` |
| 响应外壳 | `{ code: 0, msg: "...", data: ... }`，`Number(code) === 0` 才算成功 |
| 未登录 | `code` 非 0，`msg` 为 `needLogin` |

脚本里的统一封装（`icode-oneclick-publish.user.js:763`）：

```js
const API = location.protocol + '//icodecontest-online-api.youdao.com';
const jget  = async (path) => { /* fetch(API+path, {credentials:'include'}) */ };
const jpost = async (path, body) => { /* POST + JSON body */ };
```

两者都会在 `code !== 0` 时抛 `Error(msg)`。

### 0.2 参数格式

| 项 | 规则 |
| --- | --- |
| GET 参数 | 全部走 query string |
| POST 参数 | **JSON body**（`Content-Type: application/json`） |
| POST 用 form 编码 | 返回 **HTTP 415** |
| 数值字段 | 传字符串更稳（`"123"` 而非 `123`），部分接口对类型敏感 |
| 分页 | 请求 `page`（从 1 开始）+ `size`，响应 `data = { list, total, pages }` |
| 翻页终止 | `page >= Number(data.pages)` 或 `list.length === 0` |

> 踩坑记录：Playwright 里 `context.request.post(url, data=...)` 发的是 **JSON**，`form=` 才是 urlencoded。照抄时别把 `data=` 换成 form 编码。

### 0.3 页面 URL 结构

```
https://icode-admin.youdao.com/#/class/{classId}/{youdaoCourseId}?sourceType={sourceType}
                                       └─班级ID─┘ └──有道课程ID──┘
```

脚本解析函数 `pageCtx()`（`icode-oneclick-publish.user.js:783`）：

```js
const m = hash.match(/^#\/class\/(\d+)(?:\/(\d+))?/);
return { classId: m[1], youdaoCourseId: m[2] || '', sourceType: q.sourceType || 'xbk' };
```

`sourceType` 缺省为 `'xbk'`。取值只有 `xbk` / `group` 两种。

---

## 1. 班级列表

```
GET /api/admin/class/getClassList?page=1&size=20
```

| 参数 | 说明 |
| --- | --- |
| `page` / `size` | 分页 |

响应 `data.list[]` 每项含班级 `id`、班级名等。

**脚本用途**：班级列表倒序显示。脚本在 `fetch` / `XMLHttpRequest` 层劫持该接口的响应（`icode-oneclick-publish.user.js:49-101`），先翻完所有页拿到全量，再 `reverse()` 重新切片，让最新建的班级排在最前。失败时静默回退原始响应。

---

## 2. 课程与课时（按班级）★核心

```
GET /api/admin/course/getTuringCoursesByClass
    ?page=1&size=999&classId={classId}&sourceType={sourceType}&fillLesson=true
```

| 参数 | 说明 |
| --- | --- |
| `classId` | 班级 ID，来自 URL |
| `sourceType` | `xbk` / `group`，影响班级维度过滤 |
| `fillLesson` | **必须传 `true`**，否则不返回 `lessonList` |
| `page` / `size` | 固定 `1` / `999`，一次取完 |

响应：

```jsonc
{
  "data": {
    "list": [{
      "turingCourseId": 259,        // 也可能是 id，两个都试
      "id": 259,
      "turingCourseTitle": "C++ 入门班",
      "lessonList": [
        { "id": 2590, "title": "第3课 循环", "orderNum": 3 }
      ]
    }]
  }
}
```

**脚本用途**：
- 发题流程用它定位课程+课时（`icode-oneclick-publish.user.js:879`）
- 代码快照流程同上（`:1359`）

**关键坑**：`sourceType` 不匹配时该接口仍返回成功，但 `lessonList` 里**没有**你要的课时——这个错误不会由接口抛出，而是脚本自己 `find()` 失败后 `throw`。发布流程会 `group`/`xbk` 双重尝试，快照流程没有，所以快照更容易踩到。

---

## 3. 课程与课时（按有道课程）★兜底

```
GET /api/admin/course/getTuringCoursesByYoudaoCourseIdFillLesson
    ?page=1&size=999&youdaoCourseId={youdaoCourseId}
```

| 参数 | 说明 |
| --- | --- |
| `youdaoCourseId` | URL **末段**数字（`#/class/9971/285596` → `285596`） |

响应结构与接口 2 相同，但：

- 字段名是 `turingCourseId`（或 `id`），与接口 2 可能不同
- **`lessonList[].id` 与接口 2 的课时 ID 不属于同一 ID 空间**

**脚本用途**（`icode-oneclick-publish.user.js:1074` `youdaoCourseLessons()`）：

1. 精确标题匹配
2. 失败时放宽为**双向包含匹配**（`t.includes(target) || target.includes(t)`），只有唯一命中才采用
3. 全部课时作为 `{ turingCourseId, lessonId }` 候选，喂给接口 5 的探测循环

**精品课场景**：课程来源为精品课时，接口 2 的 `lessonList` 里不含该课时。v0.4.37 起脚本会退回本接口按 `youdaoCourseId` 取课时（`icode-oneclick-publish.user.js:1370-1379`）。

---

## 4. 课时题目列表（含发布状态）

```
GET /api/admin/lesson/getProblemListPublishTypeOfLessonWithClass
    ?lessonId={lessonId}&type={type}&classId={classId}
```

| 参数 | 说明 |
| --- | --- |
| `lessonId` | 课时 ID |
| `type` | 见下方枚举 |
| `classId` | 班级 ID |

`type` 枚举：

| 值 | 含义 |
| --- | --- |
| `1` | 课堂演练 |
| `2` | 课后作业 |

响应 `data` 直接是**数组**（不是分页对象）：

```jsonc
[{
  "id": 26739,
  "title": "生日",
  "orderNum": 1,
  "problemType": 2,
  "publishType": 1
}]
```

| 字段 | 说明 |
| --- | --- |
| `publishType` | `1` = 已发布；其它 = 未发布 |
| `problemType` | 见下方枚举（**与接口 8 的 `type` 不是一个语义**） |
| `orderNum` | 题目顺序，用于排序 |

`problemType` 枚举（本接口内可信）：

| 值 | 含义 |
| --- | --- |
| `1` | 选择题 |
| `2` | 编程题 |
| `3` | 填空题 |

**脚本用途**：发题流程算「下一题」（`icode-oneclick-publish.user.js:798` `loadProblems()`）；快照流程拿标题、顺序和题型兜底（`:1414`）。

---

## 5. 学生列表（含题目与作答摘要）★核心

```
GET /api/admin/class/getXbkClassStudents     ← xbk 班级实际使用
GET /api/admin/class/getStudentList          ← 旧路径，部分环境仍可用
    ?page=1&size=50
    &lessonId={lessonId}
    &type={type}
    &turingCourseId={turingCourseId}
    &classId={classId}
    &sourceType={sourceType}
```

> **路径会变**。实测（2026-12）网页原生刷新学生表格调用的是 `getXbkClassStudents`，而早期脚本用的是 `getStudentList`。用错路径时后端返回 `{code: 非0, msg: "error"}`——注意 `msg` 就是字面量 `error`，看不出是路径问题。
>
> 脚本 v0.4.38 起两个路径都试，并缓存成功的那个（`icode-oneclick-publish.user.js:1059`）：

```js
const STUDENT_LIST_APIS = ['/api/admin/class/getXbkClassStudents', '/api/admin/class/getStudentList'];
let goodStudentListApi = null;   // 成功后固定复用，避免每页都多打一次失败请求
```

`size` 用 **50**（与网页原生请求一致）。早期用 200 是未验证的假设。

响应 `data = { list, total, pages }`，`list[]` 每名学生：

```jsonc
{
  "userId": 123,                 // 也可能是 studentUserId / studentId / id / uid
  "noteName": "邱浩锴",           // 备注姓名
  "userNickName": "学员6658",     // 学生昵称
  "problems": [                  // 也可能叫 problemList / lessonProblems / lessonProblemList
    {
      "problemId": 101,
      "problemType": 2,
      "lessonProblemType": 2,    // 注意：这个字段不可靠，别用来判题型
      "orderNum": 1,
      "studentAnswer": "B",      // 选择题/填空题的作答，字段名各版本不一
      "isCorrect": true,         // 判定，字段名各版本不一
      "submitTime": "2026-09-13 18:27:33"
    }
  ]
}
```

**关键点**：

1. `problems` 是否非空，取决于 `lessonId` / `turingCourseId` / `sourceType` **三者组合**是否匹配。取不到就换组合重试。
2. 学生条目里 `lessonProblemType` 与 `problemType` 可能都缺失或语义漂移，**不要**用它判选择题/填空题。
3. **选择题/填空题的作答和判定直接挂在这里**，不必调接口 6。

**脚本用的字段候选**（`icode-oneclick-publish.user.js:1115` `readProblem()`）：

```js
// 学生 ID
['userId', 'studentUserId', 'studentId', 'id', 'uid']
// 题目数组
['problems', 'problemList', 'lessonProblems', 'lessonProblemList']
// 作答（排除 answer/correctAnswer，那些是题解）
['studentAnswer', 'userAnswer', 'answerContent', 'myAnswer',
 'commitContent', 'optionAnswer', 'answerList', 'chooseAnswer']
// 判定
['isCorrect', 'correct', 'rightFlag', 'answerStatus', 'passFlag']
// 提交时间
['submitTime', 'submitAt', 'lastSubmitTime', 'commitTime']
```

**探测策略**（`icode-oneclick-publish.user.js:1388-1401`）：

脚本会枚举所有 `(turingCourseId, lessonId)` × `(sourceType)` 组合，对每组调本接口的**第 1 页**，用

```js
score = list.reduce((sum, stu) => sum + studentProblems(stu).length, 0)
```

打分，取「带题目最多」的那组。日志形如：

```
[iCode 助手] 探测 259:2590 xbk 18 人 176 题目
```

`score > 0` 立即停止探测；全部为 0 则报错并打印各组合结果。

---

## 6. 某学生某题的提交记录

```
POST /api/course/lesson/problem/mySubmission
Content-Type: application/json
```

请求体：

```json
{
  "page": 1,
  "size": 100,
  "courseId": "123",
  "lessonId": "456",
  "problemId": "101",
  "lessonProblemType": 2,
  "studentUserId": "789"
}
```

| 字段 | 说明 |
| --- | --- |
| `courseId` | `turingCourseId`，不是 `youdaoCourseId` |
| `lessonProblemType` | 题型的**另一种**取值，与接口 4 的 `problemType` 不同 |

响应 `data = { list, total, pages }`，`list[]` 每项：

| 字段 | 说明 |
| --- | --- |
| `id` | 提交 ID，可用于接口 7 |
| `code` | 提交代码 |
| `status` | 见 §10 状态码表 |
| `score` | 得分 |
| `submitTime` | `2026-09-13 18:27:33` |

**脚本用途**（`icode-oneclick-publish.user.js:1324` `fetchSubmissions()`）：只用于**编程题**取代码和提交时间。选择题/填空题若已在接口 5 拿到答案，就不调这个接口（省请求）。

`lessonProblemType` 传不进去时，脚本会退回不传该字段再试一次。

**取最新一条**（`:1339` `latestSubmission()`）：

```js
const time = Date.parse(String(sub.submitTime || '').replace(/-/g, '/')) || 0;
```

注意 `replace(/-/g,'/')`——Safari 里 `new Date('2026-09-13 18:27:33')` 会返回 `Invalid Date`。

---

## 7. 提交的错误信息

```
GET /api/problem/getTestDetail?submissionId={submissionId}
```

响应 `data.errorMsg`。编译错误（CE）时用它取报错原文。

---

## 8. 题目详情 ★

```
POST /api/course/lesson/problem/detail
Content-Type: application/json
```

请求体：

```json
{ "courseId": "123", "lessonId": "456", "problemId": "101", "lessonProblemType": 2 }
```

`lessonProblemType` 可省略；部分课时不接受该字段，会报错。脚本的兜底是**不带该字段重试一次**（`icode-oneclick-publish.user.js:1199`）。

响应 `data`（实测编程题原文）：

```jsonc
{
  "id": 26739,
  "title": "生日",
  "description": "小图灵想调查学校 OI 组每个同学的生日……",
  "inputDescription": "输入共有 $n + 1$ 行……",
  "outputDescription": "输出共有 $n$ 行……",
  "samples": [
    { "inputSample": "3\n...", "outputSample": "Hanwu\n...", "testCaseId": "..." }
  ],
  "hint": "数据保证，$1<n<100$……",
  "language": [{ "name": "C" }, { "name": "C++" }, { "name": "Python3" }],
  "problemNo": "P26739",
  "timeLimit": 1000,
  "memoryLimit": 256,
  "difficulty": "入门",
  "score": 100,
  "tags": [{ "name": "knowledge", "list": ["排序"] }],
  "type": 1,
  "template": "{}",
  "judgeType": 1,
  "hasAnswer": true,
  "answer": "[题解视频](https://...mp4)",
  "passRate": 30
}
```

### 8.1 三个致命坑

**坑 1：`type` 字段不可信**

上万行编程题也返回 `"type": 1`。**不要**把它当「1=选择题」用。

脚本按**内容**判型（`icode-oneclick-publish.user.js:1150` `guessProblemType()`）：

```js
function guessProblemType(detail) {
  if (!detail) return null;
  if (normalizeOptions(detail).length) return 1;                              // 有选项 → 选择题
  if (Array.isArray(detail.language) && detail.language.length) return 2;       // 有语言 → 编程题
  if (Array.isArray(detail.samples) && detail.samples.some(s => s?.inputSample != null)) return 2;
  if (detail.template != null || detail.judgeType != null || detail.problemNo) return 2;
  return null;
}
```

**坑 2：`answer` 是题解，不是答案**

```json
"answer": "[题解视频](https://ydschool-video.nosdn.127.net/...mp4)"
```

别把它当学生作答。脚本的作答字段候选里**故意排除**了 `answer` 和 `correctAnswer`。

**坑 3：选择题的选项字段名未知**

实测数据里没见过选择题，所以选项字段名是**推测**的。脚本 `normalizeOptions()`（`icode-oneclick-publish.user.js:1215`）先按候选名试：

```js
// 列表
['optionList', 'options', 'optionInfoList', 'problemOptionList',
 'choiceList', 'choiceOptions', 'choices', 'items']
// 标号
['optionKey', 'optionLabel', 'key', 'label', 'optionIndexStr',
 'optionIndex', 'index', 'optionNum', 'sort']
// 文本
['optionContent', 'content', 'optionText', 'text',
 'optionValue', 'value', 'option', 'description']
```

全部未命中时，扫描整个对象里的数组（跳过 `sample|example|test|hint|tip|prompt|input|output|case` 这些 key），取第一个「2~10 个元素、至少半数能解析出文字」的数组。

**遇到解析失败时，脚本会打印可复制的原始结构**：

```
[iCode 助手] 未解析到选项 raw『26739』: {"id":26739,"title":"生日",...}
```

把这条 JSON 贴出来就能精确适配。

### 8.2 字段用途映射

脚本 `formatProblemInfo()`（`icode-oneclick-publish.user.js:1252`）把详情拼成 xlsx 第 2 行的文本：

| 输出行 | 来源字段（按优先级） |
| --- | --- |
| 题目名称 | `title` / `problemTitle` / `name` |
| 题目描述 | `description` / `problemDescription` / `desc` / `content`(字符串时) |
| 选项 | 见 §8.1 坑 3 |
| 输入描述 | `inputDescription` / `inputDesc` / `input` |
| 输出描述 | `outputDescription` / `outputDesc` / `output` |
| 样例 N | `samples` / `sampleList` / `exampleList` / `examples` → `inputSample`+`outputSample` |
| 提示 | `hint` / `tips` / `prompt` |

---

## 9. 发布题目

```
POST /api/admin/lesson/publishLessonProblem
Content-Type: application/json
```

请求体：

```json
{
  "lessonId": 456,
  "problemIdList": [101, 102],
  "type": 2,
  "classId": "9971"
}
```

**覆盖语义**：`problemIdList` 是发布后的**完整集合**。要「追加一题」必须把已发布的 ID 一起带上，否则会把别人的题撤下。

**脚本做法**（`icode-oneclick-publish.user.js:919-927`）：

```js
problemIdList: allHomework
  ? problems.map(p => p.id)                       // 全部发布
  : published.map(p => p.id).concat(next.id)      // 已发布 ∪ 下一题
```

提交前会**重新拉一次**题目列表（`:909`），因为查询期间别人可能也发了题，拿旧集合提交会撤掉别人的。题目状态变化时抛 `题目状态已变化，请重新点击确认`。

响应 `code === 0` 表示成功；脚本额外检查 `res.code !== 0` 再抛错一次（`jpost` 已检查过，这里是双保险）。

---

## 10. 学情报告分数（oj.youdao.com）

报告页是 **Next.js 服务端渲染**，分数直接内嵌在 HTML 的 `__NEXT_DATA__` 里，不需要打开标签页，也不需要任何 API。

```
GET https://oj.youdao.com/wap/studyingReport/{reportId}
```

页面里找：

```html
<script id="__NEXT_DATA__" type="application/json">{...}</script>
```

取值路径：

```
props.pageProps.reportDetail.examInfo.score
```

**脚本实现**（`icode-oneclick-publish.user.js:371-401`）：

1. 用 `GM_xmlhttpRequest`（`withCredentials: true`，timeout 20000）拉 HTML
2. 正则抽 `__NEXT_DATA__` 的 JSON
3. `JSON.parse` 后取 `score`，非有限数字则抛错
4. 失败时**回退**为 `GM_openInTab` 打开报告页，靠 `GM_setValue` 传结果回来（并发上限 3）

**跨页通信机制**（这套 token 也是脚本自定义的，不是后台接口）：

| Key | 用途 |
| --- | --- |
| `icode-score-job:{uuid}` | 后台页写入任务 → 报告页读 `?icodeScoreJob={uuid}` → 写回 `{done, score, error}` |
| `icode-viewer:{uuid}` | 代码页通过 `?icodeViewer={uuid}` 上报存活状态，管理页据此复用标签页 |

---

## 11. 状态码 → 中文

脚本 `statusText()`（`icode-oneclick-publish.user.js:1052`）的映射表：

| 接口 `status` | 中文 |
| --- | --- |
| `Accepted` / `AC` | 答案正确 |
| `Wrong Answer` / `WA` | 答案错误 |
| `Compile Error` / `CE` / `Compilation Error` | 编译错误 |
| `Runtime Error` / `RE` | 运行错误 |
| `Time Limit Exceeded` / `TLE` | 运行超时 |
| 含 `Partial` | 部分正确（可能带分数） |

未命中任何键时原样返回 `status`。

判定列（`verdictOf()`）：只有 `答案正确` 开头才算 ✅，其余 ❌；**状态为空时留空**，避免把「未取到结论」误报成错误。

---

## 12. 完整取数流程：全员最新代码快照

脚本 `runSnapshot()`（`icode-oneclick-publish.user.js:1353`）的实际流程：

```
1. pageCtx()              → classId, youdaoCourseId, sourceType
2. readCascader()         → 顶部筛选的课程名/课时名/类型
3. 接口 2                 → 匹配课程，拿 lessonList
4. 接口 3（兜底）          → 课程来源=精品课、接口 2 无课时时，按 youdaoCourseId 取课时
5. 组装候选               → (turingCourseId, lessonId) 去重，最多 3~6 组
6. 接口 5 探测             → 每组 × 3 种 sourceType，取「带题目最多」的组合
7. 接口 4                 → 题目标题 / orderNum / 题型兜底
8. 接口 8（每关一次，并发 6） → 题目详情，判型 + 拼 xlsx 第 2 行
9. 对每个 (学生 × 题目)：
     ├─ 选择题/填空题且有答案 → 直接用接口 5 的数据，跳过接口 6
     └─ 编程题/无答案        → 接口 6 取提交记录，取 submitTime 最新的那条
10. 导出 xlsx
```

并发统一用 `collectScoreBatch()`（`:629`），`SCORE_CONCURRENCY = 6`，任一任务抛错即停止派发新任务。

**xlsx 结构**（`buildWideRows()`，`:1297`）：

| 行 | 内容 |
| --- | --- |
| 第 1 行 | 表头：`学生姓名`、`学生昵称`、`第N关代码`、`第N关是否正确`、`第N关提交时间`、`第N关状态` |
| 第 2 行 | 题目信息（接口 8 的文本，每关占一格） |
| 第 3 行起 | 每名学生一行 |

选择题/填空题的**提交时间列留空**（只有一次作答机会，该数据无意义）。

---

## 13. 完整取数流程：发下一题

脚本 `doPublishNext()`（`icode-oneclick-publish.user.js:867`）：

```
1. pageCtx()                    → classId
2. readCascader()               → 课程/课时/类型
3. 接口 2                       → 课程唯一匹配（匹配到多个则报错）
4. 课时定位双路校验：
     ├─ 接口 2 的 lessonList 精确匹配
     └─ 页面 Cascader 的 React fiber 里读原生选项（selectedNativeLesson）
     → 两者 ID 不一致时停止发布
5. 接口 4                       → 题目列表 + 发布状态
6. 选「下一题」                 → publishType !== 1 的第一道（或最早的空洞）
7. 接口 4 再拉一次               → 防并发覆盖
8. 接口 9                       → 发布（覆盖语义：已发布 ∪ 下一题）
9. 点击工具栏原生 reload 图标
```

「发全部课后题」走同一流程，`type` 强制为 `2`，`problemIdList` 为全部题目。

---

## 14. 已知坑汇总

| 坑 | 现象 | 解法 |
| --- | --- | --- |
| **HTTP 415** | POST 报错 | 用 JSON body，不要 form-urlencoded |
| **课时 ID 混用** | 「学生有、题目空」 | 接口 2 与接口 3 的 `lessonList[].id` 不是同一空间，分别试 |
| **`sourceType` 不匹配** | 接口 2 成功但找不到课时；接口 5 返回空列表 | `xbk` / `group` 都试一遍 |
| **`fillLesson` 忘传** | 接口 2 不返回 `lessonList` | 必须 `fillLesson=true` |
| **发布是覆盖语义** | 只传新题会把旧题撤下 | `problemIdList` = 已发布 ∪ 新题 |
| **`problems` 字段名不统一** | 学生题目列表空 | 依次试 `problems`/`problemList`/`lessonProblems`/`lessonProblemList` |
| **接口 8 的 `type` 不可信** | 编程题被判成选择题 | 按内容判型（§8.1 坑 1） |
| **接口 8 的 `answer` 是题解** | 题解视频链接被当成学生答案 | 作答候选里排除 `answer` |
| **选择题选项字段未知** | 选项拿不到 | 扫描数组兜底 + 打印 raw 结构（§8.1 坑 3） |
| **`lessonProblemType` 不可靠** | 题型判断错误 | 用接口 4 的 `problemType`，或接口 8 内容判型 |
| **`submitTime` 带短横线** | Safari 里 `Date.parse` 返回 `NaN` | `replace(/-/g,'/')` |
| **Next.js 报告页** | 直接找 API 找不到 | 分数在 HTML 的 `__NEXT_DATA__` 里 |

---

## 15. 调试技巧

### 15.1 在控制台直接调

页面在 `icode-admin.youdao.com` 时，Cookie 会自动带上：

```js
const API = 'https://icodecontest-online-api.youdao.com';
const r = await fetch(API + '/api/admin/course/getTuringCoursesByClass?page=1&size=999&classId=9971&sourceType=xbk&fillLesson=true', {credentials:'include'});
console.log(await r.json());
```

POST：

```js
await fetch(API + '/api/course/lesson/problem/detail', {
  method: 'POST',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({courseId:'259', lessonId:'2590', problemId:'26739'}),
}).then(r => r.json());
```

### 15.2 脚本的现有诊断日志

| 日志 | 位置 | 含义 |
| --- | --- | --- |
| `探测 259:2590 xbk 18 人 176 题目` | `:1396` | 某组合下的学生数与题目总数 |
| `未解析到选项 raw『id』: {...}` | `:1505` | 判为选择题但选项字段没命中，附原始 JSON |
| `班级接口未匹配到课时，改用有道课程接口` | `:1374` | 触发了精品课兜底 |
| `课时标题未精确匹配，采用宽松匹配` | `:1096` | 标题有差异，走了包含匹配 |
| `学生数据缺少题目字段，改用课时题目组合` | `:1448` | 接口 5 的 `problems` 为空，退回接口 4 × 学生全组合 |
| `未取到题目作答` | `:1461` | 探测全部失败，弹窗 + 打印学生/题目样本 |
| `该课时下没有学生（探测：...）` | `:1402` | 探测全部为 0 人 |

### 15.3 常用定位手法

- **学生列表为空** → 先看日志里各组合的人数，全是 0 则 `sourceType` 或课时 ID 有问题
- **选项拿不到** → 抓 `未解析到选项 raw` 那条 JSON，看哪个字段是数组
- **课时找不到** → 看 URL 末段 `youdaoCourseId` 是否存在；对比接口 2 与接口 3 的课时标题

---

## 16. 未验证 / 待补充

以下是脚本里存在但**本次实测没覆盖到**的部分，遇到时请留意：

| 项 | 状态 |
| --- | --- |
| 选择题的选项字段名 | 全靠候选名 + 数组扫描猜测，未见过真实响应 |
| 填空题的作答字段 | 同上，按选择题的逻辑处理 |
| `lessonProblemType` 的完整枚举 | 只知道与 `problemType` 不同，具体取值未整理 |
| 接口 7（`getTestDetail`） | 文档记自早期版本，当前脚本未调用 |
| 多选题/判断题 | 未遇到，可能各有独立字段 |