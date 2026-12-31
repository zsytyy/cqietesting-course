# API012 量表（问卷模板）管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 量表（问卷模板）管理 |
| 用例集编号 | API012 |
| 接口地址 | `/recordTemplate/addTemplate` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 题库中已存在问题数据

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 创建量表模板（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"title":"造口患者术后生活质量量表","desc":"术后一个月评估","type":"001","problemList":[{"id":1},{"id":2}]} | 200 | success=true，code=SUCCESS；`POST /recordTemplate/queryTemplate` 可查到该模板，题目数量与提交一致 |  |
| 分页查询量表基本信息（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"title":"","type":""} | 200 | success=true，code=SUCCESS；data.list 含 id、title、desc、type，data.total ≥ 1 |  |
| 量表标题为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"title":"","desc":"无标题","type":"001","problemList":[]} | 200 | success=false，code=BUSINESS_ERROR，message 提示标题不能为空 |  |
| 删除不存在的量表（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=999999（`DELETE /recordTemplate/deleteTemplate/999999`） | 200 | success=false，code=BUSINESS_ERROR，message 提示模板不存在 |  |
