# ImmortalWrt MT798X 路由器固件在线自动编译

### MTK万能串口救砖：[MediaTek Filogic 系列路由器串口救砖教程](https://www.cnblogs.com/p123/p/18046679)
### 我的刷机教程：[Tutorial](https://github.com/lgs2007m/Actions-OpenWrt/tree/main/Tutorial) 可直接下载包含教程的刷机文件：[Router-Flashing-Files](https://github.com/lgs2007m/Actions-OpenWrt/releases/tag/Router-Flashing-Files)

---
<details>
<summary><h2>24.10固件编译说明</h2></summary>
  
#### 237大佬24.10 mt798x闭源仓库- [padavanonly/immortalwrt-mt798x-mtwifi](https://github.com/padavanonly/immortalwrt-mt798x-mtwifi).

#### 237大佬24.10 mt7988分支闭源仓库- [padavanonly/immortalwrt-mt798x-mtwifi;mt798x-mt799x-6.6-mtwifi](https://github.com/padavanonly/immortalwrt-mt798x-mtwifi/tree/mt798x-mt799x-6.6-mtwifi).

- Set LAN IP Address
- Manually Set Default Theme
- Choose UBI Size(only for 7DR7299)
- Build luci-app-dockerman(only for 7DR7299)
- Use xdr6078 eeprom(only for CLX-S20P)

- #### 说明
openwrt-24.10-6.6分支中5G Wi-Fi的MAC地址无法设置，会自动使用2.4G的MAC进行置位得到5G MAC，2.4G的MAC可以使用向b0dat配置文件添加MacAddress的方法设置，未找到5G MAC被修改的地方，暂时无法修改。  
mt798x-mt799x-6.6-mtwifi分支编译出来的7dr7299固件，使用发现两个问题：1.无线桥接无法使用；2.设置无线参数保存并应用，有线网口会重启。  

- #### 1. Set LAN IP Address
设置LAN IP地址（路由器登录地址），默认192.168.6.1。  

