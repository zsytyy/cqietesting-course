# API002 医院管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 医院管理 |
| 用例集编号 | API002 |
| 接口地址 | `/medicalAuthorizedHospital/page` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用管理员账号登录取得 token
- 数据库存在授权医院数据（如「重庆医科大学附属第一医院」）

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 分页查询授权医院（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"name":"医院"} | 200 | success=true，code=SUCCESS；data.list 每项含 id、name、code、phoneNumber 等字段，data.total ≥ 0 |  |
| 按名称模糊查询命中（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"name":"重庆"} | 200 | success=true，code=SUCCESS；返回结果名称均包含「重庆」，条数 ≤ total |  |
| 未携带 token 访问（鉴权） | Content-Type: application/json（不传 Authorization） | {"currentPage":1,"pageSize":10} | 200 | success=false，code=LOGIN_ERROR，message=token为空 |  |
| 保存医院时医院名称为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"name":"","code":"CQ001","phoneNumber":"15088889999","authorizedPerson":"张医生"} | 200 | success=false，code=BUSINESS_ERROR，message 提示医院名称不能为空；未生成新医院记录 |  |
