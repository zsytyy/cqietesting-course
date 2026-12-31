# API016 随访计划管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 随访计划管理 |
| 用例集编号 | API016 |
| 接口地址 | `/recordFollowUp/releaseRecord` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 已存在患者与启用状态的问卷模板

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 按患者批量发布随访记录（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"patientIds":[1,2],"templateId":1,"releaseTime":"2026-12-31 10:00:00","deadline":7} | 200 | success=true，code=SUCCESS；`POST /recordFollowUp/queryFollowUpByPatientId` 可查到新增随访记录 |  |
| 按条件分页查询随访记录（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"patientName":"","status":""} | 200 | success=true，code=SUCCESS；data.list 含患者姓名、下次随访时间、状态（002001 未完成 / 002002 已完成） |  |
| 患者数组为空发布随访（异常） | Content-Type: application/json<br>Authorization: ${token} | {"patientIds":[],"templateId":1,"releaseTime":"2026-12-31 10:00:00"} | 200 | success=false，code=BUSINESS_ERROR，message 提示请选择患者 |  |
| 引用不存在的问卷模板（异常） | Content-Type: application/json<br>Authorization: ${token} | {"patientIds":[1],"templateId":999999,"releaseTime":"2026-12-31 10:00:00"} | 200 | success=false，code=BUSINESS_ERROR，message 提示问卷模板不存在 |  |
