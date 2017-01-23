serT 需要连接wifi路由器, 及mqtt server, 以完成传输功能,另外还需要波特率等其他设置, 这些设置是通过配置文件完成的.

配置文件名为config.json(名称无关), 内容为一个json字符串, 长度需要小于512byte. 这个文件需要通过烧写功能烧写到地址:0x6f000.

配置json基本字段内容为:
```json
{
"baudrate":115200,
"sert_topic":"sertcom_123",
"mqtt_server":"iot.eclipse.org",
"mqtt_port":1883,
"end":"end"
}
```



