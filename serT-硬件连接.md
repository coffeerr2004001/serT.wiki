serT 模块硬件连接

管脚定义如图示:

![serT连接](http://i216.photobucket.com/albums/cc215/coffeerr2004001/gj1.png)

使用使用serT模块, 最少需要连接图中红框内的4条数据线.

此外以下脚可以使用,也可以悬空:
* Flash脚(esp8285 gpio0),连接至板上按键,功能为1.进入loader模式(按键后上电或者复位) 2.长按进入smartconfig/airkiss模式.
* Status脚(esp8285 gpio5),连接至板上灯1(白灯),指示设备状态, 1. 闪烁:正在联网,2.常量连接成功,3.双闪smartconfig/airkiss模式.
* rst脚(esp8285 gpio5),低电平复位.
* dtx脚, 烧写时使用的tx脚(烧写时,rx脚与通信时相同).



烧写时, 连接的串口有变化, 需要连接图示的串口:
![serT编程连接](http://i216.photobucket.com/albums/cc215/coffeerr2004001/gj2.png)

