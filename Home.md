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
`{"basename":"Wilde","callsign":"Springfield11","coalition":2,"event":"takeoff","is_ai":false,"pilot_name":"Pilot #109","player_name":"飞天陈皮皮","player_type":"FA-18C_hornet","player_ucid":"f16ca6531df3b58ce287ce05a9dcc867","time":61836.957}`
