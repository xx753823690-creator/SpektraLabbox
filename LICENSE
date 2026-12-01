# SpektraLabbox

**Windows 上的胶片与相纸模拟工具。照片进，照片出，中间是一整套测量出来的感光数据——不是滤镜预设。**

![版本](https://img.shields.io/badge/version-3.8.0--beta.3-blue)
![平台](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-lightgrey)
![授权](https://img.shields.io/badge/licence-GPL--3.0%20%2B%20CC%20BY--SA%204.0-green)

[下载最新版](https://github.com/xx753823690-creator/SpektraLabbox/releases/latest) · [更新通告](https://github.com/xx753823690-creator/SpektraLabbox/releases)

---

## 它是什么

一块可以铺开相纸的台面。你把照片放进去，选一支胶片、一种相纸，软件按真实的光学与化学过程把它「冲洗」出来——负片成像、印到相纸上、显影、定影。出来的是一张有片基边字、有齿孔、有真实毫米尺寸的印片。

![灯箱](docs/shots/01-lightbox-on.jpg)

---

## 亮点

### 一、28 支胶片、7 种相纸、2 种电影印片，全都是测量数据

| 类别 | 数量 | 举例 |
|---|---|---|
| 彩色负片 | 22 支 | Kodak Portra 160 / 400 / 800（含 +1 / +2 推冲）、Gold 200、Ektar 100、Ultramax 400、ProImage 100、Verita 200D、Vision3 250D / 500T … Fujifilm C200、Pro 400H、X-Tra 400 |
| 反转片 | 4 支 | Fujifilm Velvia 100、Provia 100F；Kodak Ektachrome 100、Kodachrome 64 |
| 其他 | 2 支 | CineStill 50D、800T（去除了抗光晕层，红晕是算出来的） |
| 相纸 | 7 种 | Kodak Endura Premier / Portra Endura / Supra Endura / Ultra Endura / Ektacolor Edge；Fujifilm Crystal Archive II；Ilford Multigrade IV RC |
| 电影印片 | 2 种 | Kodak Vision 2383、Vision Premier 2393 |

每支胶片、每种相纸背后是一整套**测量数据**：感光特性曲线、光谱响应、抗光晕层强度、染料密度。所以换一支胶片不是换一个 LUT——高光滚落、肤色、暗部染色关系都会跟着变。

### 二、显影是两段真实运算，不是套一个预设

光线穿过负片，再打到相纸上。**换相纸，同一张负片的颜色关系会变**——因为它真的重新印了一遍，而不是在成品上再叠一层色。

![冲洗](docs/shots/06-develop.jpg)

### 三、灯箱是透光运算，不是把照片调亮

台面上的印片是**被灯从背后照亮的相纸**，不是一张贴在屏幕上的图。所以：

- 两片相纸**叠在一起**时，重叠区按**透射率**计算——上片的暗部会压住下片，下片的亮部会透上来；
- **关灯**之后画面真的暗下去，只剩环境光下的相纸表面。

![叠片](docs/shots/02-lightbox-stack.jpg)

![关灯](docs/shots/03-lightbox-off.jpg)

### 四、台面是真实毫米，不是屏幕像素

布局单位是**纸面毫米**（`96 / 25.4` CSS px per mm），台面上有 A4 / A5 / A6 的纸张，左下角有 1:1 的 10 mm 标尺。放大到 400% 看到的是相纸的纹理，不是图片的插值。

### 五、导出自带尺寸数据，灯箱按真实胶片比例映射

导出的 JPG 里带着**画格的物理尺寸**（135 的 35.969 mm、6×6 的 56 mm、XPan 的 65 mm …）。放进灯箱时，程序按这个毫米数把印片还原成真实大小——所以 135 和 6×6 摆在同一张台面上，大小比例是对的，不是「差不多」。

### 六、整卷连片：一条胶片一起出

一次导出可以出**一整条连片**，多格连续画面带着真实的片基边字（`KODAK PORTRA 400 24`、`EASTMAN 5203`）和齿孔。半格、XPan 宽幅同样按真实画格切。

![整卷连片在灯箱上](docs/shots/01-lightbox-on.jpg)

### 七、图库：筛选、评级、目录，照片不乱

目录树 + 网格 + 胶片条三处联动，星级、颜色标签、搜索、排序、废纸篓一应俱全。照片**只登记引用，不搬家**——你的文件夹原来在哪就还在哪。

![图库](docs/shots/05-library.jpg)

### 八、编辑：白平衡、曝光八项、曲线，全部非破坏

调整只存参数。原始文件一个字节都不改，随时回到「原图」对比。

![编辑](docs/shots/09-edit-curve.jpg)

### 九、放大镜：真的凑近看颗粒

按住空格进入专注模式，镜片下是**按原图重新解出来的像素**，不是把缩略图放大。

![放大镜](docs/shots/04-loupe.jpg)

### 十、显影视频导出（1–5 秒，HEVC）

把「从空白相纸到成片」的过程录成视频——就是下面这段：

![显影过程](docs/develop.webp)

### 十一、照片不离开这台电脑

冲洗、导出、灯箱全部在本地算。程序唯一联网的动作是**授权检查**（开机后 8 秒读一次公开页面 / 30 天租约校验），不上传照片、不上传文件名、不上传设备信息。

### 十二、RAW 与 HEIF 直接进来

LibRaw、libheif、libde265 都在安装包里。DNG / ARW / CR2 / NEF / RAF / ORF / PEF / RWL / SRW / MRW / HEIC / HEIF 直接可开，不用先转格式。

---

## 免费，还是付费

| | 图库 | 冲洗 | 编辑 | 静态导出 | 灯箱 | 显影视频导出 |
|---|---|---|---|---|---|---|
| 免费 | ✅ | ✅ | ✅ | ✅ | 🔒 | 🔒 |
| 高级版 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

**灯箱与显影视频导出**需要解锁：可以先**免费试用 3 天**（同一台设备限一次），满意再买。价格与购买方式见程序内的「灯箱 → 解锁」页。

---

## 下载与安装

从 [Releases](https://github.com/xx753823690-creator/SpektraLabbox/releases/latest) 下载，两个包内容一样，选一个即可：

| 文件 | 大小 | 说明 |
|---|---|---|
| `SpektraLab-win-x64-setup-3.8.0-beta.3.exe` | 14,770,321 B | **安装版**（推荐）。装到当前用户目录，带开始菜单与卸载 |
| `SpektraLab-win-x64-portable-3.8.0-beta.3.zip` | 17,399,642 B | **免安装版**。解压即用，不写注册表 |

SHA-256：

```
setup     C28821DD9A4F1771929BDD1BFAEEB31FF7F352CAFCFA6001845E7B261F91B977
portable  E44DCFADC3A72F6DAB568D979200AA1703E9BE85E7B2E7FBBAECC9EE921C1512
```

**系统要求**：Windows 10 1809 或更高 / Windows 11，64 位；需要 **WebView2 运行时**（Win11 自带，Win10 一般已有，缺失时安装包会提示）；显卡需支持 **Vulkan**（近十年的独显与核显基本都支持）。

**首次运行会被 SmartScreen 拦一下**：本版本尚未购买代码签名证书，Windows 会显示「Windows 已保护你的电脑」。点「更多信息」→「仍要运行」即可。校验上面的 SHA-256 可以确认文件没被动过。

---

## 常见问题

**杀毒软件报毒？**
未签名的自解压安装包偶尔会被启发式误报。校验 SHA-256；仍不放心可先用免安装版。

**照片会被复制到别的地方吗？**
不会。导入只是把文件夹登记进目录，原文件不动。缩略图缓存在系统临时目录，可随时清空。

**卸载会删我的照片吗？**
不会。卸载只删程序，不碰你的照片、也不删导出的成片。

**断网能用吗？**
免费部分完全离线可用。灯箱需要一次在线授权，之后**30 天内**可离线使用；超过 30 天未联网只锁灯箱，其余功能照常。

**换电脑怎么办？**
一个授权可绑定 2 台设备。旧设备在「设置 → 授权」里点「解绑」即可释放名额。

**为什么更新检查偶尔慢半拍？**
检查读的是 GitHub 的公开发布页，那里有 3–4 分钟的 CDN 缓存。刚发版时客户端最多晚几分钟看到，属正常。

---

## 授权与源码

- **SpektraLab 本体**：GNU General Public License v3.0 或更新版本（[LICENSE](LICENSE)）——自由软件，可自由使用、研究、修改、再分发。
- **胶片与相纸特性数据**：CC BY-SA 4.0，来自 Andrea Volpato 的 [spektrafilm](https://github.com/andreavolpato/spektrafilm) 项目，署名与授权全文见 [docs/Profiles-CC-BY-SA-4.0.txt](docs/Profiles-CC-BY-SA-4.0.txt)。
- **源码**：**本程序全部源码（含灯箱模块）可向作者索取**：`753823690@qq.com`。此要约自发布之日起三年内有效。索取时请说明用途，作者会提供对应版本的完整源码。

> 为什么要索取而不是直接放仓库？这个仓库只用来发布安装包与版本更新；源码在私有工作区维护，对外按 GPL 的书面要约提供。

---

## 致谢

- 基于 **Hanze Qiu** 的 SpektraLab
- 胶片与相纸特性数据来自 **Andrea Volpato** 的 [spektrafilm](https://github.com/andreavolpato/spektrafilm)（CC BY-SA 4.0）
- 图像解码：[LibRaw](https://www.libraw.org/)、[libheif](https://github.com/strukturag/libheif)、[libde265](https://github.com/strukturag/libde265)、[stb](https://github.com/nothings/stb)
- 计算与呈现：[Vulkan](https://www.vulkan.org/)、[volk](https://github.com/zeux/volk)、[Tauri](https://tauri.app/)

---

## 联系

问题、建议、购买与源码索取：**753823690@qq.com**

Windows 版由 QA 构建 · © 2026 QA