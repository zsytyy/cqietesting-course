# API019 公益活动发布与查询（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 公益活动发布与查询 |
| 用例集编号 | API019 |
| 接口地址 | `/activeInfo/addActive` |
| 请求方式 | POST |
| 所属模块 | 消息管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用管理员账号登录取得 token
- 已存在授权医院数据

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 新增公益活动（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"title":"造口患者公益义诊","content":"活动现场提供免费护理咨询……","fileurl":"upload/active1.jpg","hospitalId":1,"beginTime":"2027-01-10 09:00:00","endTime":"2027-01-10 17:00:00","personNumber":100,"status":"1","attention":0,"reading":0} | 200 | success=true，code=SUCCESS；`POST /activeInfo/queryByPage` 可查到该活动 |  |
| 首页展示最新五条活动（正常流程） | Content-Type: application/json<br>Authorization: ${token} | 无（POST /activeInfo/homePageDisplayActive） | 200 | success=true，code=SUCCESS；data 为数组，长度 ≤ 5，按创建时间倒序，每项含 title、fileurl、reading |  |
| 活动结束时间早于开始时间（异常） | Content-Type: application/json<br>Authorization: ${token} | {"title":"时间非法活动","beginTime":"2027-01-10 17:00:00","endTime":"2027-01-10 09:00:00"} | 200 | success=false，code=BUSINESS_ERROR，message 提示结束时间必须晚于开始时间 |  |
| 活动标题为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"title":"","content":"正文","status":"1"} | 200 | success=false，code=BUSINESS_ERROR，message 提示标题不能为空 |  |
