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
### 事件组一: takeoff | land   
`
示例:<br/>
{<br/>
    "basename":"Wilde",<br/>
    "callsign":"Springfield11",<br/>
    "coalition":2,<br/>
    "event":"takeoff",<br/>
    "is_ai":false,<br/>
    "pilot_name":"Pilot #109",<br/>
    "player_name":"飞天陈皮皮",<br/>
    "player_type":"FA-18C_hornet",<br/>
    "player_ucid":"f16ca6531df3b58ce287ce05a9dcc867",<br/>
    "time":61836.957<br/>
}<br/>
basename: 起飞or着陆机场名称 (于航母或者其他地面上着陆统一显示为Wilde)<br/>
callsign: 玩家游戏内呼号<br/>
coalition: 玩家阵营 0:观察者 1.红方 2.蓝方<br/>
event: 事件名称<br/>
is_ai: 是否为AI玩家<br/>
pilot_name: 飞行员名称<br/>
player_name: 玩家昵称<br/>
player_type: 玩家载具名称<br/>
player_ucid: 玩家唯一识别符<br/>
time: 游戏内时间戳<br/>
`
