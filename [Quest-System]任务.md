# Quest System —— DayZ 任务系统（含对话与声望）

本模组为 DayZ 添加了完整的 **任务系统、对话系统、动态 NPC、声望机制**。

![system_quest](https://github.com/user-attachments/assets/5acbe7db-f7c5-42f6-916e-ab787f11fb40)

- **作者**：GHOST  
- **Discord**：https://discord.gg/wTZYZPm66Q  
- **网站**：http://ghost-dev.ru  

---

# `功能特性（Features）`

- **对话系统**：支持完整的 NPC 对话树，可根据玩家声望解锁不同回答；支持对话语音。
- **声望系统**：任务可基于玩家声望进行限制；完成或放弃任务会增加或降低声望。
- **动态 NPC 行为**：支持 NPC 根据玩家声望做出不同反应；支持设置 NPC 姿势/动作。
- **可移动 NPC 系统**：每个 NPC 可拥有每日行程计划，并通过电台向玩家广播 NPC 移动信息。
- **NPC 装备系统**：可为 NPC 设置衣服、武器、装备等。

---

# `任务类型（Quest Types）`

1. **击杀类**（按角色类型、僵尸类型或特定 SteamID 的玩家）
2. **寻找物品**（找到物品并拿在手上或放入背包）
3. **寻找并交付**（找到物品并交给指定 NPC）
4. **配送**（从 NPC A 取物 → 交给 NPC B）
5. **制作物品**（Craft）
6. **钓鱼**（钓到指定鱼类）
7. **狩猎**（击杀指定动物）
8. **种植**（收获作物）
9. **探索**（访问指定地点）
10. **隐藏点（Stash）搜寻**（系统自动生成 Stash）
11. **执行动作**（执行某个指定动作）
12. **区域清理**（进入区域并击杀僵尸/怪物，任务结束后区域消失）
13. **对象清理 + Mapping 刷新**（任务开始时生成 Mapping + 区域）
14. **机械台任务**（创建/修理/拆解——需配合“机械台”模组）

---

# `主配置文件参数（Main Config）`

## `"MAXIMUM_QUEST"`
可同时接受的最大任务数量。

## `"HIDE_QUEST"`
隐藏不可接取任务（1=开启，0=关闭）。

## `"CANCEL_QUEST"`
是否允许取消任务（1=开启，0=关闭）。

---

# `NPC 配置（NPC Settings）`

### `"NPC_ID"`
NPC 的唯一 ID。

### `"NPC_TYPE"`
NPC 类型（从 NPC 列表选择）。

### `"NPC_NAME"`
NPC 显示名称。

### `"NPC_NAME_FOR_ACTION"`
NPC 的动词格名称，用于对话文本中。

### `"NPC_ROLE"`
NPC 角色描述（信息展示用）。

### `"NPC_DESCRIPTION"`
NPC 的描述文本。

### `"ENABLE_TRANSFER"`
是否启用 NPC 移动系统（1=开启，0=关闭）。  
关闭后 NPC 使用固定坐标。

### `"NPC_AVATAR_PATH"`
NPC 头像图片路径。

### `"POSITION"`
NPC 坐标（固定模式下使用）。

### `"ORIENTATION"`
NPC 方向。

### `"STATIC_EMOTE_NAME"`
NPC 初始化时随机使用的动作/姿势。

### `"DYNAMIC_EMOTE_GOOD"`
玩家声望高时 NPC 的反应动作。

### `"DYNAMIC_EMOTE_NORMAL"`
普通声望时 NPC 的反应动作。

### `"DYNAMIC_EMOTE_BAD"`
低声望时 NPC 的反应动作。

### `"ATTACHMENTS"`
NPC 穿戴的装备列表。

### `"QUEST_START"`
可从该 NPC 接到的任务 ID（用“|”分隔，例如 `"1|2|4|51"`）。

### `"QUEST_FINISH"`
可在该 NPC 处提交的任务 ID。

---

# `NPC 声望设置（REPUTATION_SETTINGS）`

### `"LOW_REPUTATION"`
低声望阈值。

### `"HIGH_REPUTATION"`
高声望阈值。

---

# `NPC 对话配置（DIALOG_SETTINGS）`

### `"ID"`
对话唯一 ID。  
预留 ID：
- `"first"`：与该 NPC 的第一次对话  
- `"quest"`：打开任务面板  
- `"final"`：跳转到最终对话  
- `"quit"`：退出对话菜单  

### `"NPC_TEXT_LOW_REPUTATION"`
NPC 在低声望时的对话文本。

### `"NPC_TEXT_NORMAL"`
NPC 在普通声望时的对话文本。

### `"NPC_TEXT_HIGH_REPUTATION"`
NPC 在高声望时的对话文本。

### `"NPC_VOICE_LOW_REPUTATION"`
低声望时的音频文件列表。

### `"NPC_VOICE_NORMAL"`
普通声望的音频文件列表。

### `"NPC_VOICE_HIGH_REPUTATION"`
高声望的音频文件列表。

---

## `"ANSWERS"`（玩家回答选项）

### `"ANSWER_TEXT_LOW_REPUTATION"`
玩家在低声望的选项文本。

### `"ANSWER_TEXT_NORMAL"`
正常声望的选项。

### `"ANSWER_TEXT_HIGH_REPUTATION"`
高声望的选项。

### `"NPC_ANS_VOICE_*"`
NPC 回应语音列表。

### `"NEXT_ID_DIALOG_*"`
下一个对话 ID（根据声望分支）。

---

# `任务配置（Quest Settings）`

### `"ID"`
任务唯一 ID。

### `"RELOAD_QUEST"`
任务可再次领取的冷却时间（秒）。  
`-1` = 仅能完成一次。

### `"TIME_LIMIT_FOR_QUEST"`
任务限制时间（秒）。  
`-1` = 无时间限制。

### `"QUEST_NAME"`
任务名称。

### `"DESCRIPTION_SHORT"`
短描述（用于任务面板）。

### `"DESCRIPTION"`
完整任务描述。

### `"QUEST_REQUIRED"`
前置任务 ID（多个用 `|` 分隔）。

### `"GLOBAL_TYPE"`
任务类型（用于显示任务图标）。

### `"UNIQUE"`
时间限制任务模式（1=开启，仅指定时间可领取）。

---

## `"DAY_QUEST"` / `"HOUR_START"` / `"HOUR_FINISH"`  
用于设定任务可以领取的星期和时间段。

---

# `任务目标（TARGETS）`

目标规则根据类型不同而变化：

### `"TYPE_OBJECT"`
不同类型对应不同数据格式，例如：
- 类型 1/2/3/4/5/6/7/12：填写 ClassName  
- 类型 8：填写作物类名  
- 类型 9：填写坐标 `"X Y Z"`  
- 类型 10：填写 stash 类名  
- 类型 11：填写 Action 名称  

### `"COUNT"`
所需数量（不同类型含义不同）。

### `"SETTINGS"`
不同任务类型对应不同配置格式（如武器、距离、时间等）。

---

# `任务奖励（REWARDS）`

### `"TYPE_OBJECT"`
奖励物品 ClassName。

### `"COUNT"`
数量。

### `"QUANTITY"`
物品装填量。

### `"TYPE_NAME_OVERRIDE"`
覆盖显示名称。

### `"DESCRIPTION"`
奖励描述。

### `"SET_LIQUID"`
设置液体类型。

### `"HEALTH_LEVEL"`
物品耐久度。

### `"SETTINGS"`
液体/其他额外设置。

---

# `声望奖励`

### `"REPUTATION_REWARD"`
完成任务获得的声望。

### `"NEED_REPUTATION"`
领取任务所需的最低声望。

### `"REPUTATION_PENALTY"`
放弃任务扣除的声望（填写正数）。

---

# `Preset & Trigger 配置`

## `"ADMIN_STEAM_ID"`
有权更新任务系统的管理员 SteamID。

## `"ENABLE_NPC_VOICE"`
是否启用 NPC 语音功能。

---

## `"PRESET_SETTINGS"`（Stash 掉落 Preset）

每个 preset 包含：

- `"LOOT_PRESET"`：唯一 ID  
- `"STASH_POSITIONS"`：可生成坐标  
- `"ITEMS_LIST"`：刷入 Stash 的物品  

---

## `"TRIGGER_SETTINGS"`（AI/Zombie 区域触发器）

包含：

- `"POSITION"`  
- `"RADIUS"`  
- `"AI_SPAWN_POSITION"`  
- `"AI_SETTINGS"`（数量、ClassName、物品等）

---

## `"TIME_POSITION_NPC"`（NPC 行程系统）

支持：

- 不同星期的日程  
- 多地点坐标与朝向  
- 电台移动通知  

---

# `Mapping Settings`

用于任务 13 的 Mapping 组配置。

---

# `任务配置问答示例`

## 一次性任务
```
RELOAD_QUEST: -1
UNIQUE: 0
```

## 可重复（每 2 小时）
```
RELOAD_QUEST: 7200
UNIQUE: 0
```

## 按时间段开放（仅星期一）
```
RELOAD_QUEST: 1800
UNIQUE: 1
DAY_QUEST: ["Monday"]
HOUR_START: 0
MINUTE_START: 0
HOUR_FINISH: 23
MINUTE_FINISH: 59
```

