# WebSocketChat

[简体中文](README.md) | [English](README.en.md)

[![Build Status](https://lp900219.visualstudio.com/MSMQPro/_apis/build/status/pinzi.WebSocketChat?branchName=master)](https://lp900219.visualstudio.com/MSMQPro/_build/latest?definitionId=3&branchName=master)

## 简介

一个基于 WebSocket 通信的 Web 聊天演示项目：前端使用 HTML + JavaScript，后端基于 **SuperSocket**（1.6.6.1 的 WebSocketServer）；同时附带一套 ASP.NET（Web API / MVC）+ Entity Framework 6 的分层服务端，用于用户注册、登录、在线状态以及聊天记录等数据管理。

![show](/show.gif)

## 功能概览

- **实时通信**：基于 SuperSocket WebSocketServer 实现连接管理、消息广播、上下线通知。
- **连接即登录**：客户端把登录参数（`uid`、`pwd` 的 JSON）放在 WebSocket 连接路径中，服务端解析后校验用户并记录在线会话。
- **消息广播**：任一用户发送的消息会广播给所有在线会话，发送者看到的自己的会话 ID 会被替换为「我」。
- **分层服务端**：`Server` 提供基于 `AccessToken` + `Method` 头部的 HTTP API（注册 / 登录 / 退出），数据访问通过 EF6 操作 SQL Server。
- **前端页面**：
  - `Client/Index.html`：原生 WebSocket 的最小聊天页（连接、发送、接收）。
  - `Client/Index1.html`：基于 layui `layim` + `reconnecting-websocket` 的增强聊天界面（实验性，其后端接口未包含在本仓库中，见下文）。

## 解决方案结构

| 项目 | 分组 | 说明 |
|:-----|:-----|:-----|
| `SuperSocketServer` | 服务 | 控制台程序，WebSocket 服务端，监听 `127.0.0.1:2012` |
| `Client` | 服务 | ASP.NET Web 项目，包含前端页面 `Index.html`、`Index1.html` 及 layui 静态资源 |
| `Server` | 服务 | ASP.NET（MVC + Web API）项目，提供 `ChatController` HTTP 接口 |
| `BLL` | 业务 | 业务逻辑层：`UsersBLL`、`OnLineUserBLL`、`ChatRecordsBLL` |
| `DAL` | 业务 | 数据访问层：基于 EF6 的 `EntityDB` 及各类 `*DAL` |
| `Entity` | 实体 | EF 实体：`Users`、`OnLineUser`、`ChatRecords`、`Friend`、`Group`、`GroupUser`、`ChatGroup`、`ChatGroupUser`、`GroupChatRecords` |
| `Model` | 实体 | 请求/响应模型：`RequestBaseModel`、`RequestUserRegModel`、`RequestUserLoginModel`、`ApiResult` 等 |
| `CommLib` | 公共 | 公共库：`Func`（JSON、MD5、HTTP、XML、Cookie 等工具）、`DataDic`（枚举与配置项）、`LogHelper`、`ConfigHelper` |

所有项目目标框架均为 **.NET Framework 4.8**（旧式 csproj，依赖通过 `packages.config` 还原）。

## 运行方式

### 环境要求

- Windows + Visual Studio（或 MSBuild / .NET Framework 4.8 开发环境）
- SQL Server（EF6 数据库上下文 `EntityDB` 使用名为 `DBchat` 的连接字符串，见 `Server/Web.config`）
- 用 NuGet 还原解决方案依赖

### 1. 准备数据库连接

`DAL/EntityDB.cs` 中 `DbContext` 连接名为 `DBchat`。`Server/Web.config` 已配置该连接字符串（示例为 `Data Source=.;user=sa;password=sa123;Initial Catalog=DBchat;`），请按实际环境修改。

> 注意：`SuperSocketServer` 也会通过 BLL/DAL 访问数据库，但 `SuperSocketServer/App.config` 中**没有** `connectionStrings` 配置，启动前需将 `DBchat` 连接字符串补充到该文件的 `<configuration>` 下。

### 2. 启动 WebSocket 服务端

将 `SuperSocketServer` 设为启动项目运行，或直接运行生成的可执行文件：

```text
服务器127.0.0.1:2012已启动
```

服务端会在控制台输出连接、消息、断开等日志（`HH:mm:ss` 时间格式）。

### 3. 打开客户端

在浏览器中打开 `Client/Index.html`（可通过 `Client` 项目运行，或直接打开静态文件）：

1. 点击 **Connection** 连接 `ws://localhost:2012/{"uid":100000,"pwd":"123456"}`；
2. 在输入框输入消息，点击 **Send** 发送；
3. 使用不同浏览器（或无痕窗口）打开多个页面即可模拟多用户聊天。

> `Index.html` 中的登录参数写死在 `wsUrl` 里：`uid` 为 `long` 类型用户 ID，`pwd` 为明文密码（服务端会做 MD5 后与 `Users` 表比对）。多用户演示时请改为不同账号。

## WebSocket 通信流程

### 1. 连接与鉴权（`AppServer.Connected`）

1. SuperSocket 建立 WebSocket 会话后触发 `NewSessionConnected`；
2. 服务端取会话 `Path`（URL 中 `/` 之后的部分）做 `UrlDecode`，按 JSON 解析为 `RequestUserLoginModel`（字段 `uid`、`pwd`）；
3. 若参数为空、或 `uid`/`pwd` 为空，调用 `CloseClientConnection` 关闭连接（握手码 200，原因「用户名密码不能为空」）；
4. 否则调用 `OnLineUserBLL.UserOnOffLine(uid, pwd, sessionId, OnLine)`：校验 `Users` 表中用户与 MD5 密码，并在 `OnLineUser` 表中新增或更新 `SessionID`；
5. 向所有会话广播上线消息：`[服务器]:用户[{SessionID}]上线了，当前在线人数:{N}`。

### 2. 消息收发（`AppServer.Received`）

- 客户端发送的文本消息原样广播给所有在线会话，格式为：`[{SessionID}]:{消息内容}`；
- 发送者自己的会话中，`SessionID` 会被替换为 `我`。

### 3. 断开连接（`AppServer.DisConnected`）

- 根据 `CloseReason` 输出下线原因（如客户端关闭、服务器关闭、连接超时等）；
- 向所有会话广播：`[服务器]:用户[{SessionID}]下线了，当前在线人数:{N}`。

> 说明：
> - `ChatSession` 类是一个未使用的 `AppSession` 示例，实际使用的是 SuperSocket 的 `WebSocketSession`。
> - `Program.cs` 中引入了 Hangfire（内存存储），但 `UseHangfireServer` / `UseHangfireDashboard` 及后台任务代码均已注释，当前未启用。
> - `AppServer.Start()` 在 `ws.Start()` 之后才注册事件处理器，后续连接均能正常触发。

## HTTP 接口（Server 项目）

`Server` 提供 Web API 路由 `api/{controller}/{id}`，其中 `ChatController` 仅暴露一个 `POST` 方法（`api/Chat`），通过请求体 JSON 与请求头驱动：

**请求头（必填）**

| 请求头 | 说明 |
|:-------|:-----|
| `AccessToken` | 登录后获得的 32 位访问令牌 |
| `Method` | 要调用的方法名 |
| `Sign` | 签名（模型要求 16 位） |

**请求体**：JSON 对象，按 `Method` 反序列化为对应模型。

**`Method` 取值**

| Method | 说明 | 是否需要登录校验 |
|:-------|:-----|:-----------------|
| `commit_usersreg` | 用户注册（`RequestUserRegModel`：NickName、Age、Sex、Email、Pwd），成功返回新生成的 AccessToken | 否 |
| `commit_userslogin` | 用户登录（`RequestUserLoginModel`：UID、Pwd），成功返回 AccessToken | 否 |
| `commit_usersloginout` | 用户退出，删除对应 `OnLineUser` 记录 | 否 |

其余 `Method` 会先通过 `AccessToken` 查询在线用户（`OnLineUserBLL.QueryOnLineUser`），查不到则返回 `LoginTimeOut`；当前「验证登录」分支中的业务处理代码均被注释。

响应统一为 `ApiResult`：

```json
{
  "ResultCode": 0,
  "ResultMsg": "成功",
  "ResultCount": 0,
  "ResultData": ["access_token"]
}
```

`ResultCode` 取值见 `CommLib/DataDic.cs` 中的 `ResultCode` 枚举。

> 说明：`Server` 依赖 `Server/Web.config` 中的 `appSettings`（`IsDebug`、`LogSavePath`）；`AccessTokenDays`（令牌有效天数）由 `OnLineUserDAL` 读取，但当前配置文件中未定义，缺省按 0 天处理，令牌会立即过期，启用登录态时需自行补充。`Global.asax.cs` 中 MVC 路由注册（`RouteConfig.RegisterRoutes`）已注释，仅启用 Web API。

## 客户端说明

### `Client/Index.html`（演示用）

- 不依赖后端接口，纯原生 WebSocket（含 `MozWebSocket` 兼容分支）；
- 服务地址：`ws://localhost:2012/{"uid":100000,"pwd":"123456"}`；
- 收到消息后通过 `appendInfo` 追加到页面列表。

### `Client/Index1.html`（实验性）

- 使用 layui 的 `layim` 聊天组件与 `reconnecting-websocket.js` 自动重连；
- 连接地址指向 `ws://{host}:{port}/Chat/WsChat`，并调用 `/Chat/userlist` 等接口，消息协议为 JSON（`type`：`reg`、`chatMessage`、`getMessage`、`addList`、`out` 等）；
- **注意**：该页面所需的 `/Chat/WsChat` 等后端接口在 `Server` 项目中并未实现，本仓库的 WebSocket 服务端（`SuperSocketServer`）使用另一套简单协议，因此 `Index1.html` 不能直接与当前服务端配合使用，仅作前端代码参考。

## 配置说明

| 位置 | 配置项 | 说明 |
|:-----|:-------|:-----|
| `Server/Web.config` → `connectionStrings` | `DBchat` | EF6 `EntityDB` 使用的 SQL Server 连接字符串 |
| `Server/Web.config` → `appSettings` | `IsDebug`、`LogSavePath` | `CommLib.DataDic` 读取的调试与日志路径配置 |
| `SuperSocketServer/Program.cs` | `127.0.0.1`、`2012` | WebSocket 服务监听地址与端口（需与 `Index.html` 中的 `wsUrl` 一致） |
| `SuperSocketServer/App.config` | — | 当前缺少 `DBchat` 连接字符串，需按 `Server/Web.config` 自行添加 |

## 持续集成

- `azure-pipelines.yml` 与 `azure-pipelines-1.yml`：在 `master` 分支触发，使用 `windows-latest` 代理，执行 NuGet 还原与 `VSBuild`（Release，打包 Web 发布产物）。

## 主要依赖

- SuperSocket 1.6.6.1（`SuperSocket`、`SuperSocket.Engine`、`SuperSocket.WebSocket`）
- EntityFramework 6.4.4
- Newtonsoft.Json 13.0.2-beta2
- Hangfire 1.8.0-rc1（已引入，未启用）
- log4net 3.6.0、Microsoft.Owin 4.2.2
- 前端：jQuery 1.9.1、layui（含 layim）、reconnecting-websocket

## 许可证

本仓库未包含开源许可证文件。
