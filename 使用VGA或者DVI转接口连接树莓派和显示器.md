第一次使用启动树莓派的时候，不能直接输出到VGA或者DVI显示器，需要做如下修改:

打开sd卡中根目录下的config.txt（如果是第二次使用树莓派，可以`sudo vim /boot/config.txt`），最后追加如下配置

>hdmi_safe=1

>overscan_left=-30

>overscan_right=-30

>overscan_top=-30

>overscan_bottom=-30

>hdmi_group=2

>hdmi_mode=4

>hdmi_drive=2

>config_hdmi_boost=4