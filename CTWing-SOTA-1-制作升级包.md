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
1. 新建文件夹命名为"DM"，在DM文件夹下创建`平台类型类型`文件夹，例如嵌入式设备通常采用"linux"，将厂商发布的软件包描述文件"UpgradeDesc.json"文件至于"linux"目录下，参见下图：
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

<html>
<body>
<!--StartFragment--><p style="margin: 0px 0px 0.85em; padding: 0px; -webkit-tap-highlight-color: transparent; font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; table-layout: fixed; word-break: break-all; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-weight: 400; font-stretch: inherit; font-size: 14px; line-height: 1.8; color: rgb(51, 51, 51); text-align: start; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; box-sizing: border-box; text-size-adjust: none; -webkit-font-smoothing: antialiased; orphans: 3; widows: 3; letter-spacing: 0.2px;">SupportSourceVersion的字段说明</p>

字段名 | 字段描述 | 是否必填
-- | -- | --
swVersion | 支持用于升级此版本包的设备源软件版本号。支持通配符配置，*代表匹配任意0~n个字符，?代表匹配单个任意字符 | 是

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

2. 在与"DM"同级目录下创建`平台类型`文件夹，例如"linux"，该文件夹名称必须同步骤1中的平台类型文件夹一致，将厂商软件包至于该目录，参见下图
![image](https://user-images.githubusercontent.com/4919488/191539139-4fa3d524-1a41-45c1-b681-12c5c1232c32.png)

UpgradeDesc.json文件模板如下：
```
{
"specVersion": "1.0",
"fileName": "ExamplePackage_V1.0.xx",
"packageType": "softwarePackage",
"version": "V1.0",
"deviceType": "BikeLock",
"manufacturerName": "ofo",
"model": "twx2",
"protocolType":"CoAP",
"description":"Test software package",
"versionCheckCode":"e4",
"deviceShard":"128",
"date":"2017-08-11"
}

```
3. 选中`DM`和`linux`文件夹，使用winRAR等压缩工具打包成`ZIP格式`的压缩包`package.zip`（注意package.zip下不能包含package这层目录，如图8-1-3所示。不能压缩成其他格式例如rar然后在手动修改文件类型为zip）
![image](https://user-images.githubusercontent.com/4919488/191540022-a29a0a48-f0c7-400b-b63d-d40ab3122224.png)

4. 选中`package.zip`，`再次`使用7-ZIP等压缩工具`打包成ZIP格式`的压缩包`package.zip`（注意，这里是将package.zip再次压缩打包，形成双层zip文件包）
![image](https://user-images.githubusercontent.com/4919488/191540055-b72491ac-2c88-492c-90a7-92ac3781b3c4.png)
![image](https://user-images.githubusercontent.com/4919488/191540090-f7ab028e-d5c9-4b5f-ab5f-df6e2c9e84ea.png)

