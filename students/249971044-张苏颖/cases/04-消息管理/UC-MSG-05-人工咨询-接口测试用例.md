# API020 人工咨询服务（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 人工咨询服务 |
| 用例集编号 | API020 |
| 接口地址 | `/chatConsultationRecord/insertChatInfo` |
| 请求方式 | POST |
| 所属模块 | 消息管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已登录取得 token（患者或护士身份）
- 存在可咨询的护士账号

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 发送咨询消息（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"content":"请问造口周围发红正常吗？","imageUrlList":[]} | 200 | success=true，code=SUCCESS；`POST /chatConsultationRecord/getPatientHistoryChat` 可查到该条消息 |  |
| 护士查看未回复分页列表（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10}（`POST /chatConsultationRecord/getNurseHistoryChat`） | 200 | success=true，code=SUCCESS；data.list 含患者昵称、最后一条消息、未读数 |  |
| 消息内容为空发送（异常） | Content-Type: application/json<br>Authorization: ${token} | {"content":"","imageUrlList":[]} | 200 | success=false，code=BUSINESS_ERROR，message 提示消息内容不能为空 |  |
| 未携带 token 发送消息（鉴权） | Content-Type: application/json（不传 Authorization） | {"content":"测试","imageUrlList":[]} | 200 | success=false，code=LOGIN_ERROR，message=token为空 |  |
