# 跨服功能

## 频道配置

```yaml
Options:
    Proxy: true
```

::: tip
默认配置中除Normal均支持跨服
:::

## 平台

### BungeeCord / Velocity

* 将插件放入`plugins`文件夹, 即可正常使用
* `/muteallservers on/off` 可控制所有子服的全体禁言
* 自2.4.3起支持监听跨服私聊

::: warning
必须确保子服与群组端安装了**同一版本**的TrChat
:::

### Redis

settings.yml
```yaml
Redis:
  # 改为true启用
  enabled: false
  host: localhost
  port: 6379
  user: ~
  password: ~
  connect: 32
  timeout: 1000
```

* 适用于群组结构复杂的情况
* Redis在子服无玩家时也可通信

## 按来源子服接收消息

默认情况下，玩家会收到所有子服的跨服消息。如果希望玩家自行选择接收哪些子服的消息，可在子服的 `settings.yml` 中开启：

```yaml
Options:
  # 本服名称，作为跨服消息来源标识；留空则使用 server-port
  Server-Name: 'survival'
  # 开启按来源子服权限过滤
  Receive-Server-Permission: true
  # 权限前缀，默认 trchat.server.，可自定义
  Server-Permission-Prefix: 'trchat.server.'
```

开启后，玩家想接收某个子服的消息，需要拥有 `<前缀><来源标识>` 权限：

* 上例 `survival` 服的消息需要 `trchat.server.survival`
* 未配置 `Server-Name` 时，用子服端口作为标识，例如 `trchat.server.25565`
* 来源子服自身的玩家不受该权限限制，仍能收到本服消息
* 原有的频道 `Listen-Permission` 仍然生效，两者需同时满足

::: tip
权限前缀随跨服消息下发，BungeeCord / Velocity 端不需要额外配置。关闭 `Receive-Server-Permission` 时行为与之前完全一致。
:::