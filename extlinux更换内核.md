
= extlinux更换内核

我们这里提供一个手工更换内核的方法，以帮助开发者理解extlinux的解析和加载过程。
在熟悉后，建议读者根据自己的开发环境，写成脚本。

== 基本原理

extlinux加载内核和dtb的过程是，先读取启动分区下的/boot/extlinux/extlinux.conf，
然后解析对应的label，按照解析结果到对应路径加载内核和dtb到内存，最后，执行流跳入内核入口。

== 需要修改的项

=== 先展示下未修改前的extlinux配置文件：

```
[root@openeuler-riscv64 ~]# cat /boot/extlinux/extlinux.conf
         menu title U-Boot menu for openEuler RISC-V TH1520
         timeout 50
         default openEuler-riscv

         label openEuler-riscv
                 menu label Linux openEuler-riscv
                 kernel /vmlinuz-6.6.0-72.0.0.76.oe2403sp1.riscv64
                 fdtdir /dtb-6.6.0-72.0.0.76.oe2403sp1.riscv64
                 append root=/dev/mmcblk0p4 console=ttyS0,115200 rootwait rw earlycon clk_ignore_unused loglevel=7 eth= rootrwoptions=rw,noatime rootrwreset=yes selinux=0
```

=== 我们需要在最下方添加一个label：

```
[root@openeuler-riscv64 ~]# cat /boot/extlinux/extlinux.conf
         menu title U-Boot menu for openEuler RISC-V TH1520
         timeout 50
         default openEuler-riscv

         label openEuler-riscv
                 menu label Linux openEuler-riscv
                 kernel /vmlinuz-6.6.0-72.0.0.76.oe2403sp1.riscv64
                 fdtdir /dtb-6.6.0-72.0.0.76.oe2403sp1.riscv64
                 append root=/dev/mmcblk0p4 console=ttyS0,115200 rootwait rw earlycon clk_ignore_unused loglevel=7 eth= rootrwoptions=rw,noatime rootrwreset=yes selinux=0
         label openEuler-riscv
                 menu label Linux openEuler-test	###这里随便改个名字，能跟上面那个label区分开就行
                 kernel /Image		### 你内核的名字
                 fdtdir /dtb-test      ### 相当于复制了一份dtb-6.6.0-72.0.0.76.oe2403sp1.riscv64的目录结构
                 append root=/dev/mmcblk0p4 console=ttyS0,115200 rootwait rw earlycon clk_ignore_unused loglevel=7 eth= rootrwoptions=rw,noatime rootrwreset=yes selinux=0
```

=== 然后开机的时候在如下页面选对应的序号：

```
Retrieving file: /extlinux/extlinux.conf
812 bytes read in 2 ms (396.5 KiB/s)
U-Boot menu for openEuler RISC-V TH1520
1:      Linux openEuler-riscv
2:      Linux openEuler-test
Enter choice: 2
```

我这里选2，openEuler-test就是之前添加的新label。按下回车，就会加载内核，继续启动流程。

需要注意的是，dtb存放的位置，要放在对应的厂商目录下，比如licheepi 4a的dtb是放在这里：

```
[root@openeuler-riscv64 ~]# ls /boot/dtb-test/thead/th1520-lichee-pi-4a.dtb 
/boot/dtb-test/thead/th1520-lichee-pi-4a.dtb
```

这意味着，需要按照在extlinux.conf中新加的label中fdtdir的字段新建目录：

```
mkdir -p /boot/dtb-test/thead
```

该操作只需要执行一次，后续每次换内核时只需要把th1520-lichee-pi-4a.dtb放在thead下就行。


== 示例

下面以licheepi 4a为例，演示以上步骤：

烧好系统后，启动，登录进系统。

=== 修改extlinux

```
[root@openeuler-riscv64 ~]# cat /boot/extlinux/extlinux.conf 
         menu title U-Boot menu for openEuler RISC-V TH1520
         timeout 50
         default openEuler-riscv

         label openEuler-riscv
                 menu label Linux openEuler-riscv
                 kernel /vmlinuz-6.6.0-72.0.0.76.oe2403sp1.riscv64
                 fdtdir /dtb-6.6.0-72.0.0.76.oe2403sp1.riscv64
                 append root=/dev/mmcblk0p4 console=ttyS0,115200 rootwait rw earlycon clk_ignore_unused loglevel=7 eth= rootrwoptions=rw,noatime rootrwreset=yes selinux=0
         label openEuler-riscv
                 menu label Linux openEuler-test
                 kernel /Image
                 fdtdir /dtb-test
                 append root=/dev/mmcblk0p4 console=ttyS0,115200 rootwait rw earlycon clk_ignore_unused loglevel=7 eth= rootrwoptions=rw,noatime rootrwreset=yes selinux=0
```

=== 创建dtb文件夹：

```
mkdir -p /boot/dtb-test/thead
```

=== 放置内核

把编译好的内核、dtb、模块放到开发板的root目录下，执行:

```
cp riscv/boot/Image /boot/
cp riscv/boot/th1520-lichee-pi-4a.dtb /boot/dtb-test/thead/
cp -r riscv/lib/modules/6.6.71-00200-gf1d4bbe96860 /lib/modules/
sync
```

记得根据自己的内核位置，更换对应的路径。

=== 重启

执行reboot，到以下界面选2，按下回车：

```
Retrieving file: /extlinux/extlinux.conf
812 bytes read in 2 ms (396.5 KiB/s)
U-Boot menu for openEuler RISC-V TH1520
1:      Linux openEuler-riscv
2:      Linux openEuler-test
Enter choice: 2
```

=== 检查内核版本

登录进系统，检查内核是否更换成功：

```
[root@openeuler-riscv64 ~]# cat /proc/version
Linux version 6.6.66-00200-gf1d4bbe96860 (yt@yt) (riscv64-linux-gcc (GCC) 14.2.0, GNU ld (GNU Binutils) 2.42) #6 SMP PREEMPT Sun Jan 26 22:55:53 CST 2025
```
