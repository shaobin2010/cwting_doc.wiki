本协议规定设备和天翼物联网平台（AIoT)（以下简称“平台”）之间的`应用层升级协议（简称PCP协议）`，用于实现设备的升级
## 通讯方式
1、`PCP协议`运行在`应用层`，`底层`可以是`LWM2M`/`COAP`/`MQTT``或者其他非流式协议
2、由于`PCP协议`消息没有使用单独的端口号，并且不依赖于底层协议，为了和设备业务消息区分，`PCP协议`固定以`0XFFFE`作为`起始字节`。因此要求设备的业务消息的前两个字节不能是0XFFFE.
3、本协议消息采用`一问一答`模式，所有请求消息都有一个响应消息

## <html>
<body>
<!--StartFragment--><h2 id="数据类型" style="font-weight: bold; margin: 35px 0px 16px; padding: 10px 0px 0.3em; -webkit-tap-highlight-color: transparent; font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; table-layout: fixed; word-break: break-all; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-stretch: inherit; font-size: 1.75em; line-height: 1.25; border-bottom: 1px solid rgb(234, 236, 239); color: rgb(51, 51, 51); text-align: start; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; box-sizing: border-box; text-size-adjust: none; -webkit-font-smoothing: antialiased; orphans: 3; widows: 3; break-after: avoid; letter-spacing: 0.2px;">数据类型</h2>

数据类型 | 描述和要求 | 备注
-- | -- | --
BYTE | 无符号一字节整数 |
WORD | 无符号二字节整数 | 网络字节序
DWORD | 无符号四字节整数 | 网络字节序
BYTE[n] | n字节的十六进制数 |
STRING | 字符串 |

<!--EndFragment-->
</body>
</html>

数据类型 | 描述和要求 | 备注
-- | -- | --
BYTE | 无符号一字节整数 |
WORD | 无符号二字节整数 | 网络字节序
DWORD | 无符号四字节整数 | 网络字节序
BYTE[n] | n字节的十六进制数 |
STRING | 字符串 |