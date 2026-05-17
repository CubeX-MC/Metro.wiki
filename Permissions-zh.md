[English](Permissions-en) | **中文**

# 权限参考

## 标准权限

| 权限 | 默认值 | 描述 |
| :--- | :--- | :--- |
| `metro.admin` | OP | 允许使用所有管理命令（继承 `metro.tp`） |
| `metro.use` | 所有人 | 允许使用地铁系统（右键铁轨乘车） |
| `metro.gui` | 所有人 | 允许打开 `/m gui` |
| `metro.tp` | 否 | 允许传送至停靠区 |
| `metro.line.create` | 否 | 允许创建新线路 |
| `metro.stop.create` | 否 | 允许创建新停靠区 |
| `metro.portal.create` | 否 | 允许创建矿车传送门 |

## 元素级信任与所有权

每条线路、停靠区和传送门都有自己的**所有者**和管理员列表。

### 所有者
- 创建时自动设为创建者。
- 可使用 `owner` 子命令转移。
- 拥有元素的完全控制权（删除、配置、信任管理）。

### 管理员
- 使用 `trust`/`untrust` 子命令添加/移除。
- 可管理元素但不能转移所有权或删除（具体取决于实现）。

### 命令
- `/m line trust <line_id> <玩家>`
- `/m line untrust <line_id> <玩家>`
- `/m line owner <line_id> <玩家>`
- `/m stop trust <stop_id> <玩家>`
- `/m stop untrust <stop_id> <玩家>`
- `/m stop owner <stop_id> <玩家>`
- `/m portal trust <portal_id> <玩家>`
- `/m portal untrust <portal_id> <玩家>`
- `/m portal owner <portal_id> <玩家>`

### 服务器所有元素

由旧版本插件创建的元素（在所有权系统引入之前）没有所有者或管理员。这些元素被视为**服务器所有**，仅拥有 `metro.admin` 或 OP 权限的玩家可管理。

## 停靠区线路接入

停靠区可通过接入白名单限制可使用的线路：

- `/m stop link allow <stop_id> <line_id>` — 允许线路接入
- `/m stop link deny <stop_id> <line_id>` — 从白名单移除

当白名单非空时，仅白名单中的线路可将此停靠区加入路线。白名单为空时，任何线路均可接入。
