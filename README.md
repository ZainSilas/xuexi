# POS 产品学习站

一个单文件网页，用于学习四类 POS 设备的**图片 / 型号 / 英文描述 / 系列**对应关系。

数据来源：《英文彩页2026年8月.pdf》（A3 彩页，单页），内容为原样提取，未做改写。

## 内容

| 系列 | 数量 | 机型 |
| --- | --- | --- |
| SCO/KIOSKS（自助收银/自助终端） | 6 | Selfpos10、Selfpos60、Selfpos70、Selfpos80、Selfpos200、CB100/CB200 |
| HOSPITALITY（餐饮与酒店） | 2 | ACS-S22、AIPOS300-H |
| SCALE POS（称重收银秤） | 8 | ACS-S100、ACS-S300、ACS-S60A、ACS-S60C、ACS-S60D、ACS-S60E、ACS-S20、ACS-S10H |
| EPOS（商用 POS 终端） | 10 | Anypos100、Anypos500、Anypos600、NPOS60、NPOS70、Anypos10、Anypos300、Anypos80 ×2、AnyBOX100 & 150 |

> 原彩页中 EPOS 系列有两款设备同名 `Anypos80`（图片与描述不同），此处按原样保留，以图片和描述区分。

## 功能

- **资料库**：按系列筛选、关键词搜索；点击卡片查看大图、型号、描述与系列
- **练习**：6 种模式 —— 看图选型号、看型号选图片、看描述选型号、填写型号、描述填空、判断系列
- **进度**：各系列掌握度、正确率、错题复习清单
- **原版彩页对照**：可查看整页原始彩页

## 使用

直接打开 `index.html` 即可，无需服务器、无需联网。
练习进度保存在浏览器本地（localStorage），换设备不会同步。

## 手机

已适配手机（320～430 px 宽度验证通过）：窄屏自动双列卡片、练习单列大按钮、
作答后自动把正确答案与产品信息滚入视野。建议用 Safari / Chrome / 夸克打开，
微信内嵌浏览器可能拦截本地文件，需点右上角「在浏览器打开」。

## 部署

任何静态托管都可以（GitHub Pages / Netlify / Cloudflare Pages / Vercel）。
文件名需为 `index.html`。