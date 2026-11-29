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

::: tip Folia 子服
Folia (以及 Lophine 这类分支端) 可以正常收发跨服消息。

Folia 没有整服 `/reload` 命令; 改配置请用 `/trchat reload`, 频道 `Bindings.Command` 的改动仍需重启服务端。

如果启动日志出现「当前无跨服支持」, 说明插件没有自动识别到群组端。直接指定类型即可, 不要依赖 `AUTO`:

```yaml
Options:
  Proxy: true   # 或 BUNGEE / VELOCITY
```
:::

::: tip Double-Transfer
```yaml
Options:
  Double-Transfer: false
```

关闭后消息不再经过子服, 而是由群组端直接发给玩家。此时 `Receive-Server-Permission` 和频道的 `Listen-Permission`
都在群组端判断: 只授予子服 (LuckPerms / OP) **不会生效**, 需要在群组端也安装权限插件并授予, 否则玩家收不到其他子服的消息。
TrChat 加载频道时会提示这一点。
:::

::: tip 子服版本不一致时
各子服可以是不同的 Minecraft 版本 (如 1.8 + 1.16 + 1.21)。TrChat 会按收件人版本处理 `[i]` 这类展示物品的悬停:
版本差距过大时只保留物品名文本, 不再附带悬停, 避免旧客户端解析失败被踢下线。

默认 (`Double-Transfer: true`) 消息由接收端子服投递, 群组端装的 ViaVersion 在这一跳没有版本差可用:
旧子服用自己的序列化器重新打包, 再发给同为旧版本的客户端。所以这类问题不要指望群组端装 Via 解决。

关闭 `Double-Transfer` 时消息由群组端直接发给玩家, TrChat 会按每个玩家的客户端版本处理; 如果你在群组端也装了 Via,
它会和 TrChat 一起参与这一跳。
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