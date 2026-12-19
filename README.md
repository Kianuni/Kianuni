<div align="center">

# Hi, I'm Kianuni 👋

**Native Swift tools for iOS, iPadOS & macOS**  
System Customization · Offline Pinyin Keyboard · Anti-AI Screenshot Redaction · Apple Intelligence Routing & Diagnostics · Sideload Security · Hardware Privacy

专注 **iOS / iPadOS / macOS 原生 Swift 工具** —— 覆盖系统配置、纯离线物理零联网输入法、防大模型还原脱敏截图、Apple 智能零 MitM 分流与排障、锁屏美学、侧载安全审计与硬件级离线隐私。

<p>
  <a href="https://trendshift.io/repositories/347713" target="_blank">
    <img src="https://trendshift.io/api/badge/trendshift/repositories/347713/weekly?language=Swift" alt="Trendshift #2 Swift Repository Of The Week" width="230" height="51">
  </a>
</p>

</div>

---

### ⭐ Featured Spotlight / 重点推荐：`Lokey`

> **Lokey** —— **1:1 原生手感、物理级零联网**的 iOS 中文输入法。  
> 覆盖 26 键全拼（含常用词组一笔滑行）、原生双行九宫格 9 键（支持整句多音节连续选拼音与标点连击轮换）与小鹤/自然码/微软/搜狗双拼，换键盘零适应成本；支持手选 1 次即记住个人词与 10 秒退格自动防误记、鼠须管 `custom_phrase` 本地双向同步，只读 `mmap` 挂载 55.4 万词白霜 + 万象离线语法增强包久用轻快不闪退，Mach-O 二进制与沙盒权限均不含任何网络符号。
>
> *Native iOS 26 feel meets auditable air-gapped privacy. Zero-learning-curve 26-key Full Pinyin (with single-stroke phrase swipe), native 2-row 9-Key T9 (chained syllable locking & rapid punctuation cycling) & Xiaohe/Ziranma/Microsoft/Sogou Shuangpin keyboard powered on-device by Inkstone—1-tap personal lexicon memory, zero-copy 554k grammar-enhanced `.lokeypack` `mmap` mounting + browser Pack Studio, and zero networking symbols verified across Mach-O binaries and sandbox entitlements.*
>
> 🌐 **[产品官网 (Showcase)](https://lokeyink.com/)** · 🍎 **[App Store 下载](https://apps.apple.com/app/lokey/id6837653938)** · 🔒 **[零联网审计仓 (Lokey-Audit)](https://github.com/Kianuni/Lokey-Audit)** · 📦 **[55.4 万词白霜语法包 (lokey-frost-pack)](https://github.com/Kianuni/lokey-frost-pack)** · 🧩 **[词库合包工坊 (Pack Studio)](https://studio.lokeyink.com/)**

---

### 🧰 Apple Ecosystem Toolkit / 开源项目矩阵

> 所有主力项目均坚持 **原生 Swift · 零第三方追踪 · 中英双语 · 安全边界优先**。

| Project | Category / 定位 | What It Does / 核心能力 | Stats |
| :--- | :--- | :--- | :---: |
| **[Erosion-CN](https://github.com/Kianuni/Erosion-CN)** | 系统配置 · `MobileGestalt` | Bootloop-safe iOS/iPadOS MobileGestalt toolbox with in-place writes, runtime slot resolution & dual SHA-256 backups.<br>防白苹果安全加固版系统配置工具箱（原位写入、零硬编码偏移、双重原厂备份）。 | ![Stars](https://img.shields.io/github/stars/Kianuni/Erosion-CN?style=flat-square&color=F59E0B&label=) |
| **[Lokey](https://lokeyink.com/)** | 纯离线 · 零联网输入法 | 1:1 native iOS 26 feel across 26-key Full Pinyin (phrase swipe), 2-row 9-Key T9 & Xiaohe/Ziranma/Microsoft/Sogou Shuangpin with offline grammar-enhanced `.lokeypack` & browser [Pack Studio](https://studio.lokeyink.com/), zero networking symbols ([App Store](https://apps.apple.com/app/lokey/id6837653938) · [`Lokey-Audit`](https://github.com/Kianuni/Lokey-Audit) · [`lokey-frost-pack`](https://github.com/Kianuni/lokey-frost-pack)).<br>1:1 原生手感，支持全拼词组滑行、原生双行九宫格与小鹤/自然码/微软/搜狗双拼，1 次选词即记并支持只读 `mmap` 挂载 55.4 万词白霜 + 万象离线语法包，二进制级物理零联网。 | ![Audit Stars](https://img.shields.io/github/stars/Kianuni/Lokey-Audit?style=flat-square&color=F59E0B&label=) |
| **[Lovox](https://lovoxapp.com/)** | 纯端侧 · 离线语音整理 | Standalone iPhone on-device offline voice dictation & intelligent cleanup powered by a dedicated 686 MB 0.6B local model (96.8% complex dictation accuracy), with Action Button & Back Tap Dynamic Island fast dictation ([Website](https://lovoxapp.com/) · [App Store](https://apps.apple.com/app/id6846698382)).<br>iPhone 独立纯端侧离线语音输入与智能文字整理，搭载专为口述重新训练的 686 MB 0.6B 端侧小模型（复杂口述准确率 96.8%），支持操作按钮与轻敲背面免跳转速记，零云端上传。 | ![iOS](https://img.shields.io/badge/iPhone-On--Device-4654E8?style=flat-square) |
| **[AppleFlow](https://github.com/Kianuni/AppleFlow)** | 网络分流 · Apple 智能 | Zero-MitM routing rulesets & local config doctor for Apple Intelligence, PCC Photos Clean Up & Chinese Siri ([Web Workbench](https://kianuni.github.io/AppleFlow/)).<br>零 MitM 的 Apple 智能 / 相册消除 / 中文 Siri 极简分流与在线体检台。 | ![Stars](https://img.shields.io/github/stars/Kianuni/AppleFlow?style=flat-square&color=F59E0B&label=) |
| **[AppleLens](https://github.com/Kianuni/AppleLens)** | macOS 观测 · 真机排障 | Zero-MitM, read-only macOS MenuBar & Workbench for USB iPhone logs, routing probes & PCC transparency reports.<br>纯只读 macOS 菜单栏与工作台，一键排查 Apple 智能与 Siri 真机日志。 | ![Stars](https://img.shields.io/github/stars/Kianuni/AppleLens?style=flat-square&color=F59E0B&label=) |
| **[Cutlo](https://github.com/Kianuni/Cutlo)** | macOS 截图 · 防 AI 脱敏 | Minimal (`476 KB` DMG / `< 1 MB` app), zero-network sandboxed macOS screenshot tool with on-device sensitive-text auto-redaction & physical zero-information (`I=0`) CSPRNG anti-AI mosaic.<br>极简（`476 KB` 安装包）物理零联网 macOS 截图工具，支持端侧离线识别中英敏感信息与内部像素物理清零防大模型还原打码。 | ![Stars](https://img.shields.io/github/stars/Kianuni/Cutlo?style=flat-square&color=F59E0B&label=) |
| **[Camlo](https://github.com/Kianuni/Camlo)** | 锁屏美学 · 动态壁纸 | 1-tap dynamic, slide-to-unlock morph & 3D depth Lock Screen wallpapers with 76 curated themes (iOS & iPhone Duo).<br>免电脑一键直写上滑变身、裸眼 3D 与动态锁屏，内置 76 套大师壁纸图鉴。 | ![Stars](https://img.shields.io/github/stars/Kianuni/Camlo?style=flat-square&color=F59E0B&label=) |
| **[WQGuard](https://github.com/Kianuni/WQGuard)** | 侧载安全 · CVE 防护 | 100% read-only Swift IPA static Mach-O/CSBlob auditor, sandbox escape detector & 5-client Brotli CVE shields.<br>零依赖只读侧载 IPA 验毒审计引擎 + 五大代理端防 `CVE-2026-111497` 护盾。 | ![Stars](https://img.shields.io/github/stars/Kianuni/WQGuard?style=flat-square&color=F59E0B&label=) |
| **[Enkard](https://github.com/Kianuni/Enkard)** | 离线隐私 · 安全芯片 | Pure offline, zero-network iPhone financial card vault hardware-bound to Apple Secure Enclave.<br>零联网代码、零云端同步、绑定 Apple Secure Enclave 安全芯片的私人卡包。 | ![Stars](https://img.shields.io/github/stars/Kianuni/Enkard?style=flat-square&color=F59E0B&label=) |

---

### 🔗 Recommended Workflows / 推荐搭配使用

- **国行 / 外版满血 Apple 智能三件套**：`Erosion-CN`（底层配置） → `AppleFlow`（零 MitM 分流与体检） → `AppleLens`（macOS 真机日志诊断）
- **纯端侧日常输入与隐私套件**：**[Lokey](https://lokeyink.com/)**（1:1 原生手感 · 全拼一笔滑行 / 原生双行九宫格 / 四大双拼物理零联网输入法） + **[Lovox](https://lovoxapp.com/)**（iPhone 独立纯端侧离线语音输入与文字整理） + **[lokey-frost-pack](https://github.com/Kianuni/lokey-frost-pack)**（55.4 万词白霜 + 万象离线语法 `.lokeypack` 与[词库合包工坊](https://studio.lokeyink.com/)） + **[Cutlo](https://github.com/Kianuni/Cutlo)**（macOS 物理零联网防 AI 还原截图与敏感信息自动脱敏） + **[Enkard](https://github.com/Kianuni/Enkard)**（Secure Enclave 离线卡包）
- **安全侧载与日常进阶**：安装第三方 `.ipa` 前先用 `WQGuard` 静态验毒 → 搭配 `Camlo` 定制动态锁屏 → 用 `Erosion-CN` APFS 暂存舱安全换签

---

### 🛡️ Engineering Principles / 工程原则

- **Pure Native Swift**：优先采用原生 Darwin / POSIX / SwiftUI，尽量零第三方 SDK 依赖。
- **Safety First**：涉及底层读写的工具坚持原位校验、只读隔离（`O_RDONLY | O_NOFOLLOW`）与完整回滚机制。
- **Bilingual by Default**：全系列主力项目均原生支持简体中文与英文。
