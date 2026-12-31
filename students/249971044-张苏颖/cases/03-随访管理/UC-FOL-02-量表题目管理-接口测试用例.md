# API013 量表题目管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 量表题目管理 |
| 用例集编号 | API013 |
| 接口地址 | `/recordProblem/addProblem` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 题库中已存在问题分类

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 批量新增题目（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"questionType":"001","description":"造口周围皮肤是否发红","list":[{"description":"从不","score":0},{"description":"偶尔","score":1}]} | 200 | success=true，code=SUCCESS；`POST /recordProblem/queryBaseProblemByPage` 可查到该题目 |  |
| 分页查询题目（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"questionType":"001","description":""} | 200 | success=true，code=SUCCESS；data.list 含 id、description、questionType |  |
| 题目描述为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"questionType":"001","description":"","list":[{"description":"从不","score":0}]} | 200 | success=false，code=BUSINESS_ERROR，message 提示题目描述不能为空 |  |
| 新增题目时选项为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"questionType":"001","description":"造口周围皮肤是否发红","list":[]} | 200 | success=false，code=BUSINESS_ERROR，message 提示选项不能为空 |  |
