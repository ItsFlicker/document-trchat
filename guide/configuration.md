# 配置

## 语言文件

[使用方法](https://taboolib.feishu.cn/wiki/DN0Bw4Vnmi5nOQky9OAcviN5n5b)

## settings.yml

```yaml
Options:
  # 是否检查更新并提醒
  Check-Update: true
  # 强制使用跨服类型, 识别错误时可更改(AUTO, NONE, BUNGEE, VELOCITY)
  Proxy: AUTO
  # 记录普通聊天格式到plugins/TrChat/logs目录下的格式
  Log-Normal: '[{0}] {1}: {2}'
  # 记录私聊聊天格式到plugins/TrChat/logs目录下的格式
  Log-Private: '[{0}] {1} -> {2}: {3}'
  # 自动删除多少天前的聊天记录
  Log-Delete-Time: 0
  # 强制变量扩展
  Depend-Expansions: ['player', 'server']
  # 是否禁止玩家使用tab补全命令
  Prevent-Tab-Complete: false
  # 聊天发包最大长度限制
  Component-Max-Length: 32700
  # 是否允许Kether宽容解析
  Kether-Allow-Tolerance-Parser: true
  # 是否总是取消原版聊天事件 (需要配合其他插件使用时开启)
  Always-Cancel-Chat-Event: false
  # 欺骗客户端已开启安全聊天 (阻止右上角弹窗)
  Cheat-Client-Secure-Chat: false
  # 是否启用发包/处理包
  Use-Packets: true
  # 禁用的命令
  Disabled-Commands: []
  # 在这些世界禁用聊天监听器，世界名支持正则（完全匹配）
  # 示例: ['world', 'lobby', 'minigame_.*']
  Disabled-Worlds: []
  # 本服名称，作为跨服消息来源标识；留空则使用 server-port
  Server-Name: ''
  # 开启后，接收其他子服消息需要 <Server-Permission-Prefix><来源名称或端口> 权限
  # 来源子服自身的消息不受此限制，详见 跨服功能
  Receive-Server-Permission: false
  # 来源子服权限前缀，可自定义，例如 trchat.server.
  Server-Permission-Prefix: 'trchat.server.'

# 默认频道
Channel:
  Default: 'Normal' # 改为Global即可全局跨服聊天

::: warning
频道 `Bindings.Command` 只在开服时注册一次。修改命令配置后需要**重启整个服务端**才能生效，`/trchat reload` 不会注册新命令，也不会注销已有命令。
:::

# 数据库
Database:
  # 数据库类型 (SQLite,SQL,POSTGRESQL)
  Method: SQLite
  SQL:
    # 数据库地址
    host: localhost
    # 数据库端口 (MySQL: 3306, PostgreSQL: 5432)
    port: 3306
    # 数据库用户名
    user: root
    # 数据库密码
    password: root
    # 数据库名
    database: trixey
    # 数据库表名
    table: trchat_user_data

# Redis相关配置
Redis:
  enabled: false
  host: localhost
  port: 6379
  user: ~
  password: ~
  connect: 32
  timeout: 1000

# 聊天功能
Chat:
  # 消息拦截 (2.5.1+)
  Interception:
    # 内容相似度防刷屏
    Anti-Repeat:
      # 相似度阈值 (0-1), 超过则按相似消息处理
      Similarity: 0.85
      # 每个周期内 (Period) 允许发送的相似消息最大条数, 0 表示完全禁止连续发送相似消息
      Max-Per-Period: 0
      # 计数周期
      Period: '1m'
      # 是否检测周期内所有消息的相似度: true 检测周期内所有消息 (更严格); false 仅检测相邻两条消息 (2.5.2+)
      Compare-All: false
    # 消息发送频率限制
    Anti-High-frequency:
      # 每个周期内 (Period) 允许发送的消息最大条数, 0 表示无消息发送频率限制
      Max-Per-Period: 0
      # 计数周期
      Period: '1m'
    # 句内连续重复词组检测
    Anti-Duplicate-Phrase:
      # 句内连续重复词组允许的最大次数, 超过则拦截, 0 表示禁用此检测
      # 例如填2时: 发送"加我微信加我微信"放行, "加我微信加我微信加我微信"拦截
      Max-Repeat: 0
      # 词组白名单, 其中的词组无论连续重复多少次都不拦截
      Whitelist: ['哈', '6', '?', '？', '!', '！']
  # 聊天间隔冷却
  Cooldown: '2.0s'
  # 最大聊天长度
  Length-Limit: 100
  # 没有发言权限时禁止编辑 (true开启 false关闭)
  Permission-Check:
    # 告示牌
    Sign: false
    # 书与笔
    Book: false
    # 铁砧
    Anvil: false

# 颜色转换
Color:
  # 聊天颜色
  Chat: true
  # 告示牌颜色
  Sign: true
  # 铁砧颜色
  Anvil: true
  # 书本颜色
  Book: true

# 是否启用行内复合文本
Simple-Component:
  # 悬浮文字
  Hover: false
  # 铁砧
  Anvil: false
  # 告示牌
  Sign: false

# MiniMessage
MiniMessage:
  # 开启后频道文件中的text将使用MiniMessage解析 (兼容旧颜色格式)
  Text: false
```

## 消息拦截 (Chat.Interception)

> 版本要求: 2.5.1+

`settings.yml` -> `Chat.Interception` 分组用于防止刷屏, 包含三种独立的消息拦截策略 (2.5.1+):

| 分组 | 说明 | 相关配置 |
| --- | --- | --- |
| `Anti-Repeat` | 内容相似度防刷屏 | `Similarity` `Max-Per-Period` `Period` `Compare-All` |
| `Anti-High-frequency` | 消息发送频率限制 | `Max-Per-Period` `Period` |
| `Anti-Duplicate-Phrase` | 句内连续重复词组检测 | `Max-Repeat` `Whitelist` |

::: tip
拥有以下权限的玩家可绕过对应的拦截 (其余消息拦截均不生效):

* `trchat.bypass.repeat` - 绕过相似度防刷屏
* `trchat.bypass.duplicate` - 绕过连续重复词组检测
* `trchat.bypass.highfrequency` - 绕过消息发送频率限制
* `trchat.bypass.chatcd` - 绕过聊天间隔冷却
:::

## MiniMessage

MiniMessage 是 Adventure 提供的富文本格式, 支持更丰富的颜色、渐变、装饰等语法

* `settings.yml` -> `MiniMessage.Text: true` 开启后, 频道文件中的 `text` 将使用 MiniMessage 解析
* 解析时兼容旧颜色格式: `&a` / `§a` / `&#RRGGBB` / `&{#RRGGBB}` / `&x&R&R&G&G&B&B` 会自动转换为 MiniMessage 标签; `<r>` / `<rainbow#5>` / `<g:#fff:#000>` 会转为 MiniMessage 原生 `<rainbow>` / `<gradient>` 语法
* MiniMessage 模式下 TrChat 渐变/彩虹的速度与循环参数会被忽略 (MiniMessage 原生标签不支持); 未知标签保留为文本而不是报错
* 拥有 `trchat.minimessage` 权限的玩家可以在聊天消息中使用 MiniMessage 标签; 没有该权限时不受影响
* `/trchat tellmini <玩家> <消息>` 使用纯 MiniMessage 解析, 不转换旧颜色格式 (玩家为`*`时向所有在线玩家广播)

## special-chars.yml

> 版本要求: 2.4.14+

自定义特定字符 (如 Emoji) 的默认颜色

```yaml
SpecialChars: []
```

* `SpecialChars`: 需要固定颜色的字符列表 (支持单个字符与 Emoji 等 Unicode 字符)
* 配置完成后在对应频道的 `msg` 段开启 `special-char` 功能并指定颜色, 详见[频道格式](channel/format#消息设置-msg)
* 如果服务器使用包含彩色 Emoji 的资源包, 可在频道配置中将 `special-char-color` 设为 `&f`, 解决聊天中 Emoji 变色的现象
* 修改后执行 `/trchat reload` 或 `重载插件` 生效 (文件内附带了完整的 Emoji 示例列表可供参考)

## filter.yml

```yaml
Enable:
  # 聊天内容是否检测
  Chat: true
  # 告示牌是否检测
  Sign: true
  # 铁砧改名是否检测
  Anvil: true
# 云端词库
Cloud-Thesaurus:
  Enabled: true
  # 忽略词库中的内容
  Ignored: ['nt']
  # 词库地址
  Urls:
    - 'https://raw.githubusercontent.com/Yurinann/Filter-Thesaurus-Cloud/main/database.json' # 感谢南城提供的词库
    # 有时导致误判 自行开启
    # - 'https://raw.githubusercontent.com/konsheng/Sensitive-lexicon/main/ThirdPartyCompatibleFormats/TrChat/SensitiveLexicon.json'
# 本地词库
Local:
  - NMSL
  - fuck
  - shit
# 匹配时将花体 Unicode (如 𝕒、全角字母) 归一化后再匹配敏感词，显示文本保持原样
Normalize-Fancy-Text: false
# 匹配时忽略的标点符号
Ignored-Punctuations: ['!','.',',','#','$','%','&','*','(',')','|','?','/','@','"','\',';','[',']','{','}','+','~','-','_','=','^','<','>',' ','　','！','。','，','￥','（','）','？','、','“','‘','；','【','】','——','……','《','》','\\', '`']
# 敏感词白名单
WhiteList: ['has been']
# 替换成的内容
Replacement: '*'
```

* `WhiteList`: 白名单短语，命中短语内的字符不会被敏感词过滤替换。例如加入 `has been` 后，`has been` 不会被 `sb` 规则误伤；`has been sb` 仍会只替换后面的 `sb`。白名单允许字符间出现 `Ignored-Punctuations` 中的符号。
* `Ignored-Punctuations`: 匹配时忽略的符号。本地词库中包含这些符号时仍能命中，例如词库写入 `@$$` 后，玩家输入 `@$$` 会被替换。
* `Normalize-Fancy-Text`: 默认 `false`。开启后在**匹配时**把花体 Unicode（如 `𝕔𝕖𝕟𝕤𝕠𝕣𝕨𝕠𝕣𝕕`）、全角字母等兼容字符折叠回普通字符，用于阻止「花字」绕过词库；玩家实际收到的文本仍保持原字形，只有命中部分被 `Replacement` 替换。白名单短语同样按折叠后的字符匹配。修改词库或该开关后需重置词库，建议执行 `/trchat reload`。
* `Replacement`: 替换字符，仅支持单个字符。
* 修改后执行 `/trchat reload` 生效。