# API017 随访记录执行与提交（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 随访记录执行与提交 |
| 用例集编号 | API017 |
| 接口地址 | `/recordFollowUp/queryRecordById/{recordId}` |
| 请求方式 | GET |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 患者已有待完成随访记录

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 查询随访记录问卷详情（正常流程） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：recordId=1（`GET /recordFollowUp/queryRecordById/1`） | 200 | success=true，code=SUCCESS；data 含问卷题目、选项及已填答案 |  |
| 按随访状态查询患者（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"status":"002001"} | 200 | success=true，code=SUCCESS；返回患者随访状态均为 002001（未完成） |  |
| 查询不存在的随访记录（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：recordId=999999（`GET /recordFollowUp/queryRecordById/999999`） | 200 | success=false，code=BUSINESS_ERROR 或 data=null，message 提示随访记录不存在 |  |
| 删除他人随访记录（越权） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：recordId=不属于当前用户的记录（`POST /recordFollowUp/deleteRecord/{recordId}`） | 200 | success=false，code=BUSINESS_ERROR 或 PERMISSION_ERROR，message 提示无权操作；记录未被删除 |  |
