# OTA 后操作

先让系统完成 OTA 安装，暂不重启。管理页的“OTA 后操作”会自动显示另一槽：当前 A 对应 B，当前 B 对应 A。

在同一分组中选择需要保留的 first-stage、vendor_boot。点击执行后，确认框列出目标槽和平台对应的操作。确认与刚安装的 OTA 一致后再继续。

Canoe 检查目标 ABL 的入口能力，需要时保留当前可用旧 ABL，并由目标固件生成 boot.efi。BDS 写入 efisp 分区。

Hawi 读取、修补目标槽自己的 UefiSecApp，从目标 android_esp 生成 boot.efi，BDS 更新到 qmcs。它不降级 ABL，也不跨槽复制 UefiSecApp。

两平台共用 persist/efisp 启动目录，因此新系统需要匹配的加载器。仅更新菜单不等于完成 OTA 保留。应用会检查目标是否已经处理；如果目标镜像没有变化，不应反复覆盖。

完成后查看结果再重启。测试当前槽修补不能代替真实 OTA 过程；遇到异常应保留目标槽信息、应用日志和 OTA 版本。
