# API014 调查问卷管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 调查问卷管理 |
| 用例集编号 | API014 |
| 接口地址 | `/recordTemplate/queryTemplateByPage` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 该护士名下已存在问卷模板

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 按当前登录用户分页查看问卷（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10} | 200 | success=true，code=SUCCESS；data.list 仅含当前用户创建的问卷 |  |
| 查看问卷全部信息（含问题与选项） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=1（`POST /recordTemplate/queryTemplateById/1`） | 200 | success=true，code=SUCCESS；data 含 title 与 problemList，每道题含选项明细 |  |
| 修改问卷状态为停用（正常流程） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=1，参数 status=0（`POST /recordTemplate/updateTemplateStatus/1`） | 200 | success=true，code=SUCCESS；再次查询该问卷状态为停用 |  |
| 查看不存在的问卷（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=999999（`POST /recordTemplate/queryTemplateById/999999`） | 200 | success=false，code=BUSINESS_ERROR 或 data=null，message 提示问卷不存在 |  |
