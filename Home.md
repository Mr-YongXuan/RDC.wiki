hi~ 欢迎尝试使用RDC开源组件, 该组件通过http的方式与其他语言进行交互, 达成计算, 控制, 存储DCS的目的。

# 准备工作   
1.下载or克隆代码。   
2.将目录中的LuaSocket覆盖至DCS安装目录(由于DCS每次更新都会还原该目录, 所以每次游戏更新后都需要重新覆盖, 或者建议您直接将该目录设置为只读)。   
3.将Scripts目录移动到 C:\Users\<用户名>\Saved Games\DCS 下。   

# 配置修改   
在Scripts/rdc_april/RDC_Config.lua中, 您需要修改:   
`RDC.PUSH_URL = "http://127.0.0.1/rdc/api/v1/dataPort"`   
该地址为游戏内事件回调接口, 当游戏内发生任何事件时, RDC都会通过**POST**的方式将事件信息提交至您开发的接口上。   

# RDC主动提交事件数据格式   
RDC通过json提交数据, 对于不同的事件, 对应的json结构也会发生一定的变化, 以下是详细的说明:   
### 事件组一:
takeoff | land     
```
{
    "basename":"Wilde",
    "callsign":"Springfield11",
    "coalition":2,
    "event":"takeoff",
    "is_ai":false,
    "pilot_name":"Pilot #109",
    "player_name":"飞天陈皮皮",
    "player_type":"FA-18C_hornet",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",
    "time":61836.957
}
```
解释:   
basename: 起飞or着陆机场名称 (于航母或者其他地面上着陆统一显示为Wilde)   
callsign: 玩家游戏内呼号   
coalition: 玩家阵营 0:观察者 1.红方 2.蓝方   
event: 事件名称   
is_ai: 是否为AI玩家   
pilot_name: 飞行员名称   
player_name: 玩家昵称   
player_type: 玩家载具名称   
player_ucid: 玩家唯一识别符   
time: 游戏内时间戳   

### 事件组二: 
crash|eject|refuelingStart|dead|pilotDead|refuelingStop|birth|pilotFailure|detailedFailure|engineStartup|engineShutdown|playerEnterUnit|playerLeaveUnit   
```
{
    "callsign":"Pontiac12",
    "coalition":1,
    "event":"eject",
    "is_ai":true,
    "pilot_name":"A2A_Spawn_Init_NORM#001-02",
    "player_name":"",
    "player_type":"Su-33",
    "player_ucid":"",
    "time":63792.68
}
```
解释:     
callsign: 玩家游戏内呼号   
coalition: 玩家阵营 0:观察者 1.红方 2.蓝方   
event: 事件名称   
is_ai: 是否为AI玩家   
pilot_name: 飞行员名称   
player_name: 玩家昵称   
player_type: 玩家载具名称   
player_ucid: 玩家唯一识别符   
time: 游戏内时间戳   

### 特殊事件:
shot
```
{
    "callsign":"Springfield11",
    "coalition":2,
    "event":"shot",
    "is_ai":false,
    "pilot_name":"Pilot #109",
    "player_name":"飞天陈皮皮",
    "player_type":"FA-18C_hornet",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",
    "time":63846.755,
    "weapon_name":"AIM_120C",
    "weapon_type":2
}
```
解释:   
callsign: 玩家游戏内呼号   
coalition: 玩家阵营 0:观察者 1.红方 2.蓝方   
event: 事件名称   
is_ai: 是否为AI玩家   
pilot_name: 飞行员名称   
player_name: 玩家昵称   
player_type: 玩家载具名称   
player_ucid: 玩家唯一识别符   
time: 游戏内时间戳   
weapon_name: 发射的武器名称   
weapon_type: 武器的类型, 详情可以参考DCS的枚举, 但该数据经过我多次测试发现几乎所有武器类型都为2, 所以这可能是不准确的   

