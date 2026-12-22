# WebSocketChat

[简体中文](README.md) | [English](README.en.md)

[![Build Status](https://lp900219.visualstudio.com/MSMQPro/_apis/build/status/pinzi.WebSocketChat?branchName=master)](https://lp900219.visualstudio.com/MSMQPro/_build/latest?definitionId=3&branchName=master)

## Overview

A web chat demo based on WebSocket communication: the front end is HTML + JavaScript and the back end uses **SuperSocket** (1.6.6.1 `WebSocketServer`). It also ships a layered ASP.NET (Web API / MVC) + Entity Framework 6 server for user registration, login, online presence, and chat records.

![show](/show.gif)

## Features

- **Real-time messaging**: connection management, message broadcasting, and online/offline notifications via SuperSocket's `WebSocketServer`.
- **Login on connect**: the client puts login parameters (a JSON object with `uid` and `pwd`) in the WebSocket connection path; the server parses and validates them and records the online session.
- **Broadcast**: any message sent by a user is broadcast to all online sessions; in the sender's own view, their session ID is replaced with "我" ("me").
- **Layered server**: `Server` exposes an HTTP API driven by `AccessToken` + `Method` headers (register / login / logout), with data access through EF6 against SQL Server.
- **Front-end pages**:
  - `Client/Index.html`: a minimal chat page using native WebSocket (connect, send, receive).
  - `Client/Index1.html`: an enhanced chat UI built on layui `layim` + `reconnecting-websocket` (experimental; its back-end endpoints are not included in this repository, see below).

## Solution layout

| Project | Group | Description |
|:--------|:------|:------------|
| `SuperSocketServer` | Services | Console app; WebSocket server listening on `127.0.0.1:2012` |
| `Client` | Services | ASP.NET web project containing the front-end pages `Index.html`, `Index1.html` and layui assets |
| `Server` | Services | ASP.NET (MVC + Web API) project exposing `ChatController` HTTP endpoints |
| `BLL` | Business | Business logic: `UsersBLL`, `OnLineUserBLL`, `ChatRecordsBLL` |
| `DAL` | Business | Data access: EF6 `EntityDB` and `*DAL` classes |
| `Entity` | Entities | EF entities: `Users`, `OnLineUser`, `ChatRecords`, `Friend`, `Group`, `GroupUser`, `ChatGroup`, `ChatGroupUser`, `GroupChatRecords` |
| `Model` | Entities | Request/response models: `RequestBaseModel`, `RequestUserRegModel`, `RequestUserLoginModel`, `ApiResult`, etc. |
| `CommLib` | Shared | Utilities: `Func` (JSON, MD5, HTTP, XML, cookies, etc.), `DataDic` (enums and config keys), `LogHelper`, `ConfigHelper` |

All projects target **.NET Framework 4.8** (legacy csproj; dependencies restored via `packages.config`).

## Running the demo

### Prerequisites

- Windows + Visual Studio (or MSBuild / .NET Framework 4.8 dev environment)
- SQL Server (the EF6 context `EntityDB` uses the connection string named `DBchat`, see `Server/Web.config`)
- NuGet restore for the solution

### 1. Prepare the database connection

`DAL/EntityDB.cs` creates its `DbContext` with the connection name `DBchat`. `Server/Web.config` already defines it (sample: `Data Source=.;user=sa;password=sa123;Initial Catalog=DBchat;`); adjust it for your environment.

> Note: `SuperSocketServer` also accesses the database through BLL/DAL, but `SuperSocketServer/App.config` has **no** `connectionStrings` section. Add the `DBchat` connection string to that file's `<configuration>` before starting it.

### 2. Start the WebSocket server

Set `SuperSocketServer` as the startup project and run it, or run the built executable:

```text
服务器127.0.0.1:2012已启动
```

The server logs connections, messages, and disconnects to the console (timestamp format `HH:mm:ss`).

### 3. Open the client

Open `Client/Index.html` in a browser (run the `Client` project or open the static file directly):

1. Click **Connection** to connect to `ws://localhost:2012/{"uid":100000,"pwd":"123456"}`;
2. Type a message and click **Send**;
3. Open the page in several browsers (or incognito windows) to simulate multiple users.

> The login parameters in `Index.html` are hard-coded in `wsUrl`: `uid` is the `long` user ID and `pwd` is the plain-text password (the server MD5-hashes it and compares against the `Users` table). Use different accounts for a multi-user demo.

## WebSocket flow

### 1. Connect and authenticate (`AppServer.Connected`)

1. After SuperSocket establishes a WebSocket session, `NewSessionConnected` fires;
2. The server takes the session `Path` (the part after `/` in the URL), URL-decodes it, and parses it as JSON into `RequestUserLoginModel` (fields `uid`, `pwd`);
3. If the parameters are empty, or `uid`/`pwd` is empty, `CloseClientConnection` closes the connection (handshake status 200, reason "用户名密码不能为空");
4. Otherwise `OnLineUserBLL.UserOnOffLine(uid, pwd, sessionId, OnLine)` validates the user and MD5 password against the `Users` table and inserts/updates the `SessionID` in `OnLineUser`;
5. An online notice is broadcast to all sessions: `[服务器]:用户[{SessionID}]上线了，当前在线人数:{N}`.

### 2. Messaging (`AppServer.Received`)

- Text messages from a client are broadcast verbatim to all online sessions as `[{SessionID}]:{message}`;
- In the sender's own view, `SessionID` is replaced with `我`.

### 3. Disconnect (`AppServer.DisConnected`)

- Logs the disconnect reason derived from `CloseReason` (client closing, server closing, timeout, etc.);
- Broadcasts `[服务器]:用户[{SessionID}]下线了，当前在线人数:{N}` to all sessions.

> Notes:
> - `ChatSession` is an unused `AppSession` sample class; the server actually uses SuperSocket's `WebSocketSession`.
> - `Program.cs` references Hangfire (memory storage), but `UseHangfireServer` / `UseHangfireDashboard` and the background job code are commented out; it is currently inactive.
> - `AppServer.Start()` registers the event handlers after `ws.Start()`; connections made after startup trigger them normally.

## HTTP API (`Server` project)

`Server` maps the Web API route `api/{controller}/{id}`. `ChatController` exposes a single `POST` action (`api/Chat`), driven by the JSON body and request headers:

**Required headers**

| Header | Description |
|:-------|:------------|
| `AccessToken` | 32-character access token obtained after login |
| `Method` | Method name to invoke |
| `Sign` | Signature (model expects 16 characters) |

**Body**: a JSON object deserialized into the model for the given `Method`.

**`Method` values**

| Method | Description | Requires login check |
|:-------|:------------|:---------------------|
| `commit_usersreg` | Register a user (`RequestUserRegModel`: NickName, Age, Sex, Email, Pwd); returns a newly generated AccessToken | No |
| `commit_userslogin` | Log in (`RequestUserLoginModel`: UID, Pwd); returns an AccessToken | No |
| `commit_usersloginout` | Log out; deletes the `OnLineUser` record | No |

For any other `Method`, the action first looks up the online user by `AccessToken` (`OnLineUserBLL.QueryOnLineUser`) and returns `LoginTimeOut` if not found; the "authenticated" business branches are currently all commented out.

Responses use `ApiResult`:

```json
{
  "ResultCode": 0,
  "ResultMsg": "成功",
  "ResultCount": 0,
  "ResultData": ["access_token"]
}
```

See the `ResultCode` enum in `CommLib/DataDic.cs` for all result codes.

> Note: `Server` relies on `appSettings` in `Server/Web.config` (`IsDebug`, `LogSavePath`). `AccessTokenDays` (token lifetime in days) is read by `OnLineUserDAL` but is not defined in the current config, so it defaults to 0 days and tokens expire immediately; add it if you enable login sessions. MVC route registration (`RouteConfig.RegisterRoutes`) is commented out in `Global.asax.cs`; only Web API is enabled.

## Client pages

### `Client/Index.html` (demo)

- No back-end API dependency; uses native WebSocket (with a `MozWebSocket` fallback);
- Server URL: `ws://localhost:2012/{"uid":100000,"pwd":"123456"}`;
- Incoming messages are appended to the page via `appendInfo`.

### `Client/Index1.html` (experimental)

- Built on layui `layim` and `reconnecting-websocket.js` for automatic reconnect;
- Connects to `ws://{host}:{port}/Chat/WsChat` and calls endpoints such as `/Chat/userlist`; the message protocol is JSON (`type`: `reg`, `chatMessage`, `getMessage`, `addList`, `out`, etc.);
- **Note**: the `/Chat/WsChat` and related back-end endpoints this page expects are not implemented in `Server`, and the WebSocket server in this repo (`SuperSocketServer`) uses a different, simpler protocol, so `Index1.html` cannot work against the current server as-is. It is kept for front-end reference only.

## Configuration

| Location | Key | Description |
|:---------|:----|:------------|
| `Server/Web.config` → `connectionStrings` | `DBchat` | SQL Server connection string used by EF6 `EntityDB` |
| `Server/Web.config` → `appSettings` | `IsDebug`, `LogSavePath` | Debug / log path settings read by `CommLib.DataDic` |
| `SuperSocketServer/Program.cs` | `127.0.0.1`, `2012` | WebSocket listen address/port (must match `wsUrl` in `Index.html`) |
| `SuperSocketServer/App.config` | — | Missing the `DBchat` connection string; add it as in `Server/Web.config` |

## Continuous integration

- `azure-pipelines.yml` and `azure-pipelines-1.yml`: trigger on `master`, run on `windows-latest`, perform NuGet restore and `VSBuild` (Release, packaging the web publish output).

## Key dependencies

- SuperSocket 1.6.6.1 (`SuperSocket`, `SuperSocket.Engine`, `SuperSocket.WebSocket`)
- EntityFramework 6.4.4
- Newtonsoft.Json 13.0.2-beta2
- Hangfire 1.8.0-rc1 (referenced, not active)
- log4net 3.6.0, Microsoft.Owin 4.2.2
- Front end: jQuery 1.9.1, layui (including layim), reconnecting-websocket

## License

This repository does not include an open-source license file.
