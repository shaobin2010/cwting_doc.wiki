由于通讯模块和Host MCU都需要升级固件，因此定义了`FOTA`和`SOTA`.
* `FOTA` : 用于升级通讯模块， 一般采用差分方式，有的叫DFOTA。
* `SOTA` : 用于升级Host MCU。

**升级包下载后，设备升级前，请对升级包内容惊醒合法性校验。**
**务必使用平台为升级包生成的摘要校验升级包的完整性。**

## 前提条件
* 仅支持LwM2M协议
* 升级包必须5M以内
* 升级包分片`默认500字节`
* 仅支持zip类型文件
## 操作步骤
### 准备升级包
* 需要将所有要在升级时传给设备的软件版本文件都打成一个升级文件
* 软件包文件名称不支持包含中文字符
#### 制作设备升级版本包：
1。 新建文件夹命名为"DM"，在DM文件夹下创建`设备系统类型`文件夹，例如嵌入式设备通常采用"linux"，将厂商发布的软件包描述文件"UpgradeDesc.json"文件至于"linux"目录下，参见下图：
![image](https://user-images.githubusercontent.com/4919488/191538372-0ebcc889-09e7-4760-96f1-40bb47900534.png)
UpgradeDesc.json文件字段说明参见下表，文件编码格式为UTF-8无BOM。
<html>
<body>
<!--StartFragment-->

字段名称 | 字段描述 | 是否必填
-- | -- | --
specVersion | 描述文件版本号，固定值："1.0" | 是
fileName | 软件包文件名，例如：ExamplePackage_V1.0.xx | 是
version | 软件包版本号备注：升级协议类型为PCP的设备软件版本号长度不超过16个字节 | 是
deviceType | 设备类型 | 是
manufacturerName | 制造商名称 | 是
model | 产品型号 | 是
packageType | 软件包必须设置为："softwarePackage" | 是
protocolType | 设备接入协议类型，例如："CoAP" | 是
date | 出包时间，格式为："yyyy-MM-dd" | 否
description | 对软件包的自定义描述 | 否
supportSourceVersionList | List\支持用于升级此版本包的设备源版本列表。不配置该字段说明该版本可用于任意源版本进行升级（具体见下表） | 否
versionCheckCode | 设备厂商出包时用于版本包校验的校验码说明：该字段有配置的话，在平台通知设备做版本下载时会将该字段作为参数发送给设备，由设备侧自行进行版本校验。发送给设备时会转换成16进制，限制2字符或者4字符。 | 否
deviceShard | 终端下载软件包的每个分片的大小，单位为byte，如果不设置默认为500byte。大小为32~500之间。 | 否

<!--EndFragment-->
</body>
</html>