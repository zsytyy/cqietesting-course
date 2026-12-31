# API011 手术信息管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 手术信息管理 |
| 用例集编号 | API011 |
| 接口地址 | `/medicalInformation/updateMedicalInfo` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已登录取得 token
- 患者手术信息已录入

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 修改手术信息（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"id":1,"patientId":1,"operationName":"造口还纳术（修正）","operationTime":"2026-12-30 10:30:00","attendingDoctor":"李医生"} | 200 | success=true，code=SUCCESS；再次查询该患者手术信息为修改后的值 |  |
| 修改不存在的手术信息 ID（异常） | Content-Type: application/json<br>Authorization: ${token} | {"id":999999,"patientId":1,"operationName":"不存在"} | 200 | success=false，code=BUSINESS_ERROR，message 提示记录不存在 |  |
| 修改时手术时间格式非法（异常） | Content-Type: application/json<br>Authorization: ${token} | {"id":1,"patientId":1,"operationTime":"2026/12/30"} | 200 | success=false，code=BUSINESS_ERROR，message 提示时间格式不正确；原记录保持不变 |  |
| 未携带 token 访问（鉴权） | Content-Type: application/json（不传 Authorization） | {"id":1,"patientId":1} | 200 | success=false，code=LOGIN_ERROR，message=token为空 |  |
