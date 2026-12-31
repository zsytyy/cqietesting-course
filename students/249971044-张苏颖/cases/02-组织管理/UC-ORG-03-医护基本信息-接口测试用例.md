# API004 医护基本信息（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 医护基本信息 |
| 用例集编号 | API004 |
| 接口地址 | `/baseNurseInfo/page` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用管理员账号登录取得 token
- 数据库存在护士账号数据

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 分页查询护士列表（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"name":""} | 200 | success=true，code=SUCCESS；data.list 每项含 id、userName、phoneNumber、hospitalId、status |  |
| 保存护士信息缺少手机号（异常） | Content-Type: application/json<br>Authorization: ${token} | {"userName":"护士A","phoneNumber":"","hospitalId":1,"role":"nurse","status":"1"} | 200 | success=false，code=BUSINESS_ERROR，message 提示手机号不能为空 |  |
| 手机号格式非法（异常） | Content-Type: application/json<br>Authorization: ${token} | {"userName":"护士A","phoneNumber":"12345","hospitalId":1,"role":"nurse","status":"1"} | 200 | success=false，code=BUSINESS_ERROR，message 提示手机号格式不正确 |  |
| 未携带 token 访问（鉴权） | Content-Type: application/json（不传 Authorization） | {"currentPage":1,"pageSize":10} | 200 | success=false，code=LOGIN_ERROR，message=token为空 |  |
