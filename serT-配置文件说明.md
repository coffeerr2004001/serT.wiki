serT 需要连接wifi路由器, 及mqtt服务器, 以完成传输功能,另外还需要波特率等其他设置, 这些设置是通过配置文件完成的.

配置文件名为config.json(名称无关), 内容为一个json字符串, 长度需要小于512byte. 这个文件需要通过烧写功能烧写到地址:0x6f000.

一个基本的config.json配置文件为:
```json
{
"baudrate":115200,
"sert_topic":"sertcom_123",
"mqtt_server":"iot.eclipse.org",
"mqtt_port":1883,
"end":"end"
}
```
其中"baudrate"字段为波特率设置,支持的范围为9600,115200,74880.

**其中"sert_topic"字段是设备间传输使用的topic,同一个服务器上,使用同一个topic的设备,会自动组成设备组,一个设备的串口数据会透传到同组说有的设备, 因此sert_topic用户可以自定义有一定复杂程度的字符串,并注意保密,长度限制为20byte**

"mqtt_server",和"mqtt_port"标记使用的mqtt服务器.

除了以上字段外, 以下字段为可选:
`
    "ap_ssdi":"[ssid]"
    "ap_password":"[password]"
`
用于设备写入wifi路由器设置, 当设备无法使用smartconfig设置或者airkiss设置时, 可以在配置文件中预写入wifi路由器用户名和密码,
写入后设备便不能通过按键进入配置模式.以上两个配置需要成对出现.


`
    "mqtt_username":"[user]"
    "mqtt_password":"[password]"
`
用以设置mqtt服务器的用户名密码, 用以连接加密的mqtt服务器.以上两个配置需要成对出现.

一个完整的config.json配置文件(服务器仅做示例):

```json
{
"ap_ssdi":"****",
"ap_password":"****",

"baudrate":74880,

"sert_topic":"sertcom_123",

"mqtt_server":"f.vvlogic.com",
"mqtt_port":9001,
"mqtt_username":"**",
"mqtt_password":"**",

"end":"end"
}
```
配置文件中可以出现其他无关的字段, 只要json格式正确,长度不超过**512byte**即可.






