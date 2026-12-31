# API008 扫码绑定医护（接口测试用例）

## 基本信息

| 项目 | 内容 |
|---|---|
| 用例名称 | 扫码绑定医护 |
| 用例集编号 | API008 |
| 接口地址 | `/baseNurseInfo/createQrcode` |
| 请求方式 | POST |
| 所属模块 | 组织管理 |
| 优先级 | 高 |
| 编写人 | 249971044-张苏颖 |
| 编写日期 | 2026-12-31 |

## 前置条件

- 后端 8080 已启动，已用护士账号登录取得 token
- 护士账号已归属某医院

## 明细表

| 描述 | 请求头部 | 请求参数 | 状态码 | 预期返回结果 | 实际结果 |
|---|---|---|---|---|---|
| 生成护士个人二维码（正常流程） | Content-Type: application/json<br>Authorization: ${token} | 无（护士身份取自 token） | 200 | success=true，code=SUCCESS；data 返回二维码内容/图片地址，重复调用二维码不变或可重新生成 |  |
| 患者扫码后校验绑定（正常流程） | Content-Type: application/json（无需 Authorization） | 路径参数：check=<上一步二维码值>（`POST /baseNurseInfo/passQrCode/{check}`） | 200 | success=true，code=SUCCESS；data 含护士信息与所属医院信息 |  |
| 传入伪造的二维码值（异常） | Content-Type: application/json（无需 Authorization） | 路径参数：check=invalid_qr_123（`POST /baseNurseInfo/passQrCode/invalid_qr_123`） | 200 | success=false，code=BUSINESS_ERROR，message 提示二维码无效；不返回任何护士信息 |  |
| 未携带 token 生成二维码（鉴权） | Content-Type: application/json（不传 Authorization） | 无 | 200 | success=false，code=LOGIN_ERROR，message=token为空 |  |
