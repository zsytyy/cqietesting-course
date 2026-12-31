# API007 家属管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 家属管理 |
| 用例集编号 | API007 |
| 接口地址 | `/baseDependentsInfo/add` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已登录取得 token
- 已存在患者且 patientId 有效

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 为患者添加家属（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"patientId":1,"patientName":"张三","name":"张小明","phoneNumber":"15088889999","relation":"子女"} | 200 | success=true，code=SUCCESS；`POST /baseDependentsInfo/getDependentsList/1` 可查到该家属 |  |
| 家属姓名与手机号为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"patientId":1,"name":"","phoneNumber":"","relation":"子女"} | 200 | success=false，code=BUSINESS_ERROR，message 提示姓名、手机号不能为空 |  |
| 同一患者重复添加同一手机号家属（异常） | Content-Type: application/json<br>Authorization: ${token} | {"patientId":1,"patientName":"张三","name":"张小明","phoneNumber":"15088889999","relation":"子女"} | 200 | success=false，code=BUSINESS_ERROR，message 提示该家属已存在；家属表不出现重复记录 |  |
| 删除不存在的家属 ID（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=999999（`GET /baseDependentsInfo/delete/999999`） | 200 | success=false，code=BUSINESS_ERROR，message 提示家属不存在 |  |
