# API015 问卷题目（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 问卷题目 |
| 用例集编号 | API015 |
| 接口地址 | `/recordProblem/queryBaseProblemByPage` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已登录取得 token
- 题库已初始化

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 分页+条件查询题目（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"questionType":"001","description":"皮肤"} | 200 | success=true，code=SUCCESS；返回题目描述均包含「皮肤」 |  |
| 查询题目详情（正常流程） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=1（`POST /recordProblem/queryDetailProblem/1`） | 200 | success=true，code=SUCCESS；data 含题目描述与全部选项及分值 |  |
| 修改题目描述为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"id":1,"questionType":"001","description":"","list":[{"description":"从不","score":0}]} | 200 | success=false，code=BUSINESS_ERROR，message 提示题目描述不能为空 |  |
| 删除被问卷引用的题目（异常） | Content-Type: application/json<br>Authorization: ${token} | 请求体：{"id":1}（`POST /recordProblem/deleteProblem`） | 200 | success=false，code=BUSINESS_ERROR，message 提示该题目已被问卷引用，不允许删除 |  |
