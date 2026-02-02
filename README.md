# DF Tunnel CLI

DF Tunnel CLI 是一个用于与 DF 系统进行通信的命令行工具，提供隧道连接功能，支持安全的数据传输、心跳机制和业务消息处理。

## 功能特性

- 安全的隧道连接
- 基于 HMAC 的消息签名验证
- 自动心跳保持连接
- 认证机制确保安全访问
- 业务消息处理
- 连接状态监控

## 系统要求

- Go 1.18 或更高版本
- Windows/Linux/macOS
- 网络连接权限

## 安装

### 从源码构建

```bash
# 克隆项目
git clone <repository-url>
cd df-tunnel-cli

# 安装依赖
go mod tidy

# 构建项目
go build -o df-tunnel-cli main.go
```

### 使用预编译二进制文件

Windows 用户可以直接使用 `target/client/df.exe` 中的预编译可执行文件。

## 配置

在运行前，请配置必要的参数：

1. 复制 `.env.dev` 到 `.env` 并修改相应参数
2. 修改 `manifest/config/config.yaml` 中的服务器地址和认证信息

关键配置项：
- `server.address`: 服务器地址
- `server.auth.store_id`: 商店ID
- `server.auth.ak`: 访问密钥
- `server.auth.sk`: 密钥
- `server.heartbeat.interval`: 心跳间隔（秒）
- `server.heartbeat.timeout`: 心跳超时时间（秒）

## 使用方法

### 命令行选项

```bash
./df-tunnel-cli [options]
```

### 主要功能

1. **连接服务器**: 自动连接到指定的 DF 服务器
2. **身份认证**: 与服务器完成认证流程
3. **心跳维护**: 定期发送心跳包保持连接
4. **业务处理**: 发送和接收业务消息

## 架构说明

### 核心组件

- **ClientHandler**: 协议处理器，负责消息的发送、接收和验证
- **YLConn**: 客户端连接管理器，处理连接生命周期
- **Crypto**: 加密模块，提供 HMAC 签名功能
- **Models**: 数据模型定义

### 消息类型

- `AuthType`: 认证消息
- `HeartbeatType`: 心跳消息
- `BusinessType`: 业务消息

### 安全机制

所有消息都经过以下安全处理：
1. 使用 HMAC-SHA256 进行签名
2. 包含时间戳防止重放攻击
3. 随机数增加安全性

## 日志

程序会输出详细的日志信息，包括：
- 连接状态
- 消息收发记录
- 认证过程
- 心跳状态
- 错误信息

日志文件位于 `resource/log/` 目录下。

## 故障排除

### 常见问题

1. **连接失败**: 检查服务器地址和网络连接
2. **认证失败**: 确认 AK/SK 配置正确
3. **心跳超时**: 检查网络延迟和服务器状态

### 错误处理

程序具备自动重连机制，在遇到连接断开或错误时会尝试重新连接。

## 开发

### 项目结构

```
internal/
├── cmd/          # 命令行接口
├── consts/       # 常量定义
├── dao/          # 数据访问对象
├── logic/        # 业务逻辑
│   ├── client/   # 客户端相关逻辑
│   └── business/ # 业务处理逻辑
├── model/        # 数据模型
└── service/      # 服务层
utils/            # 工具函数
```

### 扩展功能

可以通过以下方式扩展功能：
1. 在 `internal/logic/business/` 添加新的业务处理逻辑
2. 在 `internal/consts/types.go` 添加新的消息类型
3. 修改 `internal/logic/client/handler.go` 处理新消息类型

## 许可证

请参阅 LICENSE 文件了解详细许可信息。

## 支持

如需技术支持或报告问题，请联系开发团队。
```
        