- #### 2. Manually Set Default Theme
设置[Fluent主题](https://github.com/LazuliKao/luci-theme-fluent)为默认主题，当编译配置config有多个主题也可以设置其它主题为默认主题，比如Argon、Design。  

- #### 3. Choose UBI Size(only for 7DR7299)
针对改闪存的机型，编译不同ubi分区大小的固件。  
原厂是128M闪存，编译固件ubi分区默认119.5MB，对应config是128M.mtwifi-cfg.config,建议固件最大96MB左右，过大会刷入失败；如果改了256M闪存，ubi分区是247.5MB，对应config是256M.mtwifi-cfg.config,建议固件最大224MB左右；512M闪存ubi分区是503.5M，对应config是512M.mtwifi-cfg.config,建议固件最大480MB左右。  

- #### 4. Build luci-app-dockerman(only for 7DR7299)
针对改闪存的机型，编译luci-app-dockerman。  
该选项默认关闭，不编译dockerman，改闪存的机型需要编译dockerman请打钩。  

- #### 5. Use xdr6078 eeprom(only for CLX-S20P)
默认使用TP的xdr6078的高功率eeprom，2.4G可提升至25dBm、5G提升至24dBm。  
对于使用mt7975无线芯片内置功放的AX6000机型，可以替换MT7986_iPAiLNA_EEPROM_AX6000.bin来取代机子原来的eeprom，进而提高无线功率，外置功放不能使用该方法。  
开启该选项会将名为MT7986_iPAiLNA_EEPROM_AX6000.bin的TP xdr6078的eeprom拷贝固件的firmware文件夹中，驱动检测到该文件并查询文件中的MAC是有效的，就不会从factory读取原机的eeprom了。  
如果是SPI NAND机型，还需要删除对应驱动下的这个补丁文件package/mtk/drivers/mt_wifi/patches-76xx/001-eeprom-flash-api.patch，237大佬的仓库已做好这些步骤，内置功放想要用高功率eeprom，只需要将编译配置文件config中的CONFIG_MTK_MT7986_NEW_FW=y注释掉即可。  

</details>

---
<details>
<summary><h2>21.02固件编译说明</h2></summary>

#### hanwckf大佬21.02 mt798x闭源仓库- [hanwckf/immortalwrt-mt798x](https://github.com/hanwckf/immortalwrt-mt798x).

#### 237大佬21.02 mt798x闭源仓库- [padavanonly/immortalwrt-mt798x](https://github.com/padavanonly/immortalwrt-mt798x).

#### hanwckf大佬mt798x uboot仓库- [hanwckf/bl-mt798x](https://github.com/hanwckf/bl-mt798x).

## MT7986 hanwckf workflow 手动运行可选项：
<details>
<summary>展开详细</summary>

- Select Source Branch
- Set LAN IP Address
- Choose WiFi Driver
- Choose Switch Driver
- [ ] Use luci-app-mtk wifi config
- [ ] Not build luci-app-dockerman

- #### 说明
百里源码中的WAN、LAN地址顺序已修复并固定了WiFi MAC地址，交换机驱动已改为使用GSW。  
储留箱S20P可同时编译DSA和GSW两种交换机驱动的固件，不用选择。  
YVR X6使用GSW，不可选择。  

- #### 1. Select Source Branch
默认使用 [lgs2007m/immortalwrt-mt798x](https://github.com/lgs2007m/immortalwrt-mt798x) 的 [v7672](https://github.com/lgs2007m/immortalwrt-mt798x/tree/v7672) 分支，该分支支持mt_wifi v7.6.7.2和v7.6.6.1，conninfra datconf warp使用v7.6.7.2版本配套的； [v7661](https://github.com/lgs2007m/immortalwrt-mt798x/tree/v7661) 分支也支持mt_wifi v7.6.7.2和v7.6.6.1，conninfra datconf warp改为v7.6.6.1版本配套的旧版。v7.6.7.3版本驱动听说有问题，未测试，观望中。  

- #### 2. Set LAN IP Address
设置LAN IP地址（路由器登录地址），默认192.168.1.1。  

- #### 3. Choose WiFi Driver
默认使用WiFi驱动版本v7.6.7.2-fw-20240823(recommend)。  
mt_wifi的firmware可选，warp默认使用v7.6.7.2配套的warp_20231229-5f71ec，firmware用驱动自带的，不可选。  
驱动版本v7.6.7.2-fw-default不建议使用，我使用5G无线，电脑打CS2同时手机刷视频，CS2会延迟增高卡顿。  
根据网络和ChatGPT查询，我理解：  
mt_wifi是MediaTek的WiFi驱动程序，主要用于控制无线网络功能，提供WiFi协议栈支持、无线电控制、连接管理等。  
warp是MediaTek的WiFi Warp Accelerator加速框架，通常用于WiFi网络数据处理的加速。  
mt_wifi和warp中的固件（firmware）是驱动程序与无线芯片之间的中间层。它通常被加载到无线芯片中，以控制其硬件功能，管理无线协议并处理数据传输，会影响无线性能和稳定性。  
v7.6.7.2-fw-20240823(recommend) 推荐，使用[mtk-openwrt-feeds(20240823)](https://git01.mediatek.com/plugins/gitiles/openwrt/feeds/mtk-openwrt-feeds/+/9de357f7abdbc03fd2daf9d9a9aa5ccce6f4fc30)  
v7.6.6.1-fw-20230808(recommend) 推荐，使用提取自TP-XDR6088固件的fw-20230808  
v7.6.7.2-fw-default 使用驱动包自带firmware fw-20231229  
v7.6.6.1-fw-default 使用驱动包自带firmware fw-20220906  
其他firmware可自行组合尝试：  
fw-20221208 使用mt7986-7.6.7.0-20221209-b9c02f-obj驱动包的fw-20221208  
fw-20230306 使用YVR X6的fw-20230306  
fw-20230421 使用mtk-openwrt-feeds(20230421)的fw-20230421  
fw-20231024 使用mtk-openwrt-feeds(20231024)的fw-20231024  
```
# SSH查看内核版本
uname -a
# 查看WiFi驱动版本
iwpriv ra0 get_driverinfo
# 查看WiFi驱动mt_wifi mt7986 firmware版本
strings /lib/firmware/7986_WACPU_RAM_CODE_release.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/mt7986_patch_e1_hdr.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/mt7986_patch_e1_hdr_mt7975.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/WIFI_RAM_CODE_MT7986.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/WIFI_RAM_CODE_MT7986_MT7975.bin | grep -E '202[0-9]{6}'
# 查看WiFi驱动warp mt7986 firmware版本
strings /lib/firmware/7986_WOCPU0_RAM_CODE_release.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/7986_WOCPU1_RAM_CODE_release.bin | grep -E '202[0-9]{6}'
# 或者
cat /proc/warp_ctrl/warp0/wo
```

- #### 4. Choose Switch Driver
该选项为百里专用，默认使用GSW交换机驱动，可选DSA交换机驱动。  
GSW：Gigabit Switch swconfig 模式，有交换机配置插件，不过京东云百里AX6000的WAN是单独接CPU的2.5G PHY RTL8221B，不接在MT7531交换机上，所以WAN不支持在交换机配置插件中设置VLAN。  
DSA：Distributed Switch Architecture 分布式交换架构模式，DSA没有单独的交换机配置插件，但在“网口”-“接口”-“设备”选项卡中的br-lan设备中的网桥VLAN过滤中可以查看网口状态设置VLAN。  
百里原厂固件使用的是DSA，hanwckf大佬源码中百里的交换机驱动先前是DSA，听说在WAN、LAN互换时硬件加速可能失效，但是我测试了是正常的。  
目前hanwckf大佬源码中百里已改为使用GSW，使用GSW在WAN、LAN互换时硬件加速正常，所以DSA、GSW随便用吧。  
两者具体区别可以参考OpenWrt社区资料：[converting-to-dsa](https://openwrt.org/docs/guide-user/network/dsa/converting-to-dsa) [dsa-mini-tutorial](https://openwrt.org/docs/guide-user/network/dsa/dsa-mini-tutorial)  

- #### 5. Use luci-app-mtk wifi config
该选项默认关闭，即按.mtwifi-cfg.config配置文件，使用mtwifi-cfg配置工具，需要使用旧的luci-app-mtk无线配置工具请打钩。  
mtwifi-cfg：为mtwifi设计的无线配置工具，兼容openwrt原生luci和netifd，可调整无线驱动的参数较少，配置界面美观友好。  
luci-app-mtk：源自mtk-sdk提供的配置工具，需要配合wifi-profile脚本使用，可调整无线驱动的几乎所有参数，配置界面较为简陋。  
区别详见大佬的博客[mtwifi无线配置工具说明](https://cmi.hanwckf.top/p/immortalwrt-mt798x/#mtwifi%E6%97%A0%E7%BA%BF%E9%85%8D%E7%BD%AE%E5%B7%A5%E5%85%B7%E8%AF%B4%E6%98%8E)  
.mtwifi-cfg.config配置文件中已设置使用mtwifi-cfg配置工具：  
CONFIG_PACKAGE_luci-app-mtwifi-cfg=y  
CONFIG_PACKAGE_luci-i18n-mtwifi-cfg-zh-cn=y  
CONFIG_PACKAGE_mtwifi-cfg=y  
CONFIG_PACKAGE_lua-cjson=y  

- #### 6. Not build luci-app-dockerman
该选项默认关闭，即按.mtwifi-cfg.config配置文件编译dockerman，不需要编译dockerman请打钩。  
.mtwifi-cfg.config配置文件中已设置编译dockerman：  
CONFIG_PACKAGE_luci-app-dockerman=y  

- #### 百里改无线发射功率
MT7976/MT7915射频前端芯片修改eeprom v2参考[mt7981_factory_txpwr_patch](https://github.com/4n0n4/mt7981_factory_txpwr_patch/blob/main/README_EN.md)。  
2.4 GHz: MT_EE_TX0_POWER_2G_V2 @ 0x441 (4 bytes)  
5 GHz: MT_EE_TX0_POWER_5G_V2 @ 0x445 (20 bytes)   
百里5G无线发射功率23dBm，2.4G发送功率25dBm。  
其中各个功率十六进制数据代表如下：  
23dBm x2A  
24dBm x2B  
25dBm x2C 或 x2D  
百里直接SSH使用下面命令，软修改（即不修改factory分区）5G为24dBm，修改好之后reboot重启即可。  
MT7986_ePAeLNA_EEPROM_AX6000.bin文件只在固件第一次启动时从factory复制出来，所以修改一次即可。  
```
hex_value='\x2B'
printf "$hex_value%.0s" $(seq 1 20) > /tmp/tmp.bin
dd if=/tmp/tmp.bin of=/lib/firmware/MT7986_ePAeLNA_EEPROM_AX6000.bin bs=1 seek=$((0x445)) conv=notrunc
```
当然也可以直接硬修改factory分区，使得以后每次刷新固件都不用再修改了。  
首先备份好原厂factory分区，然后修改MT7986_ePAeLNA_EEPROM_AX6000.bin并写入factory分区，再备份一次factory分区。  
自行到tmp下载保存好备份，然后reboot重启即可。  
```
hex_value='\x2B'
printf "$hex_value%.0s" $(seq 1 20) > /tmp/tmp.bin
dd if=$(blkid -t PARTLABEL=factory -o device) of=/tmp/mmcblk0px_factory_backup.bin conv=fsync
dd if=/tmp/tmp.bin of=/lib/firmware/MT7986_ePAeLNA_EEPROM_AX6000.bin bs=1 seek=$((0x445)) conv=notrunc
dd if=/tmp/tmp.bin of=$(blkid -t PARTLABEL=factory -o device) bs=1 seek=$((0x445)) conv=notrunc
dd if=$(blkid -t PARTLABEL=factory -o device) of=/tmp/mmcblk0px_factory.bin conv=fsync
```
- #### YVR X6改无线发射功率
YVR X6的2.4G 5G天线是通过双工器进行合路输出，出厂是2.4G 25dBm 5G 25dBm。  
25dBm x2E  
26dBm x30  
下面直接硬修改factory分区，把2.4G 5G同时拉到26dBm。  
自行到tmp下载保存好备份，然后reboot重启即可。  
```
hex_value='\x30'
printf "$hex_value%.0s" $(seq 1 24) > /tmp/tmp.bin
mtd_dev=$(grep -w "Factory" /proc/mtd | cut -d: -f1)
dd if="/dev/${mtd_dev}" of="/tmp/${mtd_dev}_Factory_backup.bin"
dd if="/dev/${mtd_dev}" of=/tmp/eeprom.bin
dd if=/tmp/tmp.bin of=/tmp/eeprom.bin bs=1 seek=$((0x441)) conv=notrunc
mtd write /tmp/eeprom.bin Factory
```
- #### 储留箱S20P改无线发射功率
详见刷机文件中的图片。  
</details>

---
## MT7981-eMMC-USB hanwckf workflow 手动运行可选项：
<details>
<summary>展开详细</summary>

- Select Source Branch
- Set LAN IP Address
- Choose WiFi Driver
- [x] Use nx30pro eeprom
- [ ] Use luci-app-mtk wifi config
- [ ] Not build luci-app-dockerman

- #### 说明
源码中的WAN、LAN地址顺序已修复  
RAX3000M算力版（RAX3000M-eMMC）的eMMC默认使用26MHz频率  
RAX3000Z增强版（XR30-eMMC）的eMMC默认使用52MHz频率  
BT-R320的eMMC默认使用52MHz频率  

- #### 1. Select Source Branch
默认使用 [lgs2007m/immortalwrt-mt798x](https://github.com/lgs2007m/immortalwrt-mt798x) 的 [v7672](https://github.com/lgs2007m/immortalwrt-mt798x/tree/v7672) 分支，该分支支持mt_wifi v7.6.7.2和v7.6.6.1，conninfra datconf warp使用v7.6.7.2版本配套的； [v7661](https://github.com/lgs2007m/immortalwrt-mt798x/tree/v7661) 分支也支持mt_wifi v7.6.7.2和v7.6.6.1，conninfra datconf warp改为v7.6.6.1版本配套的旧版。v7.6.7.3版本驱动听说有问题，未测试，观望中。  

- #### 2. Set LAN IP Address
设置LAN IP地址（路由器登录地址），默认192.168.1.1。  

- #### 3. Choose WiFi Driver
默认使用WiFi驱动版本v7.6.7.2-fw-20240823(recommend)。  
mt_wifi的firmware可选，warp默认使用v7.6.7.2配套的warp_20231229-5f71ec，firmware用驱动自带的，不可选。  
【mt7981的机子上未测试，建议直接使用推荐的选项。】  
根据网络和ChatGPT查询，我理解：  
mt_wifi是MediaTek的WiFi驱动程序，主要用于控制无线网络功能，提供WiFi协议栈支持、无线电控制、连接管理等。  
warp是MediaTek的WiFi Warp Accelerator加速框架，通常用于WiFi网络数据处理的加速。  
mt_wifi和warp中的固件（firmware）是驱动程序与无线芯片之间的中间层。它通常被加载到无线芯片中，以控制其硬件功能，管理无线协议并处理数据传输，会影响无线性能和稳定性。  
v7.6.7.2-fw-20240823(recommend) 推荐，使用[mtk-openwrt-feeds(20240823)](https://git01.mediatek.com/plugins/gitiles/openwrt/feeds/mtk-openwrt-feeds/+/9de357f7abdbc03fd2daf9d9a9aa5ccce6f4fc30)  
v7.6.6.1-fw-20230306(recommend) 推荐，使用提取自H3C-NX30Pro固件的fw-20230306  
v7.6.7.2-fw-default 使用驱动包自带firmware fw-20231229  
v7.6.6.1-fw-default 使用驱动包自带firmware fw-20220906  
其他firmware可自行组合尝试：  
fw-20230330 使用提取自TP-XDR3030固件的fw-20230330  
fw-20230411 使用提取自H3C-NX30Pro固件的fw-20230411  
fw-20230717 使用提取自Xiaomi-AX3000T固件的fw-20230717  
fw-20231024 使用mtk-openwrt-feeds(20231024)的fw-20231024  
```
# SSH查看内核版本
uname -a
# 查看WiFi驱动版本
iwpriv ra0 get_driverinfo
# 查看WiFi驱动mt_wifi mt7981 firmware版本
strings /lib/firmware/7981_WACPU_RAM_CODE_release.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/mt7981_patch_e1_hdr.bin | grep -E '202[0-9]{6}'
strings /lib/firmware/WIFI_RAM_CODE_MT7981.bin | grep -E '202[0-9]{6}'
# 查看WiFi驱动warp mt7981 firmware版本
strings /lib/firmware/7981_WOCPU0_RAM_CODE_release.bin | grep -E '202[0-9]{6}'
# 或者
cat /proc/warp_ctrl/warp0/wo
```

- #### 4. Use nx30pro eeprom
该选项默认开启，即使用nx30pro的高功率eeprom，不需要请取消打钩。  
不使用独立fem无线功放的MT7981B路由器可以通过替换高功率的eeprom提高信号强度。  
RAX3000M/XR30的factory eeprom设置功率不高，2.4G是23dBm、5G是22dBm，使用NX30 PRO的高功率eeprom，2.4G可提升至25dBm、5G提升至24dBm。  
开启该选项会使用NX30 PRO的eeprom替换掉固件中的MT7981_iPAiLNA_EEPROM.bin文件。  
如果是SPI NAND机型，还需要删除对应驱动下的这个补丁文件package/mtk/drivers/mt_wifi/patches-76xx/001-eeprom-flash-api.patch。  

- #### 5. Use luci-app-mtk wifi config
该选项默认关闭，即按.mtwifi-cfg.config配置文件，使用mtwifi-cfg配置工具，需要使用旧的luci-app-mtk无线配置工具请打钩。  
mtwifi-cfg：为mtwifi设计的无线配置工具，兼容openwrt原生luci和netifd，可调整无线驱动的参数较少，配置界面美观友好。  
luci-app-mtk：源自mtk-sdk提供的配置工具，需要配合wifi-profile脚本使用，可调整无线驱动的几乎所有参数，配置界面较为简陋。  
区别详见大佬的博客[mtwifi无线配置工具说明](https://cmi.hanwckf.top/p/immortalwrt-mt798x/#mtwifi%E6%97%A0%E7%BA%BF%E9%85%8D%E7%BD%AE%E5%B7%A5%E5%85%B7%E8%AF%B4%E6%98%8E)  
.mtwifi-cfg.config配置文件中已设置使用mtwifi-cfg配置工具：  
CONFIG_PACKAGE_luci-app-mtwifi-cfg=y  
CONFIG_PACKAGE_luci-i18n-mtwifi-cfg-zh-cn=y  
CONFIG_PACKAGE_mtwifi-cfg=y  
CONFIG_PACKAGE_lua-cjson=y  

- #### 6. Not build luci-app-dockerman
该选项默认关闭，即按.mtwifi-cfg.config配置文件编译dockerman，不需要编译dockerman请打钩。  
.mtwifi-cfg.config配置文件中已设置编译dockerman：  
CONFIG_PACKAGE_luci-app-dockerman=y  
</details>
</details>

---
### 感谢P3TERX的Actions-OpenWrt
- [P3TERX](https://github.com/P3TERX/Actions-OpenWrt)
[Read the details in my blog (in Chinese) | 中文教程](https://p3terx.com/archives/build-openwrt-with-github-actions.html)
