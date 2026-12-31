# API006 患者基本信息（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 患者基本信息 |
| 用例集编号 | API006 |
| 接口地址 | `/basePatientInfo/save` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已登录取得 token
- 当前用户名下已存在患者档案

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 保存患者基本信息（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"userId":1,"sex":"1","age":60,"provinceCode":"500000","cityCode":"500100","districtCode":"500101","address":"重庆市渝中区","educationType":"001","marriageStatus":"001","profession":"退休","caregiver":"子女","selfCareLevel":"001","insuranceType":"001"} | 200 | success=true，code=SUCCESS；再次查询该患者信息，字段与提交一致 |  |
| 必填项（性别/年龄）为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"userId":1,"sex":"","age":null,"address":"重庆市渝中区"} | 200 | success=false，code=BUSINESS_ERROR，message 提示必填项不能为空 |  |
| 年龄超出合理范围（边界） | Content-Type: application/json<br>Authorization: ${token} | {"userId":1,"sex":"1","age":200} | 200 | success=false，code=BUSINESS_ERROR，message 提示年龄不合法；或按业务规则截断保存并给出提示 |  |
| 查询不存在的患者 ID（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=999999（`GET /basePatientInfo/detail/999999`） | 200 | success=false，code=BUSINESS_ERROR 或 data=null，message 提示患者不存在；不抛 500 |  |
