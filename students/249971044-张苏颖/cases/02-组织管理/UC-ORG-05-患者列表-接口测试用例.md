# API005 患者列表（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 患者列表 |
| 用例集编号 | API005 |
| 接口地址 | `/basePatientInfo/page` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士/管理员账号登录取得 token
- 当前登录用户已关联若干患者

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 分页查看关联患者列表（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10} | 200 | success=true，code=SUCCESS；data.list 含 patientName、sex、age、phone 等字段，仅返回当前登录用户关联的患者 |  |
| 按患者姓名筛选（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"patientName":"张"} | 200 | success=true，code=SUCCESS；返回结果 patientName 均包含「张」 |  |
| currentPage 为负数（边界） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":-1,"pageSize":10} | 200 | success=true 或 success=false 均可接受，但不得返回 500；若成功则按第 1 页返回 |  |
| 未携带 token 访问（鉴权） | Content-Type: application/json（不传 Authorization） | {"currentPage":1,"pageSize":10} | 200 | success=false，code=LOGIN_ERROR，message=token为空 |  |
