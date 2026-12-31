# API001 用户模块（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 用户模块 |
| 用例集编号 | API001 |
| 接口地址 | `/baseUserInfo/page` |
| 请求方式 | POST |
| 所属模块 | 系统管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 造口系统后端 8080 已启动（`http://localhost:8080/v2/api-docs` 可访问）
- 数据库存在管理员账号 `15088889999 / 123456`
- 除登录接口外，均须先调用 `POST /baseUserInfo/login` 取得 token，放入请求头 `Authorization: <token>`（不加 Bearer）

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 分页查询用户列表（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"name":"admin"} | 200 | success=true，code=SUCCESS，message=成功；data.list 为用户数组，data.total ≥ 1，分页字段 currentPage=1、pageSize=10 回显正确 |  |
| 分页参数越界（边界） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":0,"pageSize":10000} | 200 | success=true，code=SUCCESS；pageSize 被限制在服务端上限内（不超过 100），返回列表不报错、不返回全表 |  |
| 未携带 token 访问（鉴权） | Content-Type: application/json（不传 Authorization） | {"currentPage":1,"pageSize":10} | 200 | success=false，code=LOGIN_ERROR，message=token为空；无 data |  |
| 新增用户必填项为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"userName":"","phoneNumber":"","role":"","status":""} | 200 | success=false，code=BUSINESS_ERROR，message 提示必填项不能为空；用户表无新增记录 |  |
