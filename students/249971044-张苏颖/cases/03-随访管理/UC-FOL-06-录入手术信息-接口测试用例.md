# API010 录入手术信息（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 录入手术信息 |
| 用例集编号 | API010 |
| 接口地址 | `/medicalInformation/inputMedicalInfo` |
| 请求方式 | POST |
| 所属模块 | 随访管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 存在已入组患者 patientId

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 录入患者手术信息（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"patientId":1,"patientName":"张三","operationName":"造口还纳术","operationTime":"2026-12-30 09:00:00","operationType":"001","operationTypeValue":"择期","ostomyType":"001","ostomyTypeValue":"回肠造口","attendingDoctor":"李医生","nurseName":"王护士","intoTime":"2026-12-30 08:00:00","leaveTime":"2026-12-30 12:00:00"} | 200 | success=true，code=SUCCESS；`GET /medicalInformation/getOperationInfo/1` 返回字段与提交一致 |  |
| 查询指定患者手术信息（正常流程） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：patientId=1（`GET /medicalInformation/getOperationInfo/1`） | 200 | success=true，code=SUCCESS；data 含 operationName、operationTime、ostomyType 等字段 |  |
| 手术名称为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"patientId":1,"operationName":"","operationTime":"2026-12-30 09:00:00"} | 200 | success=false，code=BUSINESS_ERROR，message 提示手术名称不能为空 |  |
| 同一患者重复提交手术信息（异常） | Content-Type: application/json<br>Authorization: ${token} | {"patientId":1,"patientName":"张三","operationName":"造口还纳术","operationTime":"2026-12-30 09:00:00"} | 200 | success=false，code=BUSINESS_ERROR，message 提示该患者手术信息已录入，请使用修改接口；不产生第二条记录 |  |
