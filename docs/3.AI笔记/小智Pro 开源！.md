
前文，分享了【小智Pro】系列文章：

[小智Pro：智能闹钟提醒 + 云端同步，端云协同方案](https://zhuanlan.zhihu.com/p/1970446275288741797)

[小智Pro：在线点歌+歌词同步，支持打断和搜索，端云协同方案](https://zhuanlan.zhihu.com/p/1971130142131730137)

[小智Pro：给小智装上"知识外挂"，从此告别一问三不知](https://zhuanlan.zhihu.com/p/1972219653188194715)

[小智Pro：接入长期记忆，一个更懂你、有灵魂的小智](https://zhuanlan.zhihu.com/p/2005558960216905176)

[小智Pro：给小智装上眼睛，无需摄像头，MCP实现](https://zhuanlan.zhihu.com/p/2005928047673623428)

[小智 × OpenClaw：语音指挥你的 AI 军团，无需公网 IP](https://zhuanlan.zhihu.com/p/2047948271344264122)

[小智 × Hermes：你的 AI 管家，越用越聪明](https://zhuanlan.zhihu.com/p/2049035350635499844)

[小智 × HomeAssistant：让全屋智能听懂人话，专治各种不想动](https://zhuanlan.zhihu.com/p/2052666697870529097)

[远程控制+文字唤醒，小智Pro开放API调用，释放小智无限潜力](https://zhuanlan.zhihu.com/p/1988530667840111026)

设备端实现，现已全量开源

https://github.com/hougeai/xiaozhiPro/tree/dev

基于小智官方最新固件 v2.5.3，适配官方仓库收录的所有开发板型号。

控制台也搬了新家，请戳👇：

> 新地址：https://xzp.qlcloud.top/
> 旧地址：https://mkwyqeoebedx.sealosbja.site/ 即将下线，记得更新书签

![图片](https://i-blog.csdnimg.cn/img_convert/07c7f0785793635855c08bec46b809e3.jpeg)

## 1. 开源了什么

`小智Pro` 的思路一直没变，给小智 AI 接 MCP，让它长出三头六臂。

有部分能力走平台接入点，另一部分必须动设备端。

- **闹钟提醒** 倒计时提醒、每日循环提醒，云端同步
- **音乐播放** 搜索、歌单、歌词同步，支持打断
- **知识库RAG** 推理知识库（树索引），Agent 沿文档树检索
- **长期记忆** 调用用户专属记忆库作为对话上下文
- **视觉理解** 无需设备摄像头，浏览器摄像头当设备的实时眼睛
- **OpenClaw控制** 语音指挥你的 AI 军团
- **Hermes控制** 平台打通与 Hermes 的双向通信
- **智能家居HA控制** 语音指挥全屋智能设备
- **远程控制API** 设备唤醒、重启等远程操作

每一个 MCP tool 怎么注册、参数怎么定义、和服务端怎么交互，源码里都能看到。

之前几篇文章拆过原理的，代码全部对应得上。

看文章是懂个思路，看代码是能直接抄。

## 2. 两种玩法

### 2.1 不想编译，固件直接烧

固件免费，烧录即用，三步走。

1. 下载自己开发板对应的固件包，烧录进设备（.bin 文件）
- 小智Pro固件下载：https://github.com/hougeai/xiaozhiPro/releases
- 烧录参考：https://ccnphfhqs21z.feishu.cn/wiki/Zpz4wXBtdimBrLk25WdcXzxcnNS
2. 确保已在【小智AI】控制台绑定设备：https://xiaozhi.me/
3. 注册登录【小智Pro】控制台绑定设备：https://xzp.qlcloud.top/

### 2.2 想折腾，自己编译

列表里没有你的板子，或者想改点自己的东西，拉 [dev 分支] 源码自行编译。

编译和烧录的流程之前写过教程，照着走就行：

[3步！小智AI 极速编译+固件刷写教程](https://zhuanlan.zhihu.com/p/1930903105127581276)

## 3. 源码能抄到什么

想给自己的开发板加功能，最快的路径是抄一个现成的 MCP tool。

比如你想让小智报天气、控台灯、查快递，打开源码，找一个结构最接近的 tool，改掉参数定义和处理逻辑，注册一下就能跑。

异步响应、和服务端的交互协议、断线重连这些脏活，工程里都处理好了，你只管写自己的业务。

## 4. 顺带说一句

`小智Pro` 控制台搬家了。

旧域名 https://mkwyqeoebedx.sealosbja.site/ 即将下线

注册登录请移步 https://xzp.qlcloud.top/

账号与数据无缝迁移，原账号直接登录。

## 写在最后

本文分享了`小智Pro 设备端代码全量开源`：固件烧录即用，源码全部开放。

之前系列文章里拆过的实现，都能在仓库里找到对应代码。

- 仓库地址：https://github.com/hougeai/xiaozhiPro
- 固件下载：https://github.com/hougeai/xiaozhiPro/releases
- 官方文档：https://xzp.qlcloud.top/docs/

![图片](https://i-blog.csdnimg.cn/img_convert/08cbe7af59e7b0b97401742fcd15ff44.jpeg)

有任何问题，欢迎进群交流。

