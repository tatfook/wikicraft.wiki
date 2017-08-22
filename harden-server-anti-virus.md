# virus and rootkit

很多人说linux系统相比windows要安全，病毒和木马都会比较少，这种论断是没有什么根据的

参见 在251中木马的一次经历
[linux下gates病毒][gates]，虽然不是自己的博客，但是所有症状都是一样的


## anti virus

感染病毒的方式多种多样，主动防范过于繁琐，被动地进行周期性检测查杀也是不错的策略

### 使用[clamav][clamav]

clamav，开源免费，有开源社区经验积累的病毒扫描工具

安装

    apt-get install clamav

安装之后会运行`clamav-freshclam`的服务，用于在后台更新病毒库。查看其状态

    service clamav-freshclam status

很大程度更新会失败，修改配置文件`/etc/clamav/freshclam.conf`

    # 将local改为cn
    DatabaseMirror db.cn.clamav.net

重启服务

    service clamav-freshclam restart

更新库之后，进行全盘扫描（需要一些时间）

    sudo clamscan -r --bell -i /


## anti rootkit

rootkit是入侵者常使用的工具包，存在rootkit就是一个危险的信号

### 使用



























[gates]: http://wrfly.kfd.me/Linux%E4%B8%8BGates%E7%97%85%E6%AF%92/
[clamav]: https://www.clamav.net/
