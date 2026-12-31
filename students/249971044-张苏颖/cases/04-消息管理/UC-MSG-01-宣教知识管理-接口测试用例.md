# API018 宣教知识管理（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 宣教知识管理 |
| 用例集编号 | API018 |
| 接口地址 | `/knowledgePush/addKnowledge` |
| 请求方式 | POST |
| 所属模块 | 消息管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用管理员账号登录取得 token
- 已存在宣教文章分类数据

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 新增宣教文章（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"title":"造口护理注意事项","content":"术后保持造口周围皮肤清洁干燥……","fileurl":"upload/know1.jpg","status":"1","attention":0,"reading":0} | 200 | success=true，code=SUCCESS；`POST /knowledgePush/queryByPage` 可查到该文章 |  |
| 分页+条件查询文章（正常流程） | Content-Type: application/json<br>Authorization: ${token} | {"currentPage":1,"pageSize":10,"title":"造口","status":""} | 200 | success=true，code=SUCCESS；返回文章标题均包含「造口」 |  |
| 文章标题为空（异常） | Content-Type: application/json<br>Authorization: ${token} | {"title":"","content":"正文","status":"1"} | 200 | success=false，code=BUSINESS_ERROR，message 提示标题不能为空 |  |
| 删除不存在的文章（异常） | Content-Type: application/json<br>Authorization: ${token} | 路径参数：knowledgeId=999999（`DELETE /knowledgePush/deleteKnowledgeById/999999`） | 200 | success=false，code=BUSINESS_ERROR，message 提示文章不存在 |  |
