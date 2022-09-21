本协议规定设备和天翼物联网平台（AIoT之间的应用层升级协议（简称PCP协议），用于实现设备的升级。

## 软件升级操作步骤如下：

### 第一步，登录天翼物联网平台（AIoT）的控制台>远程升级管理。

选择`SOTA升级` -> `升级包管理` -> `创建升级包`，将升级包信息上传至云端。

**需保证升级包大小2M以内**。
`升级包版本名称`和`升级包版本号`需要按格式填写:
![image](https://user-images.githubusercontent.com/4919488/191541147-defc0c07-127a-4655-a6ad-896d27d92339.png)

### 第二步，选择`SOTA升级` -> `创建任务`，开始创建升级任务
![image](https://user-images.githubusercontent.com/4919488/191541309-4da615d2-3f91-48f1-95ff-7a1bf8ebed78.png)

### 第三步，选择`SOTA升级` -> `升级设备管理`，开始加入待升级设备。
![image](https://user-images.githubusercontent.com/4919488/191541450-28e4f703-7037-4055-8f23-e80edded9b78.png)

### 第四步，确认已选择设备。
![image](https://user-images.githubusercontent.com/4919488/191541542-e4c974d0-f1b2-4ded-b909-b9f07cb8e8af.png)

### 第五步, 选择`SOTA升级` -> `开始启动`，开始启动升级任务。
![image](https://user-images.githubusercontent.com/4919488/191541668-e57c386c-c1b7-4af0-b1fe-da0bc70f5de8.png)

### 第六步：选择`FOTA升级` -> `查看设备升级详情`，可以查看设备升级的状态和结果
![image](https://user-images.githubusercontent.com/4919488/191541920-6cddd00b-f4e3-4431-814e-be527ebd5ba3.png)
任务状态说明：
![image](https://user-images.githubusercontent.com/4919488/191542003-4a8f2b36-4020-4389-ab18-4670b10ef291.png)

* `未执行`：任务未启动
* `执行中`：正在升级，存在未完成的任务
* `已完毕`：全部升级任务都达到终止状态，升级完成或升级失败