### 特殊事件:
hit
tips: 由于该事件在发生撞机或者多人同时高速射击目标时会产生大量的hit事件, 建议在接收hit事件时采用队列或者其他方式,最高可能会产生每秒近3000次的hit事件。   
```
{
    "callsign":"Springfield11",
    "coalition":2,
    "event":"hit",
    "is_ai":false,
    "pilot_name":"Pilot #109",
    "player_name":"飞天陈皮皮",
    "player_type":"FA-18C_hornet",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",
    "target_callsign":"Pontiac11",
    "target_coalition":1,
    "target_is_ai":true,
    "target_name":"",
    "target_pilot_name":"A2A_Spawn_Init_NORM#001-01",
    "target_type":"Su-33",
    "time":63830.115,
    "weapon_name":"AIM_9X",
    "weapon_type":2
}
```
解释:   
callsign: 玩家游戏内呼号   
coalition: 玩家阵营 0:观察者 1.红方 2.蓝方   
event: 事件名称   
is_ai: 是否为AI玩家   
pilot_name: 飞行员名称   
player_name: 玩家昵称   
player_type: 玩家载具名称   
player_ucid: 玩家唯一识别符   
target_callsign: 目标玩家呼号   
target_coalition: 目标玩家阵营   
target_is_ai:true: 目标玩家是否为AI   
target_name: 目标玩家昵称   
target_pilot_name: 目标玩家飞行员昵称   
target_type: 目标玩家载具名称   
time: 游戏内时间戳   
weapon_name: 发射的武器名称   
weapon_type: 武器的类型, 详情可以参考DCS的枚举, 但该数据经过我多次测试发现几乎所有武器类型都为2, 所以这可能是不准确的   

### 特殊事件:
inair_time   
tips: 该事件并非DCS标准事件, 由RDC自行生成, 在玩家发生着陆 坠机 弹射 断开连接 更改slot等行为时上报玩家制空时长   
```
{
    "event":"inair_time",
    "inair_second":161,
    "plane":"FA-18C_hornet",
    "player_name":"飞天陈皮皮",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867"
}
```

### 特殊事件:
game_time   
tips: 该事件并非DCS标准事件, 由RDC自行生成, 在玩家发生 断开连接 时上报玩家在服务器游玩总时长   
```
{
    "event":"game_time",
    "player_name":"明日香",
    "player_ucid":"9a7305a6a9a92e3ed4f0243120a46e10",
    "total_second":264
}
```

### 特殊事件:
kill   
```
{
    "event":"kill",
    "player_name":"飞天陈皮皮",
    "player_side":2,
    "player_type":"FA-18C_hornet",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",
    "victim_name":"AI_CONTROLLER",
    "victim_side":1,
    "victim_type":"MiG-23MLD",
    "victim_ucid":"",
    "weapon_used":"F/A-18 Lot 20"
}
```

### 特殊事件:
firendly_kill   
```
{
    "event":"firendly_kill",
    "player_name":"飞天陈皮皮",
    "player_side":2,
    "player_type":"FA-18C_hornet",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",
    "victim_name":"AI_CONTROLLER",
    "victim_side":1,
    "victim_type":"MiG-23MLD",
    "victim_ucid":"",
    "weapon_used":"F/A-18 Lot 20"
}
```

### 特殊事件:
connect   
```
{
    "event":"connect",
    "player_ipaddr":"打码.打码.打码.打码:5466",
    "player_name":"飞天陈皮皮",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867"
}
```

### 特殊事件:
disconnect   
tips: disconnect事件目前有点小bug, 预期将在下个版本修复, 该bug导致无法得知哪个玩家断开连接。   
```
{
    "event":"disconnect",
    "player_name":"AI_CONTROLLER",
    "player_ucid":""
}
```

### 特殊事件:
change_slot 玩家切换载具或回到观众席
```
{
    "event":"change_slot",
    "player_name":"飞天陈皮皮",
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",
    "prev_side":0,
    "solt_id":"401"
}
```
解释:   
prev_side: 切换席位前选择的阵营 0:观众席 1:红方 2:蓝方   
solt_id: 当前席位id   
