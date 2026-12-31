# API009 参数配置（数据字典）（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 参数配置（数据字典） |
| 用例集编号 | API009 |
| 接口地址 | `/dataDictionary/addDataDictionary` |
| 请求方式 | POST |
| 所属模块 | 系统管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用管理员账号登录取得 token
- 数据字典类型已初始化

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 新增数据字典项（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"typeCode":"SEX","desc":"女","parentId":0} | 200 | success=true，code=SUCCESS；`GET /dataDictionary/getDictionaryByType?type=SEX` 可查到新增项 |  |
| 查询指定类型字典（正常流程） | Content-Type: application/json<br>Authorization: ${token} | Query 参数：type=SEX（`GET /dataDictionary/getDictionaryByType?type=SEX`） | 200 | success=true，code=SUCCESS；data 为数组，含「男」「女」等项，每项含 id、desc |  |
| typeCode 为空新增字典（异常） | Content-Type: application/json<br>Authorization: ${token} | {"typeCode":"","desc":"未知","parentId":0} | 200 | success=false，code=BUSINESS_ERROR，message 提示字典类型不能为空 |  |
| 停用不存在的字典项（异常） | Content-Type: application/json<br>Authorization: ${token} | {"id":999999,"valid":0}（`PUT /dataDictionary/updateDictionaryValid`） | 200 | success=false，code=BUSINESS_ERROR，message 提示字典项不存在 |  |
