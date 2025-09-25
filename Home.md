# Air724UG 短信转发 & 来电通知 & 语音信箱

[原文](https://mizore.notion.site/Air724UG-227b5a41fa5f4be1bdd356275a31d277)

## 使用方法

### 1. 按`script/config.lua`文件的注释修改配置

- 通话录音对象存储配置方法
    
    推荐使用腾讯云 COS, 可在腾讯云助手微信小程序或 COSBrowser APP，查看录音文件、语音识别结果
<img width="785" height="737" alt="图片" src="https://github.com/user-attachments/assets/dbec3f7d-38ed-45d9-b3ac-0f0957ccc466" />

### 2. 安装 USB 驱动

    💡要求 Win7 及以上非企业板 WINDOWS 系统

  > Luat社区  
  > 上海合宙提供高品质4G Cat.1通信模块；Luat生态社区，千万物联网开发者的福音，使用Luat模块可以快速量产联网设备.  
  > <img src="https://doc.openluat.com/favicon.ico?table=block&id=35504a59-d0a4-454d-bb49-536f028b4e95&spaceId=836b8d7e-a074-4a77-8a90-763345b7e4c8&userId=&cache=v2" style="width: 16px; height: 16px; min-width: 16px; margin-inline-end: 6px;">https://doc.openluat.com/wiki/27?wiki_page_id=3036


### 3. 安装LuaTools

    💡建议新建一个 luatools 文件夹，将 exe 文件放入其中后，再打开 exe 文件  

  > LuaTools下载地址:  
  > luatos.com  
  > https://luatos.com/luatools/download/last  

### 4. LuaTools 新建项目

<img width="930" height="621" alt="图片" src="https://github.com/user-attachments/assets/f64ca174-b08e-4625-9a80-a7d277722c8d" />
<img width="1151" height="646" alt="图片" src="https://github.com/user-attachments/assets/e8f1f797-f0ca-4dda-b3e3-803f9bc8b8e3" />

### 5. 项目选择底层CORE固件

    💡底层 CORE 固件：https://github.com/nvksie/air724ug-forwarder/tree/main/core

<img width="1024" height="575" alt="图片" src="https://github.com/user-attachments/assets/843afa08-7b7e-4ecf-a803-c5f219c5c9de" />

### 6. 项目添加脚本

<img width="1024" height="579" alt="图片" src="https://github.com/user-attachments/assets/e906db7e-d0f2-4b3a-8846-e6f7650864e9" />

### 7. 烧录脚本

开发板彻底断电，LuaTools 勾选 `USB BOOT下载`，点击下载以后，按住开发板 BOOT 按钮，然后插上 USB，模块即可正常下载。

## 常见问题

- 消息内容没有本机号码
  
  [script/main.lua](https://github.com/nvksie/air724ug-forwarder/blob/main/script/main.lua) 文件中取消下面行注释，尝试手动写入到 SIM 卡, 写入成功后注释掉即可

  > -- 如果查询不到本机号码, 可以取消下面注释的代码, 尝试手动写入到 SIM 卡, 写入成功后注释掉即可  
  > -- sys.timerStart(ril.request, 5000, 'AT+CPBS="ON"')  
  > -- sys.timerStart(ril.request, 6000, 'AT+CPBW=1,"+8618888888888",145')  

- 无法连接到设备，LuaTools 无日志输出
  
  检查USB驱动是否已正确安装。如果问题仍然存在，尝试更换USB线或检查设备的USB接口是否正常。

- 开机一段时间后收不到短信 / 收到短信但请求发送失败

  [script/utils/util_ntp.lua](https://github.com/nvksie/air724ug-forwarder/blob/main/script/utils/util_ntp.lua)

  > -- 可以将该文件此处的 2 改为 0.5 试一下  
  > -- ntp.timeSync(2, function(time, result)  
  > ntp.timeSync(0.5, function(time, result)  

