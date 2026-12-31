# API003 科室管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 科室管理 |
| 用例集编号 | API003 |
| 接口地址 | `/medicalDepartment/findDepartmentByPage` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用管理员账号登录取得 token
- 已存在医院与科室基础数据

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 按条件分页查询科室（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"name":"外科"} | 200 | success=true，code=SUCCESS；data.list 含 id、name、nurseId、nurseName，data.total 与库中科室数一致 |  |
| 新增科室（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"name":"造口护理科","nurseId":1} | 200 | success=true，code=SUCCESS；再次查询可查到该科室，id 非空 |  |
| 新增科室名称重复（异常） | Content-Type: application/json<br>Authorization: ${token} | {"name":"造口护理科","nurseId":1} | 200 | success=false，code=BUSINESS_ERROR，message 提示科室名称已存在；科室表不产生重复记录 |  |
| 删除不存在的科室 ID（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：id=999999（`POST /medicalDepartment/deleteDepartment/999999`） | 200 | success=false，code=BUSINESS_ERROR 或 data=false，message 提示科室不存在；不抛 500 |  |
