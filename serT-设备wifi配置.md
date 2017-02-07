serT 是基于wifi的串口透传设备, 因此使用的基础,就是需要加入有公网连接的2.4G wifi网络.


serT 使用的芯片是ESP8285(ESP8266), 支持以下三种配网方式:

1. smartConfig(推荐,配置成功率高)
步骤1. 长按键,等待白色指示灯闪烁(双闪),松开按键, 设备立即重启,进入配网模式.
步骤2. 使用手机app,使得设备加入wifi网络.

    手机app:

    [esp8266 smartconfig, 安卓](https://play.google.com/store/apps/details?id=com.cmmakerclub.iot.esptouch)

    [esp touch, 安卓 ios, 开源](https://espressif.com/en/support/download/apks)

2. 微信airkiss
步骤1. 同smartconfig.
步骤2. 使用微信app,使得设备加入wifi网络.
说明: 需要用户自己关注有airkiss的微信公众号使用.

3. 烧写配置文件
见配置文件[sert配置文件说明](https://github.com/coffeerr2004001/serT/wiki/serT-%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E8%AF%B4%E6%98%8E)

