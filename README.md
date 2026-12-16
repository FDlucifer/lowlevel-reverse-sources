<a id="top"></a>

<div align="center">

# Low-Level & Reverse Engineering Sources

**底层系统 · 内核攻防 · 逆向工程 · 虚拟化 · 硬件安全 · 恶意软件分析 电子书与论文资料库**

![Resources](https://img.shields.io/badge/Resources-234-2563eb?style=flat-square) ![Ebooks](https://img.shields.io/badge/Ebooks-76-059669?style=flat-square) ![Papers](https://img.shields.io/badge/Papers_%26_Notes-158-7c3aed?style=flat-square) ![Total Size](https://img.shields.io/badge/Total_Size-3.28_GiB-0f172a?style=flat-square) ![Git LFS](https://img.shields.io/badge/Git_LFS_%28%E2%89%A550MB%29-21_files-ea580c?style=flat-square)

[分类速览](#catalog) · [电子书 Ebooks](#ebooks) · [论文与技术报告 Papers](#papers) · [阅读与检索指南](#guide)

</div>

---

## 仓库概览

本仓库收录个人整理的系统底层与安全研究资料，共 **234 份**（合计 **3.28 GiB**），分为 **[电子书与架构规范 (`ebooks/`)](ebooks/README.md)**（76 份，3.05 GiB）与 **[学术论文、会议 Slides 与技术笔记 (`papers/`)](papers/README.md)**（158 份，237.8 MB）两大板块，覆盖 32 个细分专题。

```text
lowlevel-reverse-sources/
├── README.md                 # 全库总览、分类导航矩阵与完整可检索目录
├── ebooks/                   # 76 份电子书与架构规范（含 ebooks/README.md 分索引）
│   ├── android/              # 系统与内核 / 安全与逆向 / 应用开发
│   ├── linux-systems/        # BPF、内核调试、内存管理、网络栈、SELinux
│   ├── windows-security/     # EDR 对抗、Rootkit/Bootkit、认证与杀软对抗
│   ├── apple-macos-ios/      # Apple 平台安全、XNU 内核、Mac 恶意软件
│   ├── binary-vuln-research/ # 二进制插桩、调试器、glibc 堆与内核利用
│   ├── software-protection/  # 混淆、代码虚拟化与自动化反分析
│   ├── malware-offense-defense/
│   ├── virtualization/       # QEMU/KVM、crosvm、虚拟化架构
│   ├── hardware-fpga/        # FPGA、PCIe、MCU 利用、ARM GIC/SMMU 规范
│   ├── compilers-interpreters/
│   ├── network-crypto/       # TLS/PKI、密码学、零知识证明
│   └── culture-misc/ & novel/
└── papers/                   # 158 份论文、Slides、白皮书、专利与笔记（含 papers/README.md）
    ├── linux-kernel-exploit/ # 27 份 · 堆喷/Cross-Cache/KFENCE/MTE/AI Agent
    ├── network-censorship-fingerprint/ # 23 份 · GFW/QUIC/TLS/浏览器指纹/Bot
    ├── memory-safety-allocator/        # 20 份 · UAF/Heap Feng Shui/Slab
    ├── windows-edr-malware/  # 17 份 · EDR 遥测/PTE 内存取证/BYOVD/API Hook
    ├── windows-kernel-exploit/         # 16 份 · Pool/Heap/WNF/SMEP/0day
    ├── virtualization/       # 16 份 · KVM/ARM、Cells、pKVM/SMMUv3、notes
    ├── android-mobile-security/        # 14 份 · 驱动与系统服务 Fuzz/沙箱逃逸
    ├── software-obfuscation/ # 10 份 · 虚拟化去混淆、JS 保护与专利
    └── smart-contract-zk/ · javascript-web-security/ · hardware-iommu-pcie/ · ...
```

<a id="guide"></a>
## 阅读与检索指南

- **页内秒搜（推荐）**：直接在本页按 `Ctrl + F`（macOS `Cmd + F`），输入中英文书名、作者或技术关键词（如 `SMMU`、`Cross-Cache`、`BYOVD`、`ptmalloc`、`pKVM`、`GFW`、`EDR`、`Obfuscation`）即可定位并点击直达原文件。
- **GitHub 文件模糊跳转**：在仓库任意页面按下键盘 **`t`** 键即可按路径模糊检索文件。
- **在线预览与 Git LFS 说明**：全部 **158 份论文/笔记** 与 **55 份 `< 50 MiB` 电子书**（合计 1.15 GiB）均使用普通 Git 存储，点击 PDF 链接可在 GitHub 网页直接预览；表格中标注 `` `LFS` `` 的 **21 份 `>= 50 MiB` 大体积书籍**（合计 2.13 GiB）由 Git LFS 托管，网页点击后可下载原文件。
- **本地轻量化克隆（按需下载大书，节省带宽）**：

```bash
# 1) 仅拉取全部论文、笔记与 <50MB 书籍（跳过 2.13 GiB 的 LFS 大体积电子书）
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/FDlucifer/lowlevel-reverse-sources.git
cd lowlevel-reverse-sources

# 2) 需要某专题下的 LFS 大书时按目录按需拉取
git lfs pull --include="ebooks/linux-systems/*"
git lfs pull --include="ebooks/software-protection/*"
```

<a id="catalog"></a>
## 分类速览

### 电子书板块（16 个专题 · 76 份）

| 专题分类 | 目录 | 数量 | 体积 | 核心关键词 |
| :--- | :--- | :---: | ---: | :--- |
| [Android · 系统与内核](#ebook-android-internals) | [`ebooks/android/system-internals`](ebooks/android/system-internals) | 10 | 897.2 MB | AOSP、HAL、内核设计、驱动移植、ART/Dalvik 虚拟机 |
| [Android · 安全与逆向](#ebook-android-security) | [`ebooks/android/security-reverse`](ebooks/android/security-reverse) | 5 | 166.9 MB | 逆向反编译、恶意软件分析、用户态/内核态 Fuzzing |
| [Android · 应用开发](#ebook-android-dev) | [`ebooks/android/app-development`](ebooks/android/app-development) | 6 | 446.8 MB | 应用实战、进阶编程、IOIO 硬件外设 |
| [Linux 系统与内核](#ebook-linux-systems) | [`ebooks/linux-systems`](ebooks/linux-systems) | 7 | 394.0 MB | BPF/eBPF、内核调试、内存管理、网络栈、SELinux、并发 |
| [Windows 安全与内核机制](#ebook-windows-security) | [`ebooks/windows-security`](ebooks/windows-security) | 4 | 72.5 MB | EDR 对抗、Rootkit/Bootkit、安全认证、杀软逆向 |
| [Apple / macOS / iOS](#ebook-apple) | [`ebooks/apple-macos-ios`](ebooks/apple-macos-ios) | 5 | 94.0 MB | Apple 平台安全、XNU 内核态、macOS 恶意软件攻防 |
| [二进制分析与漏洞研究](#ebook-binary-vuln) | [`ebooks/binary-vuln-research`](ebooks/binary-vuln-research) | 5 | 75.9 MB | 内核利用、调试器实现、glibc 堆利用、二进制插桩 |
| [软件保护与代码虚拟化](#ebook-software-protection) | [`ebooks/software-protection`](ebooks/software-protection) | 3 | 246.1 MB | 代码混淆、代码虚拟化、反混淆与自动化分析 |
| [恶意软件攻防与检测工程](#ebook-malware) | [`ebooks/malware-offense-defense`](ebooks/malware-offense-defense) | 8 | 226.1 MB | 红队免杀、恶意软件开发、威胁检测、SOC/蓝队 |
| [虚拟化技术](#ebook-virtualization) | [`ebooks/virtualization`](ebooks/virtualization) | 3 | 18.5 MB | QEMU/KVM 源码、crosvm、硬件/软件虚拟化支持 |
| [硬件 / FPGA / 嵌入式](#ebook-hardware) | [`ebooks/hardware-fpga`](ebooks/hardware-fpga) | 5 | 162.5 MB | FPGA/SystemVerilog、PCIe、ARM 汇编、MCU 利用 |
| [ARM 官方架构规范](#ebook-arm-specs) | [`ebooks/hardware-fpga/arm-specs`](ebooks/hardware-fpga/arm-specs) | 2 | 14.8 MB | GIC 中断控制器规范、SMMU 架构规范 |
| [编译器与解释器](#ebook-compilers) | [`ebooks/compilers-interpreters`](ebooks/compilers-interpreters) | 3 | 182.2 MB | 编译器设计、解释器实现、SICP (JavaScript 版) |
| [网络协议与密码学](#ebook-network-crypto) | [`ebooks/network-crypto`](ebooks/network-crypto) | 5 | 57.2 MB | TLS/PKI、浏览器网络性能、现代密码学、零知识证明 |
| [文化杂项](#ebook-culture) | [`ebooks/culture-misc`](ebooks/culture-misc) | 1 | 35.1 MB | 非技术文化读物 |
| [小说](#ebook-novel) | [`ebooks/novel`](ebooks/novel) | 4 | 31.6 MB | 文学与译本读物 |

### 论文与技术报告板块（16 个专题 · 158 份）

| 专题分类 | 目录 | 数量 | 体积 | 核心关键词 |
| :--- | :--- | :---: | ---: | :--- |
| [Linux 内核利用与加固](#paper-linux-kernel) | [`papers/linux-kernel-exploit`](papers/linux-kernel-exploit) | 27 | 45.1 MB | Cross-Cache、Page Spray、DirtyCred、KFENCE、MTE、竞态 Fuzz、AI Agent |
| [Windows 内核利用](#paper-win-kernel) | [`papers/windows-kernel-exploit`](papers/windows-kernel-exploit) | 16 | 35.0 MB | Pool/Heap 布局、WNF/NTFS、SMEP 绕过、LPE 0day、内核竞态 |
| [Windows EDR 与恶意软件分析](#paper-win-edr) | [`papers/windows-edr-malware`](papers/windows-edr-malware) | 17 | 33.1 MB | EDR 遥测、PTE 内存取证、BYOVD、API Hook、Shellcode 检测 |
| [内存安全与分配器](#paper-memory-safety) | [`papers/memory-safety-allocator`](papers/memory-safety-allocator) | 20 | 19.9 MB | UAF、Heap Feng Shui、ptmalloc、Slab、内存损坏缓解 |
| [内存系统与数据中心内存](#paper-memory-systems) | [`papers/memory-systems`](papers/memory-systems) | 1 | 1.3 MB | 数据中心内存回收与 OS 内存管理 |
| [Android 与移动安全](#paper-android-sec) | [`papers/android-mobile-security`](papers/android-mobile-security) | 14 | 14.2 MB | GPU/系统服务 Fuzzing、沙箱逃逸、固件策略分析、内核补丁生态 |
| [虚拟化与移动虚拟化](#paper-virtualization) | [`papers/virtualization`](papers/virtualization) | 11 | 9.3 MB | KVM/ARM、Cells、容器化 Android、机密计算、Hypervisor 测试 |
| [虚拟化 · 幻灯片与笔记](#paper-virt-slides) | [`papers/virtualization/slides-notes`](papers/virtualization/slides-notes) | 5 | 0.9 MB | guest_memfd、pKVM + SMMUv3 Stage-2、Android 虚拟化资料汇总 |
| [软件混淆与去混淆](#paper-obfuscation) | [`papers/software-obfuscation`](papers/software-obfuscation) | 10 | 9.7 MB | 虚拟化混淆反分析、JavaScript 虚拟化与 LLM 去混淆、相关专利 |
| [网络审查、指纹与 Bot 检测](#paper-network-fp) | [`papers/network-censorship-fingerprint`](papers/network-censorship-fingerprint) | 23 | 47.1 MB | GFW/QUIC/TLS 审查、代理指纹、V8 浏览器指纹、Bot 检测专利 |
| [JavaScript 与 Web 安全](#paper-js-web) | [`papers/javascript-web-security`](papers/javascript-web-security) | 4 | 2.9 MB | JS 形式化语义、动态安全分析、现代 JS 完整性 |
| [硬件 / IOMMU / PCIe 安全](#paper-hardware) | [`papers/hardware-iommu-pcie`](papers/hardware-iommu-pcie) | 2 | 5.7 MB | 恶意 PCIe 外设利用、Thunderclap DMA 攻击 |
| [Apple / macOS 安全](#paper-apple) | [`papers/apple-macos`](papers/apple-macos) | 1 | 2.1 MB | Apple Silicon 推测执行侧信道与 KASLR 绕过 |
| [智能合约与零知识证明](#paper-sc-zk) | [`papers/smart-contract-zk`](papers/smart-contract-zk) | 5 | 9.2 MB | 智能合约 Fuzzing、符号执行、ZK 电路流水线测试 |
| [系统软件形式化验证](#paper-sys-verify) | [`papers/systems-verification`](papers/systems-verification) | 1 | 0.7 MB | 分离逻辑与系统级 C 代码验证 |
| [漏洞研究与产业报告](#paper-vuln-reports) | [`papers/vuln-research-reports`](papers/vuln-research-reports) | 1 | 1.6 MB | 0day 漏洞生命周期与产业分析报告 (RAND) |

---

<a id="ebooks"></a>
## 电子书（Ebooks）

> 共 **76 份**（3.05 GiB），其中 21 份 `>= 50 MiB` 文件标注 `` `LFS` ``。单独浏览本板块可打开 [`ebooks/README.md`](ebooks/README.md)。

<a id="ebook-android-internals"></a>
### Android · 系统与内核

> **主题**：AOSP、HAL、内核设计、驱动移植、ART/Dalvik 虚拟机  
> **目录**：[`ebooks/android/system-internals/`](ebooks/android/system-internals/) · **共 10 份**（897.2 MB · 含 `6` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Android 底层驱动分析和移植](ebooks/android/system-internals/Android%E5%BA%95%E5%B1%82%E9%A9%B1%E5%8A%A8%E5%88%86%E6%9E%90%E5%92%8C%E7%A7%BB%E6%A4%8D%20%28%E9%AB%98%E9%87%91%E6%98%8C%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | 高金昌 | `EPUB` | 6.76 MB |
| [Android 系统移植和驱动开发](ebooks/android/system-internals/Android%E7%B3%BB%E7%BB%9F%E7%A7%BB%E6%A4%8D%E5%92%8C%E9%A9%B1%E5%8A%A8%E5%BC%80%E5%8F%91%20%28Unknown%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | — | `PDF` | 7.11 MB |
| [Android 系统级深入开发——移植与调试](ebooks/android/system-internals/Android%E7%B3%BB%E7%BB%9F%E7%BA%A7%E6%B7%B1%E5%85%A5%E5%BC%80%E5%8F%91%E2%80%94%E7%A7%BB%E6%A4%8D%E4%B8%8E%E8%B0%83%E8%AF%95.pdf) | — | `PDF` | 65.30 MB · `LFS` |
| [Android 系统编程：移植、定制和调试（Android HAL）](ebooks/android/system-internals/Android%E7%B3%BB%E7%BB%9F%E7%BC%96%E7%A8%8B%E7%A7%BB%E6%A4%8D%E3%80%81%E5%AE%9A%E5%88%B6%E5%92%8C%E8%B0%83%E8%AF%95%28Android%20HAL%20-%20Android%20System%20Programming%20Porting%2C%20customizing%2C%20and%20debugging%20Android%20HAL%29%20%28%E4%BD%9A%E5%90%8D%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | — | `EPUB` | 6.85 MB |
| [深入理解 Android 卷 I](ebooks/android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%20%E5%8D%B7I.pdf) | — | `PDF` | 39.97 MB |
| [深入理解 Android 卷 II](ebooks/android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%20%E5%8D%B7II%20%28%E9%9D%9E%E9%AB%98%E6%B8%85%29.pdf) | 非高清版 | `PDF` | 175.2 MB · `LFS` |
| [深入理解 Android 卷 III](ebooks/android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%20%E5%8D%B7III.pdf) | — | `PDF` | 264.3 MB · `LFS` |
| [深入理解 Android 内核设计思想（上·第 2 版）](ebooks/android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%E5%86%85%E6%A0%B8%E8%AE%BE%E8%AE%A1%E6%80%9D%E6%83%B3%20%E4%B8%8A%20%E7%AC%AC2%E7%89%88%20%28%E6%9E%97%E5%AD%A6%E6%A3%AE%E8%91%97%29%20%28Z-Library%29.pdf) | 林学森 | `PDF` | 124.4 MB · `LFS` |
| [深入理解 Android 内核设计思想（下·第 2 版）](ebooks/android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%E5%86%85%E6%A0%B8%E8%AE%BE%E8%AE%A1%E6%80%9D%E6%83%B3%20%E4%B8%8B%20%E7%AC%AC2%E7%89%88%20%28Pdg2Pic%2C%20%E6%9E%97%E5%AD%A6%E6%A3%AE%E8%91%97%29%20%28Z-Library%29.pdf) | 林学森 | `PDF` | 76.08 MB · `LFS` |
| [深入解析 Android 虚拟机（带书签高清版）](ebooks/android/system-internals/%E9%92%9F%E4%B8%96%E7%A4%BC-%E6%B7%B1%E5%85%A5%E8%A7%A3%E6%9E%90ANDROID%E8%99%9A%E6%8B%9F%E6%9C%BA%28%E5%B8%A6%E4%B9%A6%E7%AD%BE%E5%AE%8C%E6%95%B4%E9%AB%98%E6%B8%85%E7%89%88%29.pdf) | 钟世礼 | `PDF` | 131.2 MB · `LFS` |

<a id="ebook-android-security"></a>
### Android · 安全与逆向

> **主题**：逆向反编译、恶意软件分析、用户态/内核态 Fuzzing  
> **目录**：[`ebooks/android/security-reverse/`](ebooks/android/security-reverse/) · **共 5 份**（166.9 MB · 含 `1` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Android 安全笔记](ebooks/android/security-reverse/Android%20%E5%AE%89%E5%85%A8%E7%AC%94%E8%AE%B0%EF%BC%88JnuSimba%EF%BC%89%20%28it-ebooks%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | JnuSimba | `EPUB` | 9.89 MB |
| [Android 系统安全和反编译实战](ebooks/android/security-reverse/Android%E7%B3%BB%E7%BB%9F%E5%AE%89%E5%85%A8%E5%92%8C%E5%8F%8D%E7%BC%96%E8%AF%91%E5%AE%9E%E6%88%98-%E6%9D%A8%E5%B3%BB%20%28%E6%9D%A8%E5%B3%BB%29%20%28Z-Library%29.pdf) | 杨峻 | `PDF` | 5.93 MB |
| [Android 软件安全与逆向分析](ebooks/android/security-reverse/Android%E8%BD%AF%E4%BB%B6%E5%AE%89%E5%85%A8%E4%B8%8E%E9%80%86%E5%90%91%E5%88%86%E6%9E%90%20%28%E4%B8%B0%E7%94%9F%E5%BC%BA%E7%BC%96%29%20%28Z-Library%29.pdf) | 丰生强 | `PDF` | 97.75 MB · `LFS` |
| [Fuzzing Android: Finding Vulnerabilities in Userspace and the Kernel](ebooks/android/security-reverse/Fuzzing%20Android%20Finding%20Vulnerabilities%20in%20Userspace%20and%20the%20Kernel%20%28Hamzeh%20Zawawy%2C%20Eugene%20Rodionov.%20Xuan%20Xing%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Hamzeh Zawawy, Eugene Rodionov, Xuan Xing et al. | `EPUB` | 27.96 MB |
| [The Android Malware Handbook: Detection and Analysis by Human and Machine](ebooks/android/security-reverse/The%20Android%20Malware%20Handbook%20Detection%20and%20Analysis%20by%20Human%20and%20Machine%20%28Qian%20Han%2C%20Sai%20Deep%20Tetali%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Qian Han, Sai Deep Tetali et al. | `EPUB` | 25.34 MB |

<a id="ebook-android-dev"></a>
### Android · 应用开发

> **主题**：应用实战、进阶编程、IOIO 硬件外设  
> **目录**：[`ebooks/android/app-development/`](ebooks/android/app-development/) · **共 6 份**（446.8 MB · 含 `5` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Android 学习精要](ebooks/android/app-development/Android%E5%AD%A6%E4%B9%A0%E7%B2%BE%E8%A6%81%20%28%E9%AB%98%E6%B4%AA%E5%B2%A9%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 高洪岩 | `PDF` | 69.59 MB · `LFS` |
| [Android 开发应用实战详解](ebooks/android/app-development/Android%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E5%AE%9E%E6%88%98%E8%AF%A6%E8%A7%A3.pdf) | — | `PDF` | 114.3 MB · `LFS` |
| [Android 高级编程](ebooks/android/app-development/Android%E9%AB%98%E7%BA%A7%E7%BC%96%E7%A8%8B.pdf) | — | `PDF` | 45.18 MB |
| [Android 高级进阶](ebooks/android/app-development/Android%E9%AB%98%E7%BA%A7%E8%BF%9B%E9%98%B6.pdf) | — | `PDF` | 66.01 MB · `LFS` |
| [Making Android Accessories with IOIO](ebooks/android/app-development/Makeing_Android_Accessories_with_IOIO.pdf) | — | `PDF` | 53.09 MB · `LFS` |
| [Android 从入门到精通](ebooks/android/app-development/%5BAndroid%E4%BB%8E%E5%85%A5%E9%97%A8%E5%88%B0%E7%B2%BE%E9%80%9A%5D.%E5%AD%99%E6%9B%B4%E6%96%B0%E7%AD%89.pdf) | 孙更新 等 | `PDF` | 98.61 MB · `LFS` |

<a id="ebook-linux-systems"></a>
### Linux 系统与内核

> **主题**：BPF/eBPF、内核调试、内存管理、网络栈、SELinux、并发  
> **目录**：[`ebooks/linux-systems/`](ebooks/linux-systems/) · **共 7 份**（394.0 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [BPF 之巅：洞悉 Linux 系统和应用性能](ebooks/linux-systems/BPF%E4%B9%8B%E5%B7%85%20%E6%B4%9E%E6%82%89Linux%E7%B3%BB%E7%BB%9F%E5%92%8C%E5%BA%94%E7%94%A8%E6%80%A7%E8%83%BD%20%28Brendan%20Gregg%20%E5%AD%99%E5%AE%87%E8%81%AA%20%E5%90%95%E5%AE%8F%E5%88%A9%20%E5%88%98%E6%99%93%E8%88%9F%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Brendan Gregg（孙宇聪 等译） | `PDF` | 114.3 MB · `LFS` |
| [Is Parallel Programming Hard, And, If So, What Can You Do About It? (perfbook 2026.06.21a)](ebooks/linux-systems/Is-Parallel-Programming-Hard-perfbook-2026.06.21a.pdf) | — | `PDF` | 9.35 MB |
| [Linux Kernel Debugging](ebooks/linux-systems/Linux%20Kernel%20Debugging%20Leverage%20open%20source%20tools%20and%20advanced%20techniques%20to%20debug%20Linux%20kernel%20or%20module%20issues%20%28Kaiwan%20N%20Billimoria%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Kaiwan N. Billimoria | `EPUB` | 46.92 MB |
| [The Linux Memory Manager](ebooks/linux-systems/The%20Linux%20Memory%20Manager%20%28Lorenzo%20Stoakes%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Lorenzo Stoakes | `PDF` | 8.12 MB |
| [The SELinux Notebook](ebooks/linux-systems/The-SELinux-Notebook.pdf) | — | `PDF` | 2.01 MB |
| [多处理器编程的艺术](ebooks/linux-systems/%E5%A4%9A%E5%A4%84%E7%90%86%E5%99%A8%E7%BC%96%E7%A8%8B%E7%9A%84%E8%89%BA%E6%9C%AF%20%28%EF%BC%88%E7%BE%8E%EF%BC%89%E5%B8%83%E6%9C%97%E5%A4%A7%E5%AD%A6%EF%BC%8C%EF%BC%88%E4%BB%A5%EF%BC%89%E7%89%B9%E6%8B%89%E7%BB%B4%E5%A4%AB%E5%A4%A7%E5%AD%A6%E8%91%97%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | （美）布朗大学 / （以）特拉维夫大学 | `PDF` | 43.84 MB |
| [深入理解 Linux 网络：修炼底层内功，掌握高性能原理](ebooks/linux-systems/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Linux%E7%BD%91%E7%BB%9C%E4%BF%AE%E7%82%BC%E5%BA%95%E5%B1%82%E5%86%85%E5%8A%9F%2C%E6%8E%8C%E6%8F%A1%E9%AB%98%E6%80%A7%E8%83%BD%E5%8E%9F%E7%90%86%20%28%E5%BC%A0%E5%BD%A6%E9%A3%9E%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 张彦飞 | `PDF` | 169.5 MB · `LFS` |

<a id="ebook-windows-security"></a>
### Windows 安全与内核机制

> **主题**：EDR 对抗、Rootkit/Bootkit、安全认证、杀软逆向  
> **目录**：[`ebooks/windows-security/`](ebooks/windows-security/) · **共 4 份**（72.5 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Evading EDR: The Definitive Guide to Defeating Endpoint Detection Systems](ebooks/windows-security/Evading%20EDR%20The%20Definitive%20Guide%20to%20Defeating%20Endpoint%20Detection%20Systems%20%28Matt%20Hand%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Matt Hand | `PDF` | 13.42 MB |
| [Rootkits and Bootkits: Reversing Modern Malware and Next Generation Threats](ebooks/windows-security/Rootkits%20and%20Bootkits%20Reversing%20Modern%20Malware%20and%20Next%20Generation%20Threats%20%28Matrosov%2C%20Alex%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Alex Matrosov | `EPUB` | 26.01 MB |
| [The Antivirus Hacker's Handbook](ebooks/windows-security/The%20Antivirus%20Hackers%20Handbook%20%28Bachaalany%2C%20Elias%20Koret%2C%20Joxean%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Joxean Koret, Elias Bachaalany | `PDF` | 10.00 MB |
| [Windows Security Internals: A Deep Dive into Windows Authentication, Authorization, and Auditing](ebooks/windows-security/Windows%20Security%20Internals%20A%20Deep%20Dive%20into%20Windows%20Authentication%2C%20Authorization%2C%20and%20Auditing%20%28James%20Forshaw%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | James Forshaw | `PDF` | 23.05 MB |

<a id="ebook-apple"></a>
### Apple / macOS / iOS

> **主题**：Apple 平台安全、XNU 内核态、macOS 恶意软件攻防  
> **目录**：[`ebooks/apple-macos-ios/`](ebooks/apple-macos-ios/) · **共 5 份**（94.0 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Apple Platform Security](ebooks/apple-macos-ios/Apple%20Platform%20Security%20%28Apple%20Inc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Apple Inc. | `PDF` | 2.29 MB |
| [*OS Internals (macOS & iOS Internals, 2nd Ed.), Vol. II: Kernel Mode](ebooks/apple-macos-ios/OS%20Internals%20%28MacOS%20and%20iOS%20Internals%2C%202nd%20Edition%29%2C%20Volume%20II%20Kernel%20Mode%20%28Jonathan%20Levin%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Jonathan Levin | `PDF` | 23.67 MB |
| [*OS Internals, Vol. III: Security & Insecurity](ebooks/apple-macos-ios/OS%20Internals%2C%20Volume%20III%20Security%20%20Insecurity%20%28Jonathan%20Levin%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Jonathan Levin | `PDF` | 49.90 MB |
| [The Art of Mac Malware, Vol. 1: The Guide to Analyzing Malicious Software](ebooks/apple-macos-ios/The%20Art%20of%20Mac%20Malware%2C%20Volume%201%20The%20Guide%20to%20Analyzing%20Malicious%20Software%20%28Patrick%20Wardle%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Patrick Wardle | `PDF` | 13.52 MB |
| [The Art of Mac Malware, Vol. 2: Detecting Malicious Software](ebooks/apple-macos-ios/The%20Art%20of%20Mac%20Malware%2C%20Volume%202%20Detecting%20Malicious%20Software%20%28Patrick%20Wardle%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Patrick Wardle | `EPUB` | 4.61 MB |

<a id="ebook-binary-vuln"></a>
### 二进制分析与漏洞研究

> **主题**：内核利用、调试器实现、glibc 堆利用、二进制插桩  
> **目录**：[`ebooks/binary-vuln-research/`](ebooks/binary-vuln-research/) · **共 5 份**（75.9 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [A Guide to Kernel Exploitation: Attacking the Core](ebooks/binary-vuln-research/A-Guide-to-Kernel-Exploitation-Attacking-the-Core.pdf) | — | `PDF` | 5.21 MB |
| [Building a Debugger: Write a Native x64 Debugger from Scratch](ebooks/binary-vuln-research/Building%20a%20Debugger%20%28Sy%20Brand%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Sy Brand | `EPUB` | 19.43 MB |
| [From Day Zero to Zero Day: A Hands-On Guide to Vulnerability Research](ebooks/binary-vuln-research/From%20Day%20Zero%20to%20Zero%20Day%20A%20Hands-On%20Guide%20to%20Vulnerability%20Research%20%28Eugene%20Lim%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Eugene Lim | `PDF` | 31.57 MB |
| [Heap Exploitation (glibc)](ebooks/binary-vuln-research/Heap-Exploitation-glibc.pdf) | — | `PDF` | 774 KB |
| [Practical Binary Analysis: Build Your Own Linux Tools for Binary Instrumentation, Analysis, and Disassembly](ebooks/binary-vuln-research/Practical%20binary%20analysis%20build%20your%20own%20Linux%20tools%20for%20binary%20instrumentation%2C%20analysis%2C%20and%20disassembly%20%28Dennis%20Andriesse%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Dennis Andriesse | `EPUB` | 18.89 MB |

<a id="ebook-software-protection"></a>
### 软件保护与代码虚拟化

> **主题**：代码混淆、代码虚拟化、反混淆与自动化分析  
> **目录**：[`ebooks/software-protection/`](ebooks/software-protection/) · **共 3 份**（246.1 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Surreptitious Software（软件加密与解密）](ebooks/software-protection/Surreptitious-Software-%E8%BD%AF%E4%BB%B6%E5%8A%A0%E5%AF%86%E4%B8%8E%E8%A7%A3%E5%AF%86-Collberg.pdf) | Collberg | `PDF` | 65.07 MB · `LFS` |
| [代码虚拟与自动化分析](ebooks/software-protection/%E4%BB%A3%E7%A0%81%E8%99%9A%E6%8B%9F%E4%B8%8E%E8%87%AA%E5%8A%A8%E5%8C%96%E5%88%86%E6%9E%90%20%28%E7%AB%A0%E7%AB%8B%E6%98%A5%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 章立春 | `PDF` | 148.3 MB · `LFS` |
| [软件保护技术](ebooks/software-protection/%E8%BD%AF%E4%BB%B6%E4%BF%9D%E6%8A%A4%E6%8A%80%E6%9C%AF%20%28%E7%8E%8B%E5%BB%BA%E6%B0%91%EF%BC%8C%E7%8E%8B%E6%9C%9D%E5%9D%A4%EF%BC%8C%E4%BD%99%E5%BF%97%E4%BC%9F%E7%BC%96%E8%91%97%2C%20Jianmin%20Wang%2C%20Chaokun%20Wang%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 王建民、王朝坤、余志伟 | `PDF` | 32.78 MB |

<a id="ebook-malware"></a>
### 恶意软件攻防与检测工程

> **主题**：红队免杀、恶意软件开发、威胁检测、SOC/蓝队  
> **目录**：[`ebooks/malware-offense-defense/`](ebooks/malware-offense-defense/) · **共 8 份**（226.1 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Blue Team Handbook: SOC, SIEM, and Threat Hunting](ebooks/malware-offense-defense/Blue%20Team%20Handbook%20SOC%2C%20SIEM%2C%20and%20Threat%20Hunting%20%28for%20Raymond%20Rhine%29%20%28Don%20Murdoch%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Don Murdoch | `EPUB` | 11.15 MB |
| [Cyberjutsu: Cybersecurity for the Modern Ninja](ebooks/malware-offense-defense/Cyberjutsu%20Cybersecurity%20for%20the%20Modern%20Ninja%20%28Ben%20McCarty%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Ben McCarty | `EPUB` | 6.45 MB |
| [Evasion Engineering: Building Custom Red Team Tools for Modern Defenses](ebooks/malware-offense-defense/Evasion%20Engineering%20Building%20Custom%20Red%20Team%20Tools%20for%20Modern%20Defenses%20%28Dennis%20Chow%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Dennis Chow | `EPUB` | 34.96 MB |
| [Evasive Malware: A Field Guide to Detecting, Analyzing, and Defeating Advanced Threats](ebooks/malware-offense-defense/Evasive%20Malware%20%20A%20Field%20Guide%20to%20Detecting%2C%20Analyzing%2C%20and%20Defeating%20Advanced%20Threats%20%28Kyle%20Cucci%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Kyle Cucci | `EPUB` | 60.04 MB · `LFS` |
| [Malware Development for Ethical Hackers](ebooks/malware-offense-defense/Malware%20Development%20for%20Ethical%20Hackers.pdf) | — | `PDF` | 51.55 MB · `LFS` |
| [Malware Analysis and Detection Engineering](ebooks/malware-offense-defense/Malware-Analysis-and-Detection-Engineering.pdf) | — | `PDF` | 18.90 MB |
| [Practical Threat Detection Engineering](ebooks/malware-offense-defense/Practical%20Threat%20Detection%20Engineering.pdf) | — | `PDF` | 8.07 MB |
| [The Reign of Botnets: Defending Against Abuses, Bots and Fraud on the Internet](ebooks/malware-offense-defense/The%20Reign%20of%20Botnets%20Defending%20Against%20Abuses%2C%20Bots%20and%20Fraud%20on%20the%20Internet%20%28--%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | — | `EPUB` | 34.95 MB |

<a id="ebook-virtualization"></a>
### 虚拟化技术

> **主题**：QEMU/KVM 源码、crosvm、硬件/软件虚拟化支持  
> **目录**：[`ebooks/virtualization/`](ebooks/virtualization/) · **共 3 份**（18.5 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [The Book of crosvm](ebooks/virtualization/Book%20of%20crosvm.pdf) | — | `PDF` | 2.31 MB |
| [Hardware and Software Support for Virtualization](ebooks/virtualization/Hardware%20and%20Software%20Support%20for%20Virtualization.pdf) | — | `PDF` | 1.60 MB |
| [QEMU/KVM 源码解析与应用](ebooks/virtualization/QEMUKVM%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%BA%94%E7%94%A8%20%28%E6%9D%8E%E5%BC%BA%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | 李强 | `EPUB` | 14.60 MB |

<a id="ebook-hardware"></a>
### 硬件 / FPGA / 嵌入式

> **主题**：FPGA/SystemVerilog、PCIe、ARM 汇编、MCU 利用  
> **目录**：[`ebooks/hardware-fpga/`](ebooks/hardware-fpga/) · **共 5 份**（162.5 MB · 含 `1` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Advanced FPGA Design: Architecture, Implementation, and Optimization](ebooks/hardware-fpga/Advanced%20FPGA%20Design%20Architecture%2C%20Implementation%2C%20and%20Optimization.pdf) | — | `PDF` | 6.24 MB |
| [FPGA Prototyping by SystemVerilog Examples](ebooks/hardware-fpga/FPGA%20Prototyping%20by%20SystemVerilog%20Examples%20%28Pong%20P.%20Chu%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Pong P. Chu | `EPUB` | 25.57 MB |
| [Microcontroller Exploits](ebooks/hardware-fpga/Microcontroller%20Exploits%20%28Travis%20Goodspeed%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Travis Goodspeed | `EPUB` | 62.97 MB · `LFS` |
| [PCI Express 体系结构导读](ebooks/hardware-fpga/PCI%20Express%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84%E5%AF%BC%E8%AF%BB%20%28%E7%8E%8B%E9%BD%90%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | 王齐 | `EPUB` | 30.50 MB |
| [The Art of ARM Assembly, Volume 1](ebooks/hardware-fpga/The-Art-of-ARM-Assembly-Volume-1.pdf) | — | `PDF` | 37.27 MB |

<a id="ebook-arm-specs"></a>
### ARM 官方架构规范

> **主题**：GIC 中断控制器规范、SMMU 架构规范  
> **目录**：[`ebooks/hardware-fpga/arm-specs/`](ebooks/hardware-fpga/arm-specs/) · **共 2 份**（14.8 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [ARM GIC Architecture Specification (IHI 0069H.b)](ebooks/hardware-fpga/arm-specs/IHI0069H_b_gic_architecture_specification.pdf) | ARM 官方规范 | `PDF` | 9.48 MB |
| [ARM System Memory Management Unit Architecture Specification (IHI 0070H.a)](ebooks/hardware-fpga/arm-specs/IHI0070H_a-System_Memory_Management_Unit_Architecture_Specification.pdf) | ARM 官方规范 | `PDF` | 5.31 MB |

<a id="ebook-compilers"></a>
### 编译器与解释器

> **主题**：编译器设计、解释器实现、SICP (JavaScript 版)  
> **目录**：[`ebooks/compilers-interpreters/`](ebooks/compilers-interpreters/) · **共 3 份**（182.2 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Crafting Interpreters](ebooks/compilers-interpreters/Crafting%20Interpreters%20%28Robert%20Nystrom%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Robert Nystrom | `EPUB` | 5.95 MB |
| [编译器设计（第 2 版）](ebooks/compilers-interpreters/%E7%BC%96%E8%AF%91%E5%99%A8%E8%AE%BE%E8%AE%A1%20%E7%AC%AC2%E7%89%88%20%28%E4%BD%9C%E8%80%85%EF%BC%9A%20%5B%E7%BE%8E%5D%20Keith%20D.%20Cooper%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Keith D. Cooper et al. | `PDF` | 97.46 MB · `LFS` |
| [计算机程序的构造和解释（SICP · JavaScript 版）](ebooks/compilers-interpreters/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A8%8B%E5%BA%8F%E7%9A%84%E6%9E%84%E9%80%A0%E5%92%8C%E8%A7%A3%E9%87%8A%EF%BC%88JavaScript%E7%89%88%EF%BC%89%20%28%5B%E7%BE%8E%5D%E5%93%88%E7%BD%97%E5%BE%B7%C2%B7%E9%98%BF%E8%B4%9D%E5%B0%94%E6%A3%AE%2C%20%5B%E7%BE%8E%5D%E6%9D%B0%E6%8B%89%E5%B0%94%E5%BE%B7%C2%B7%E6%9D%B0%E4%BC%8A%C2%B7%E8%90%A8%E6%96%AF%E6%9B%BC%2C%20%5B%E5%BE%B7%5D%E9%A9%AC%E4%B8%81%C2%B7%E4%BA%A8%E8%8C%A8%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Harold Abelson, Gerald Jay Sussman 等 | `PDF` | 78.75 MB · `LFS` |

<a id="ebook-network-crypto"></a>
### 网络协议与密码学

> **主题**：TLS/PKI、浏览器网络性能、现代密码学、零知识证明  
> **目录**：[`ebooks/network-crypto/`](ebooks/network-crypto/) · **共 5 份**（57.2 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Bulletproof TLS and PKI (2nd Edition)](ebooks/network-crypto/Bulletproof%20TLS%20and%20PKI%2C%20Second%20Edition%20Understanding%20and%20Deploying%20SSLTLS%20and%20PKI%20to%20Secure%20Servers%20and%20Web%20Applications%20%28Ivan%20Ristic%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Ivan Ristic | `PDF` | 7.99 MB |
| [High Performance Browser Networking](ebooks/network-crypto/High%20Performance%20Browser%20Networking%20What%20every%20web%20developer%20should%20know%20about%20networking%20and%20web%20performance%20%28Ilya%20Grigorik%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Ilya Grigorik | `EPUB` | 10.89 MB |
| [Proofs, Arguments, and Zero-Knowledge](ebooks/network-crypto/Proofs%20Arguments%20and%20Zero-Knowledge%20%28Justin%20Thaler%29.pdf) | Justin Thaler | `PDF` | 5.13 MB |
| [Real-World Cryptography](ebooks/network-crypto/Real-World%20Cryptography%20%28David%20Wong%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | David Wong | `EPUB` | 21.73 MB |
| [精通比特币（第 2 版）](ebooks/network-crypto/%E3%80%8A%E7%B2%BE%E9%80%9A%E6%AF%94%E7%89%B9%E5%B8%81%E3%80%8B%E7%AC%AC%E4%BA%8C%E7%89%88%20%28wizardforcel%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | wizardforcel 译 | `EPUB` | 11.43 MB |

<a id="ebook-culture"></a>
### 文化杂项

> **主题**：非技术文化读物  
> **目录**：[`ebooks/culture-misc/`](ebooks/culture-misc/) · **共 1 份**（35.1 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [中国古代玄学秘术全书](ebooks/culture-misc/%E4%B8%AD%E5%9B%BD%E5%8F%A4%E4%BB%A3%E7%8E%84%E5%AD%A6%E7%A7%98%E6%9C%AF%E5%85%A8%E4%B9%A6.epub) | — | `EPUB` | 35.11 MB |

<a id="ebook-novel"></a>
### 小说

> **主题**：文学与译本读物  
> **目录**：[`ebooks/novel/`](ebooks/novel/) · **共 4 份**（31.6 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Evading Darkness (The Darkness Duet, Book 1)](ebooks/novel/Evading%20Darkness%20%28The%20Darkness%20Duet%20Book%201%29%20%28K.M.%20Baker%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | K.M. Baker | `EPUB` | 861 KB |
| [Evading the Dark](ebooks/novel/Evading%20the%20Dark%20%28E%20M%20Rinaldi%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | E. M. Rinaldi | `PDF` | 10.64 MB |
| [入侵（Invasive）· 简体中文全文初译](ebooks/novel/Invasive_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87_%E5%85%A8%E6%96%87%E5%88%9D%E8%AF%91.epub) | EPUB 版 | `EPUB` | 299 KB |
| [入侵（Invasive）· 简体中文全文初译](ebooks/novel/Invasive_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87_%E5%85%A8%E6%96%87%E5%88%9D%E8%AF%91.pdf) | PDF 版 | `PDF` | 19.82 MB |

---

<a id="papers"></a>
## 论文与技术报告（Papers）

> 共 **158 份**（237.8 MB，全部走普通 Git，支持 GitHub 在线直接阅读 PDF）。单独浏览本板块可打开 [`papers/README.md`](papers/README.md)。

<a id="paper-linux-kernel"></a>
### Linux 内核利用与加固

> **主题**：Cross-Cache、Page Spray、DirtyCred、KFENCE、MTE、竞态 Fuzz、AI Agent  
> **目录**：[`papers/linux-kernel-exploit/`](papers/linux-kernel-exploit/) · **共 27 份**（45.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [ARM MTE Performance in Practice (Preprint)](papers/linux-kernel-exploit/ARM-MTE-Performance-in-Practice-prepub.pdf) | Preprint | `PDF` | 2.03 MB |
| [ARM MTE Performance in Practice](papers/linux-kernel-exploit/ARM-MTE-Performance-in-Practice.pdf) | 论文 | `PDF` | 2.29 MB |
| [ARM MTE Performance (Slides)](papers/linux-kernel-exploit/ARM-MTE-Performance-slides.pdf) | Slides | `PDF` | 2.53 MB |
| [Beyond Control Novel File System Objects Data-Only Attacks Linux](papers/linux-kernel-exploit/Beyond-Control-Novel-File-System-Objects-Data-Only-Attacks-Linux.pdf) | 论文 | `PDF` | 801 KB |
| [CROSS-X Generalized Stable Cross-Cache Attack Linux Kernel](papers/linux-kernel-exploit/CROSS-X-Generalized-Stable-Cross-Cache-Attack-Linux-Kernel.pdf) | 论文 | `PDF` | 1.94 MB |
| [Cross-Cache Attacks Linux Kernel PCP Massaging](papers/linux-kernel-exploit/Cross-Cache-Attacks-Linux-Kernel-PCP-Massaging.pdf) | 论文 | `PDF` | 11.21 MB |
| [Cross-Cache Attacks (Slides)](papers/linux-kernel-exploit/Cross-Cache-Attacks-slides.pdf) | Slides | `PDF` | 2.02 MB |
| [DMGuard Safeguarding Kernels Physical Page Attacks](papers/linux-kernel-exploit/DMGuard-Safeguarding-Kernels-Physical-Page-Attacks.pdf) | 论文 | `PDF` | 835 KB |
| [DMGuard: Safeguarding Kernels Against Physical Page Attacks (Artifact Appendix)](papers/linux-kernel-exploit/DMGuard-artifact-appendix.pdf) | Appendix | `PDF` | 224 KB |
| [DirtyCred Escalating Privilege in Linux Kernel](papers/linux-kernel-exploit/DirtyCred-Escalating-Privilege-in-Linux-Kernel.pdf) | 论文 | `PDF` | 667 KB |
| [ELOISE Elastic Objects in Kernel Exploitation](papers/linux-kernel-exploit/ELOISE-Elastic-Objects-in-Kernel-Exploitation.pdf) | 论文 | `PDF` | 921 KB |
| [Evaluating Coding Agents on Kernel Exploit Generation](papers/linux-kernel-exploit/Evaluating-Coding-Agents-on-Kernel-Exploit-Generation.pdf) | 论文 | `PDF` | 454 KB |
| [Exploit Engineering Attacking the Linux Kernel](papers/linux-kernel-exploit/Exploit-Engineering-Attacking-the-Linux-Kernel.pdf) | 论文 | `PDF` | 7.15 MB |
| [ExploitGym AI Agents Security Vulnerabilities Real Attacks](papers/linux-kernel-exploit/ExploitGym-AI-Agents-Security-Vulnerabilities-Real-Attacks.pdf) | 论文 | `PDF` | 938 KB |
| [Fence2Pwn KFENCE Enabled Kernel Exploitation](papers/linux-kernel-exploit/Fence2Pwn-KFENCE-Enabled-Kernel-Exploitation.pdf) | 论文 | `PDF` | 2.31 MB |
| [Futexes Are Tricky](papers/linux-kernel-exploit/Futexes-Are-Tricky.pdf) | 论文 | `PDF` | 233 KB |
| [Kernel Exploitation Via Uninitialized Stack](papers/linux-kernel-exploit/Kernel-Exploitation-Via-Uninitialized-Stack.pdf) | 论文 | `PDF` | 565 KB |
| [Kruiser Semi-synchronized Kernel Heap Overflow Monitoring](papers/linux-kernel-exploit/Kruiser-Semi-synchronized-Kernel-Heap-Overflow-Monitoring.pdf) | 论文 | `PDF` | 444 KB |
| [LockDoc: Trace-Based Analysis of Locking in the Linux Kernel](papers/linux-kernel-exploit/LockDoc-Trace-Based-Analysis-of-Locking-Linux-Kernel.pdf) | 论文 | `PDF` | 702 KB |
| [PhantomMap GPU Assisted Kernel Exploitation](papers/linux-kernel-exploit/PhantomMap-GPU-Assisted-Kernel-Exploitation.pdf) | 论文 | `PDF` | 519 KB |
| [PhantomMap (Slides)](papers/linux-kernel-exploit/PhantomMap-slides.pdf) | Slides | `PDF` | 1.42 MB |
| [PsPray Timing Side-Channel Linux Kernel Heap Exploitation](papers/linux-kernel-exploit/PsPray-Timing-Side-Channel-Linux-Kernel-Heap-Exploitation.pdf) | 论文 | `PDF` | 1.37 MB |
| [Razzer: Finding Kernel Race Bugs through Fuzzing](papers/linux-kernel-exploit/Razzer-Finding-Kernel-Race-Bugs-through-Fuzzing.pdf) | 论文 | `PDF` | 313 KB |
| [Requeue-PI: Making Glibc Condvars PI-Aware](papers/linux-kernel-exploit/Requeue-PI-Making-Glibc-Condvars-PI-Aware.pdf) | 论文 | `PDF` | 404 KB |
| [SeaK Secure Allocator for OS Kernel](papers/linux-kernel-exploit/SeaK-Secure-Allocator-for-OS-Kernel.pdf) | 论文 | `PDF` | 1.54 MB |
| [SoK Linux Kernel Hardening Effectiveness](papers/linux-kernel-exploit/SoK-Linux-Kernel-Hardening-Effectiveness.pdf) | 论文 | `PDF` | 1.04 MB |
| [Take a Step Further Page Spray Linux Kernel Exploitation](papers/linux-kernel-exploit/Take-a-Step-Further-Page-Spray-Linux-Kernel-Exploitation.pdf) | 论文 | `PDF` | 369 KB |

<a id="paper-win-kernel"></a>
### Windows 内核利用

> **主题**：Pool/Heap 布局、WNF/NTFS、SMEP 绕过、LPE 0day、内核竞态  
> **目录**：[`papers/windows-kernel-exploit/`](papers/windows-kernel-exploit/) · **共 16 份**（35.0 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Advanced Heap Manipulation Windows 8 (Slides)](papers/windows-kernel-exploit/Advanced-Heap-Manipulation-Windows-8-slides.pdf) | Slides | `PDF` | 6.12 MB |
| [Attacking the Windows Kernel](papers/windows-kernel-exploit/Attacking-the-Windows-Kernel.pdf) | 论文 | `PDF` | 294 KB |
| [Bypassing Windows Heap Protections](papers/windows-kernel-exploit/Bypassing-Windows-Heap-Protections.pdf) | 论文 | `PDF` | 88 KB |
| [Identifying Exploiting Windows Kernel Race Conditions](papers/windows-kernel-exploit/Identifying-Exploiting-Windows-Kernel-Race-Conditions.pdf) | 论文 | `PDF` | 1.02 MB |
| [Integrity Checking Function Pointers Kernel Pools VMI](papers/windows-kernel-exploit/Integrity-Checking-Function-Pointers-Kernel-Pools-VMI.pdf) | 论文 | `PDF` | 752 KB |
| [Journey Hunting ITW Windows LPE 0day](papers/windows-kernel-exploit/Journey-Hunting-ITW-Windows-LPE-0day.pdf) | 论文 | `PDF` | 1.28 MB |
| [Kernel Pool Exploitation on Windows 7](papers/windows-kernel-exploit/Kernel-Pool-Exploitation-on-Windows-7.pdf) | 论文 | `PDF` | 1.94 MB |
| [Locking Down Windows Kernel Mitigating Null Pointer Exploitation](papers/windows-kernel-exploit/Locking-Down-Windows-Kernel-Mitigating-Null-Pointer-Exploitation.pdf) | 论文 | `PDF` | 435 KB |
| [Practical Windows XP 2003 Heap Exploitation](papers/windows-kernel-exploit/Practical-Windows-XP-2003-Heap-Exploitation.pdf) | 论文 | `PDF` | 1.72 MB |
| [Pwning Windows 10 Kernel NTFS WNF POC2021 (Slides)](papers/windows-kernel-exploit/Pwning-Windows-10-Kernel-NTFS-WNF-POC2021-slides.pdf) | Slides | `PDF` | 3.24 MB |
| [Remote Local Exploitation of Network Drivers](papers/windows-kernel-exploit/Remote-Local-Exploitation-of-Network-Drivers.pdf) | 论文 | `PDF` | 674 KB |
| [Scoop the Windows 10 Pool Overflow 19H1](papers/windows-kernel-exploit/Scoop-the-Windows-10-Pool-Overflow-19H1.pdf) | 论文 | `PDF` | 981 KB |
| [Shell On Earth From Browser To System Compromise](papers/windows-kernel-exploit/Shell-On-Earth-From-Browser-To-System-Compromise.pdf) | 论文 | `PDF` | 13.19 MB |
| [Taking Windows 10 Kernel Exploitation Write-What-Where Creators Update](papers/windows-kernel-exploit/Taking-Windows-10-Kernel-Exploitation-Write-What-Where-Creators-Update.pdf) | 论文 | `PDF` | 2.00 MB |
| [Windows Kernel Exploitation Tutorial Pool Feng Shui Overflow](papers/windows-kernel-exploit/Windows-Kernel-Exploitation-Tutorial-Pool-Feng-Shui-Overflow.pdf) | 论文 | `PDF` | 438 KB |
| [Windows SMEP Bypass: U=S](papers/windows-kernel-exploit/Windows-SMEP-Bypass-U-equals-S.pdf) | 论文 | `PDF` | 966 KB |

<a id="paper-win-edr"></a>
### Windows EDR 与恶意软件分析

> **主题**：EDR 遥测、PTE 内存取证、BYOVD、API Hook、Shellcode 检测  
> **目录**：[`papers/windows-edr-malware/`](papers/windows-edr-malware/) · **共 17 份**（33.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Back to the Whiteboard Memory Forensic Techniques (Slides)](papers/windows-edr-malware/Back-to-the-Whiteboard-Memory-Forensic-Techniques-slides.pdf) | Slides | `PDF` | 3.83 MB |
| [Back to the Whiteboard Memory Forensic Techniques](papers/windows-edr-malware/Back-to-the-Whiteboard-Memory-Forensic-Techniques.pdf) | 论文 | `PDF` | 3.15 MB |
| [BlueGuard Accelerated Host-Guest Introspection](papers/windows-edr-malware/BlueGuard-Accelerated-Host-Guest-Introspection.pdf) | 论文 | `PDF` | 764 KB |
| [DRAKVUF Scalability Fidelity Stealth Malware Analysis](papers/windows-edr-malware/DRAKVUF-Scalability-Fidelity-Stealth-Malware-Analysis.pdf) | 论文 | `PDF` | 2.56 MB |
| [Defeating EDR Evading Malware with Memory Forensics](papers/windows-edr-malware/Defeating-EDR-Evading-Malware-with-Memory-Forensics.pdf) | 论文 | `PDF` | 590 KB |
| [Forecasting Malware Capabilities From Cyber Attack Memory Images](papers/windows-edr-malware/Forecasting-Malware-Capabilities-From-Cyber-Attack-Memory-Images.pdf) | 论文 | `PDF` | 1.43 MB |
| [Forecasting Malware Capabilities Memory Images (Slides)](papers/windows-edr-malware/Forecasting-Malware-Capabilities-Memory-Images-slides.pdf) | Slides | `PDF` | 10.33 MB |
| [HookTracer API Hooks (Slides)](papers/windows-edr-malware/HookTracer-API-Hooks-slides.pdf) | Slides | `PDF` | 328 KB |
| [HookTracer Automated Accessible API Hooks Analysis](papers/windows-edr-malware/HookTracer-Automated-Accessible-API-Hooks-Analysis.pdf) | 论文 | `PDF` | 1.77 MB |
| [Kernel Driver mmap Handler Exploitation MWR](papers/windows-edr-malware/Kernel-Driver-mmap-Handler-Exploitation-MWR.pdf) | 论文 | `PDF` | 615 KB |
| [Provenance Tracing on Windows EDR Telemetry](papers/windows-edr-malware/Provenance-Tracing-on-Windows-EDR-Telemetry.pdf) | 论文 | `PDF` | 2.00 MB |
| [Real-Time Detection Windows Shellcode Injection Cross-Process W^X](papers/windows-edr-malware/Real-Time-Detection-Windows-Shellcode-Injection-Cross-Process-WX.pdf) | 论文 | `PDF` | 1.85 MB |
| [Unveiling BYOVD Threats Malware Use Abuse Kernel Drivers](papers/windows-edr-malware/Unveiling-BYOVD-Threats-Malware-Use-Abuse-Kernel-Drivers.pdf) | 论文 | `PDF` | 1.01 MB |
| [Unveiling BYOVD Threats (Slides)](papers/windows-edr-malware/Unveiling-BYOVD-Threats-slides.pdf) | Slides | `PDF` | 519 KB |
| [Windows Memory Forensics Hidden Injected Code PTE (Slides)](papers/windows-edr-malware/Windows-Memory-Forensics-Hidden-Injected-Code-PTE-slides.pdf) | Slides | `PDF` | 728 KB |
| [Windows Memory Forensics Hidden Injected Code Page Table Entries](papers/windows-edr-malware/Windows-Memory-Forensics-Hidden-Injected-Code-Page-Table-Entries.pdf) | 论文 | `PDF` | 819 KB |
| [Windows Memory Forensics Malicious Modifications Memory-Mapped Images](papers/windows-edr-malware/Windows-Memory-Forensics-Malicious-Modifications-Memory-Mapped-Images.pdf) | 论文 | `PDF` | 927 KB |

<a id="paper-memory-safety"></a>
### 内存安全与分配器

> **主题**：UAF、Heap Feng Shui、ptmalloc、Slab、内存损坏缓解  
> **目录**：[`papers/memory-safety-allocator/`](papers/memory-safety-allocator/) · **共 20 份**（19.9 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [AAHEG Automatic Advanced Heap Exploit Generation](papers/memory-safety-allocator/AAHEG-Automatic-Advanced-Heap-Exploit-Generation.pdf) | 论文 | `PDF` | 564 KB |
| [All Use-After-Free Vulnerabilities Are Not Created Equal: An Empirical Study on Their Characteristics and Detectability](papers/memory-safety-allocator/All-Use-After-Free-Vulnerabilities-Are-Not-Created-Equal.pdf) | 论文 | `PDF` | 684 KB |
| [Automatic Heap Layout Manipulation USENIX Sec 2018](papers/memory-safety-allocator/Automatic-Heap-Layout-Manipulation-USENIX-Sec-2018.pdf) | 论文 | `PDF` | 385 KB |
| [Automatic Heap Layout Manipulation for Exploitation](papers/memory-safety-allocator/Automatic-Heap-Layout-Manipulation-for-Exploitation.pdf) | 论文 | `PDF` | 368 KB |
| [Automatic Techniques Discover New Heap Exploitation Primitives](papers/memory-safety-allocator/Automatic-Techniques-Discover-New-Heap-Exploitation-Primitives.pdf) | 论文 | `PDF` | 1018 KB |
| [BlackHat USA 2010 Meer History of Memory Corruption Attacks (Whitepaper)](papers/memory-safety-allocator/BlackHat-USA-2010-Meer-History-of-Memory-Corruption-Attacks-wp.pdf) | 技术报告 | `PDF` | 3.79 MB |
| [The Slab Allocator: An Object-Caching Kernel Memory Allocator (Jeff Bonwick)](papers/memory-safety-allocator/Bonwick-Slab-Allocator.txt) | 论文 | `TXT` | 51 KB |
| [Cling: A Memory Allocator to Mitigate Dangling Pointers](papers/memory-safety-allocator/Cling-Memory-Allocator-Mitigate-Dangling-Pointers.pdf) | 论文 | `PDF` | 444 KB |
| [Defects-in-Depth: Analyzing the Integration of Effective Defenses against One-Day Exploits in Android Kernels](papers/memory-safety-allocator/Defects-in-Depth-Analyzing-Integration-of-Memory-Safety.pdf) | 论文 | `PDF` | 2.41 MB |
| [Defects-in-Depth: Artifact Appendix](papers/memory-safety-allocator/Defects-in-Depth-artifact-appendix.pdf) | Appendix | `PDF` | 323 KB |
| [Empirical Study on Use-After-Free Vulnerabilities Thesis](papers/memory-safety-allocator/Empirical-Study-on-Use-After-Free-Vulnerabilities-Thesis.pdf) | 学位论文 | `PDF` | 166 KB |
| [HeapHopper Bounded Model Checking Heap Implementation Security](papers/memory-safety-allocator/HeapHopper-Bounded-Model-Checking-Heap-Implementation-Security.pdf) | 论文 | `PDF` | 843 KB |
| [Heelan Automatic Heap Layout Manipulation USENIX18](papers/memory-safety-allocator/Heelan-Automatic-Heap-Layout-Manipulation-USENIX18.pdf) | 论文 | `PDF` | 535 KB |
| [MAZE: Towards Automated Heap Feng Shui (Slides)](papers/memory-safety-allocator/MAZE-Towards-Automated-Heap-Feng-Shui-slides.pdf) | Slides | `PDF` | 3.43 MB |
| [MAZE: Towards Automated Heap Feng Shui](papers/memory-safety-allocator/MAZE-Towards-Automated-Heap-Feng-Shui.pdf) | 论文 | `PDF` | 587 KB |
| [Melting the Flesh of PHP’s Memory Hardening](papers/memory-safety-allocator/Melting-Flesh-of-PHP-Memory-Hardening.pdf) | 论文 | `PDF` | 763 KB |
| [New Exploit Methods against Ptmalloc of GLIBC](papers/memory-safety-allocator/New-Exploit-Methods-against-Ptmalloc-of-GLIBC.pdf) | 论文 | `PDF` | 313 KB |
| [Practical Mitigations Memory Corruption Transient Execution Dissertation](papers/memory-safety-allocator/Practical-Mitigations-Memory-Corruption-Transient-Execution-Dissertation.pdf) | 学位论文 | `PDF` | 1.08 MB |
| [Preventing Exploits Against Memory Corruption Song Dissertation](papers/memory-safety-allocator/Preventing-Exploits-Against-Memory-Corruption-Song-Dissertation.pdf) | 学位论文 | `PDF` | 1.29 MB |
| [Dynamic storage allocation: A survey and critical review](papers/memory-safety-allocator/Wilson-Alloc-Survey-1995.pdf) | 论文 | `PDF` | 1007 KB |

<a id="paper-memory-systems"></a>
### 内存系统与数据中心内存

> **主题**：数据中心内存回收与 OS 内存管理  
> **目录**：[`papers/memory-systems/`](papers/memory-systems/) · **共 1 份**（1.3 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [MDK Rethinking Data Center Memory Reclamation OSDI26](papers/memory-systems/MDK-Rethinking-Data-Center-Memory-Reclamation-OSDI26.pdf) | 论文 | `PDF` | 1.26 MB |

<a id="paper-android-sec"></a>
### Android 与移动安全

> **主题**：GPU/系统服务 Fuzzing、沙箱逃逸、固件策略分析、内核补丁生态  
> **目录**：[`papers/android-mobile-security/`](papers/android-mobile-security/) · **共 14 份**（14.2 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [An Investigation of the Android Kernel Patch Ecosystem](papers/android-mobile-security/An-Investigation-of-the-Android-Kernel-Patch-Ecosystem.pdf) | 论文 | `PDF` | 1.46 MB |
| [BIGMAC: Fine-Grained Policy Analysis of Android Firmware](papers/android-mobile-security/BIGMAC-Fine-Grained-Policy-Analysis-Android-Firmware.pdf) | 论文 | `PDF` | 587 KB |
| [BIGMAC (Slides)](papers/android-mobile-security/BIGMAC-slides.pdf) | Slides | `PDF` | 2.16 MB |
| [The Droid is in the Details: Environment-aware Evasion of Android Sandboxes](papers/android-mobile-security/Droid-in-the-Details-Environment-aware-Evasion.pdf) | 论文 | `PDF` | 424 KB |
| [DroidScope Dynamic Android Malware Analysis](papers/android-mobile-security/DroidScope-Dynamic-Android-Malware-Analysis.pdf) | 论文 | `PDF` | 594 KB |
| [DroidScope: Seamlessly Reconstructing the OS and Dalvik Semantic Views for Dynamic Android Malware Analysis](papers/android-mobile-security/DroidScope-slides.pdf) | Slides | `PDF` | 523 KB |
| [DroidScraper: A Tool for Android In-Memory Object Recovery and Reconstruction](papers/android-mobile-security/DroidScraper-Android-In-Memory-Object-Recovery.pdf) | 论文 | `PDF` | 1.67 MB |
| [Moneta: Ex-Vivo GPU Driver Fuzzing by Recalling In-Vivo Execution States](papers/android-mobile-security/Moneta-Ex-Vivo-GPU-Driver-Fuzzing.pdf) | 论文 | `PDF` | 581 KB |
| [Moneta: Ex-Vivo GPU Driver Fuzzing (Slides / Extended)](papers/android-mobile-security/Moneta-slides-or-extended.pdf) | Slides | `PDF` | 1.97 MB |
| [NASS: Fuzzing All Native Android System Services with Interface Awareness and Coverage](papers/android-mobile-security/NASS-Fuzzing-All-Native-Android-System-Services.pdf) | 论文 | `PDF` | 1.82 MB |
| [NASS: Fuzzing All Native Android System Services (Artifact Appendix)](papers/android-mobile-security/NASS-artifact-appendix.pdf) | Appendix | `PDF` | 433 KB |
| [Practical Android Software Protection in the Wild](papers/android-mobile-security/Practical-Android-Software-Protection-in-the-Wild.pdf) | 论文 | `PDF` | 540 KB |
| [The Dark Side of Native Code on Android](papers/android-mobile-security/The-Dark-Side-of-Native-Code-on-Android.pdf) | 论文 | `PDF` | 582 KB |
| [The Doom of Device Drivers: Your Android Device (Most Likely) has N-Day Kernel Vulnerabilities](papers/android-mobile-security/The-Doom-of-Device-Drivers-Android.pdf) | 论文 | `PDF` | 1000 KB |

<a id="paper-virtualization"></a>
### 虚拟化与移动虚拟化

> **主题**：KVM/ARM、Cells、容器化 Android、机密计算、Hypervisor 测试  
> **目录**：[`papers/virtualization/`](papers/virtualization/) · **共 11 份**（9.3 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Bringing Confidential Computing to Android](papers/virtualization/Bringing-Confidential-Computing-to-Android.pdf) | 论文 | `PDF` | 675 KB |
| [Cells A Virtual Mobile Smartphone Architecture](papers/virtualization/Cells%20A%20Virtual%20Mobile%20Smartphone%20Architecture.pdf) | 论文 | `PDF` | 1.28 MB |
| [Ghost in the Android Shell Test oracle Hypervisor](papers/virtualization/Ghost-in-the-Android-Shell-Test-oracle-Hypervisor.pdf) | 论文 | `PDF` | 583 KB |
| [KVM/ARM Design Implementation Linux ARM Hypervisor](papers/virtualization/KVM-ARM-Design-Implementation-Linux-ARM-Hypervisor.pdf) | 论文 | `PDF` | 568 KB |
| [Mobile Virtualization Technologies](papers/virtualization/Mobile%20Virtualization%20Technologies.pdf) | 论文 | `PDF` | 483 KB |
| [Optimizing Design Implementation Linux ARM Hypervisor](papers/virtualization/Optimizing-Design-Implementation-Linux-ARM-Hypervisor.pdf) | 论文 | `PDF` | 394 KB |
| [Security of OS-level virtualization technologies](papers/virtualization/Security%20of%20OS-level%20virtualization%20technologies.pdf) | 论文 | `PDF` | 389 KB |
| [基于 Driver 命名空间的 Android 操作系统虚拟化设计与实现](papers/virtualization/%E5%9F%BA%E4%BA%8E%20Driver%20%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4%E7%9A%84%20Android%20%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E8%99%9A%E6%8B%9F%E5%8C%96%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0.pdf) | 论文 | `PDF` | 2.50 MB |
| [基于 LXC 的 Android 系统虚拟化技术](papers/virtualization/%E5%9F%BA%E4%BA%8E%20LXC%20%E7%9A%84%20Android%20%E7%B3%BB%E7%BB%9F%E8%99%9A%E6%8B%9F%E5%8C%96%E6%8A%80%E6%9C%AF.pdf) | 论文 | `PDF` | 403 KB |
| [移动平台 Android 操作系统虚拟化技术的实现](papers/virtualization/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0%20Android%20%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E8%99%9A%E6%8B%9F%E5%8C%96%E6%8A%80%E6%9C%AF%E7%9A%84%E5%AE%9E%E7%8E%B0.pdf) | 论文 | `PDF` | 865 KB |
| [移动虚拟化技术与 Android 安全（艾奇伟）](papers/virtualization/%E7%A7%BB%E5%8A%A8%E8%99%9A%E6%8B%9F%E5%8C%96%E6%8A%80%E6%9C%AF%E4%B8%8EAndroid%E5%AE%89%E5%85%A8_%E8%89%BE%E5%A5%87%E4%BC%9F.pdf) | 论文 | `PDF` | 1.30 MB |

<a id="paper-virt-slides"></a>
### 虚拟化 · 幻灯片与笔记

> **主题**：guest_memfd、pKVM + SMMUv3 Stage-2、Android 虚拟化资料汇总  
> **目录**：[`papers/virtualization/slides-notes/`](papers/virtualization/slides-notes/) · **共 5 份**（0.9 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Guestmemfd folio state page type](papers/virtualization/slides-notes/Guestmemfd%20folio%20state%20page_type.pdf) | 论文 | `PDF` | 103 KB |
| [LPC 2024 guestmemfd](papers/virtualization/slides-notes/LPC-2024-guestmemfd.pdf) | 论文 | `PDF` | 299 KB |
| [LPC 2026 KVM SMMUv3 Stage2 Sharing arm64 pKVM](papers/virtualization/slides-notes/LPC-2026-KVM-SMMUv3-Stage2-Sharing-arm64-pKVM.pdf) | 论文 | `PDF` | 476 KB |
| [VirtualAndroid · Android 虚拟化研究导览](papers/virtualization/slides-notes/VirtualAndroid-README.md) | 笔记 | `MD` | 40 B |
| [Android 虚拟化与容器化参考资料汇总](papers/virtualization/slides-notes/%E8%B5%84%E6%96%99%E6%B1%87%E6%80%BB.md) | 笔记 | `MD` | 1 KB |

<a id="paper-obfuscation"></a>
### 软件混淆与去混淆

> **主题**：虚拟化混淆反分析、JavaScript 虚拟化与 LLM 去混淆、相关专利  
> **目录**：[`papers/software-obfuscation/`](papers/software-obfuscation/) · **共 10 份**（9.7 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Automatic Simplification of Obfuscated JavaScript SERE2012](papers/software-obfuscation/Automatic-Simplification-of-Obfuscated-JavaScript-SERE2012.pdf) | 论文 | `PDF` | 763 KB |
| [CN108614960B · 基于前端字节码的 JavaScript 虚拟化保护方法](papers/software-obfuscation/CN108614960B-%E5%9F%BA%E4%BA%8E%E5%89%8D%E7%AB%AF%E5%AD%97%E8%8A%82%E7%A0%81%E7%9A%84JavaScript%E8%99%9A%E6%8B%9F%E5%8C%96%E4%BF%9D%E6%8A%A4%E6%96%B9%E6%B3%95.pdf) | 专利 | `PDF` | 773 KB |
| [Deobfuscation of Virtualization Obfuscated Software CCS11](papers/software-obfuscation/Deobfuscation-of-Virtualization-Obfuscated-Software-CCS11.pdf) | 论文 | `PDF` | 192 KB |
| [Hiding in Plain Site Detecting JavaScript Obfuscation IMC20](papers/software-obfuscation/Hiding-in-Plain-Site-Detecting-JavaScript-Obfuscation-IMC20.pdf) | 论文 | `PDF` | 706 KB |
| [JsDeObsBench Measuring Benchmarking LLMs for JavaScript Deobfuscation](papers/software-obfuscation/JsDeObsBench-Measuring-Benchmarking-LLMs-for-JavaScript-Deobfuscation.pdf) | 论文 | `PDF` | 1.61 MB |
| [Leveraging WebAssembly for Numerical JavaScript Code Virtualization](papers/software-obfuscation/Leveraging-WebAssembly-for-Numerical-JavaScript-Code-Virtualization.pdf) | 论文 | `PDF` | 2.87 MB |
| [SoK Automatic Deobfuscation of Virtualization protected Applications](papers/software-obfuscation/SoK-Automatic-Deobfuscation-of-Virtualization-protected-Applications.pdf) | 论文 | `PDF` | 629 KB |
| [Towards Static Analysis of Virtualization Obfuscated Binaries](papers/software-obfuscation/Towards-Static-Analysis-of-Virtualization-Obfuscated-Binaries.pdf) | 论文 | `PDF` | 284 KB |
| [具有时间多样性的 JavaScript 代码保护方法](papers/software-obfuscation/%E5%85%B7%E6%9C%89%E6%97%B6%E9%97%B4%E5%A4%9A%E6%A0%B7%E6%80%A7%E7%9A%84JavaScript%E4%BB%A3%E7%A0%81%E4%BF%9D%E6%8A%A4%E6%96%B9%E6%B3%95.pdf) | 论文 | `PDF` | 943 KB |
| [虚拟化混淆程序的指令提取方法](papers/software-obfuscation/%E8%99%9A%E6%8B%9F%E5%8C%96%E6%B7%B7%E6%B7%86%E7%A8%8B%E5%BA%8F%E7%9A%84%E6%8C%87%E4%BB%A4%E6%8F%90%E5%8F%96%E6%96%B9%E6%B3%95.pdf) | 论文 | `PDF` | 1.08 MB |

<a id="paper-network-fp"></a>
### 网络审查、指纹与 Bot 检测

> **主题**：GFW/QUIC/TLS 审查、代理指纹、V8 浏览器指纹、Bot 检测专利  
> **目录**：[`papers/network-censorship-fingerprint/`](papers/network-censorship-fingerprint/) · **共 23 份**（47.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Akamai Bot Manager Product Brief](papers/network-censorship-fingerprint/Akamai-Bot-Manager-Product-Brief.pdf) | 技术报告 | `PDF` | 768 KB |
| [Byte by Byte: Unmasking Browser Fingerprinting at the Function Level using V8 Bytecode Transformers](papers/network-censorship-fingerprint/Byte-by-Byte-Unmasking-Browser-Fingerprinting-V8-Bytecode.pdf) | 论文 | `PDF` | 1.06 MB |
| [CircumVolve: Automated Discovery of Censorship Evasion Strategies Using Large Language Models](papers/network-censorship-fingerprint/CircumVolve-Automated-Discovery-Censorship-Evasion-LLMs.pdf) | 论文 | `PDF` | 2.54 MB |
| [The Discriminative Power of Cross-layer RTTs in Fingerprinting Proxy Traffic](papers/network-censorship-fingerprint/Discriminative-Power-of-Cross-layer-RTTs-Proxy-Fingerprinting.pdf) | 论文 | `PDF` | 7.76 MB |
| [Exposing and Circumventing SNI-based QUIC Censorship of the Great Firewall of China](papers/network-censorship-fingerprint/Exposing-Circumventing-SNI-based-QUIC-Censorship-GFW.pdf) | 论文 | `PDF` | 629 KB |
| [FP-Inconsistent: Measurement and Analysis of Fingerprint Inconsistencies in Evasive Bot Traffic](papers/network-censorship-fingerprint/FP-Inconsistent-Fingerprint-Inconsistencies-Evasive-Bot-Traffic.pdf) | 论文 | `PDF` | 1.46 MB |
| [FPMON Empower Users Against Web Browser Fingerprinting](papers/network-censorship-fingerprint/FPMON-Empower-Users-Against-Web-Browser-Fingerprinting.pdf) | 论文 | `PDF` | 847 KB |
| [Fingerprinting Obfuscated Proxy Traffic (Preprint)](papers/network-censorship-fingerprint/Fingerprinting-Obfuscated-Proxy-Traffic-prepub.pdf) | Preprint | `PDF` | 5.74 MB |
| [Fingerprinting Obfuscated Proxy Traffic with Encapsulated TLS Handshakes](papers/network-censorship-fingerprint/Fingerprinting-Obfuscated-Proxy-Traffic.pdf) | 论文 | `PDF` | 6.00 MB |
| [GFWeb: Measuring the Great Firewall's Web Censorship at Scale (Preprint)](papers/network-censorship-fingerprint/GFWeb-Measuring-GFW-Web-Censorship-prepub.pdf) | Preprint | `PDF` | 1016 KB |
| [GFWeb: Measuring the Great Firewall's Web Censorship at Scale](papers/network-censorship-fingerprint/GFWeb-Measuring-GFW-Web-Censorship.pdf) | 论文 | `PDF` | 1.27 MB |
| [How China Detects and Blocks Shadowsocks](papers/network-censorship-fingerprint/How-China-Detects-and-Blocks-Shadowsocks.pdf) | 论文 | `PDF` | 3.62 MB |
| [How the Great Firewall of China Detects and Blocks Fully Encrypted Traffic](papers/network-censorship-fingerprint/How-GFW-Detects-Blocks-Fully-Encrypted-Traffic.pdf) | 论文 | `PDF` | 818 KB |
| [Large Scale Measurement Mitigation of Web Browser Fingerprinting](papers/network-censorship-fingerprint/Large-Scale-Measurement-Mitigation-of-Web-Browser-Fingerprinting.pdf) | 论文 | `PDF` | 1.72 MB |
| [QUIC SNI Censorship (Poster)](papers/network-censorship-fingerprint/QUIC-SNI-Censorship-poster.pdf) | Poster | `PDF` | 624 KB |
| [QUIC SNI Censorship (Slides)](papers/network-censorship-fingerprint/QUIC-SNI-Censorship-slides.pdf) | Slides | `PDF` | 2.56 MB |
| [The Matter of Heartbleed](papers/network-censorship-fingerprint/The-Matter-of-Heartbleed.pdf) | 论文 | `PDF` | 341 KB |
| [The use of TLS in Censorship Circumvention](papers/network-censorship-fingerprint/The-use-of-TLS-in-Censorship-Circumvention.pdf) | 论文 | `PDF` | 513 KB |
| [Tracking Without Borders WebViews Mobile Web Tracking](papers/network-censorship-fingerprint/Tracking-Without-Borders-WebViews-Mobile-Web-Tracking.pdf) | 论文 | `PDF` | 2.75 MB |
| [US11245722 CDN-Based Bot Detection Service Patent](papers/network-censorship-fingerprint/US11245722-CDN-Based-Bot-Detection-Service-Patent.pdf) | 专利 | `PDF` | 2.95 MB |
| [US12212598 Patent Bot CDN related](papers/network-censorship-fingerprint/US12212598-Patent-Bot-CDN-related.pdf) | 专利 | `PDF` | 863 KB |
| [Understanding Server-side Commercial Fingerprinting](papers/network-censorship-fingerprint/Understanding-Server-side-Commercial-Fingerprinting.pdf) | 论文 | `PDF` | 641 KB |
| [eu 17 Shuster Passive Fingerprinting Of HTTP2 Clients (Whitepaper)](papers/network-censorship-fingerprint/eu-17-Shuster-Passive-Fingerprinting-Of-HTTP2-Clients-wp.pdf) | 技术报告 | `PDF` | 833 KB |

<a id="paper-js-web"></a>
### JavaScript 与 Web 安全

> **主题**：JS 形式化语义、动态安全分析、现代 JS 完整性  
> **目录**：[`papers/javascript-web-security/`](papers/javascript-web-security/) · **共 4 份**（2.9 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Dynamic Security Analysis of JavaScript: Are We There Yet?](papers/javascript-web-security/Dynamic-Security-Analysis-of-JavaScript-Are-We-There-Yet.pdf) | 论文 | `PDF` | 579 KB |
| [The More Things Change, the More They Stay the Same: Integrity of Modern JavaScript](papers/javascript-web-security/Integrity-of-Modern-JavaScript-WWW2023.pdf) | 论文 | `PDF` | 725 KB |
| [JSSpecVis: A JavaScript Language Specification Visualization Tool](papers/javascript-web-security/JSSpecVis-JavaScript-Language-Specification-Visualization.pdf) | 论文 | `PDF` | 1.20 MB |
| [A tested semantics for getters, setters, and eval in JavaScript](papers/javascript-web-security/S5-Semantics-for-Getters-Setters-and-Eval-in-JavaScript.pdf) | 论文 | `PDF` | 414 KB |

<a id="paper-hardware"></a>
### 硬件 / IOMMU / PCIe 安全

> **主题**：恶意 PCIe 外设利用、Thunderclap DMA 攻击  
> **目录**：[`papers/hardware-iommu-pcie/`](papers/hardware-iommu-pcie/) · **共 2 份**（5.7 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Exploitation from malicious PCI express peripherals](papers/hardware-iommu-pcie/Exploitation-from-malicious-PCI-Express-peripherals.pdf) | 论文 | `PDF` | 4.68 MB |
| [Thunderclap: Exploring Vulnerabilities in Operating System IOMMU Protection via DMA from Untrustworthy Peripherals](papers/hardware-iommu-pcie/Thunderclap-IOMMU-DMA-from-Untrustworthy-Peripherals.pdf) | 论文 | `PDF` | 1.07 MB |

<a id="paper-apple"></a>
### Apple / macOS 安全

> **主题**：Apple Silicon 推测执行侧信道与 KASLR 绕过  
> **目录**：[`papers/apple-macos/`](papers/apple-macos/) · **共 1 份**（2.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [SysBumps: Exploiting Speculative Execution in System Calls for Breaking KASLR in macOS for Apple Silicon](papers/apple-macos/SysBumps-Speculative-Execution-Breaking-KASLR-macOS-Apple-Silicon.pdf) | 论文 | `PDF` | 2.13 MB |

<a id="paper-sc-zk"></a>
### 智能合约与零知识证明

> **主题**：智能合约 Fuzzing、符号执行、ZK 电路流水线测试  
> **目录**：[`papers/smart-contract-zk/`](papers/smart-contract-zk/) · **共 5 份**（9.2 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Fuzzing Processing Pipelines for Zero-Knowledge Circuits](papers/smart-contract-zk/Fuzzing-Processing-Pipelines-for-Zero-Knowledge-Circuits.pdf) | 论文 | `PDF` | 690 KB |
| [ItyFuzz Snapshot-Based Fuzzer for Smart Contract](papers/smart-contract-zk/ItyFuzz-Snapshot-Based-Fuzzer-for-Smart-Contract.pdf) | 论文 | `PDF` | 3.04 MB |
| [SmarTest Hunting Vulnerable Transaction Sequences](papers/smart-contract-zk/SmarTest-Hunting-Vulnerable-Transaction-Sequences.pdf) | 论文 | `PDF` | 2.27 MB |
| [SmarTest: Hunting Vulnerable Transaction Sequences (Preprint / Extended)](papers/smart-contract-zk/SmarTest-prepub-or-extended.pdf) | Preprint | `PDF` | 2.08 MB |
| [SmarTest (Slides)](papers/smart-contract-zk/SmarTest-slides.pdf) | Slides | `PDF` | 1.12 MB |

<a id="paper-sys-verify"></a>
### 系统软件形式化验证

> **主题**：分离逻辑与系统级 C 代码验证  
> **目录**：[`papers/systems-verification/`](papers/systems-verification/) · **共 1 份**（0.7 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [CN Verifying Systems C Code Separation Logic](papers/systems-verification/CN-Verifying-Systems-C-Code-Separation-Logic.pdf) | 论文 | `PDF` | 694 KB |

<a id="paper-vuln-reports"></a>
### 漏洞研究与产业报告

> **主题**：0day 漏洞生命周期与产业分析报告 (RAND)  
> **目录**：[`papers/vuln-research-reports/`](papers/vuln-research-reports/) · **共 1 份**（1.6 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Zero Days Thousands of Nights RAND](papers/vuln-research-reports/Zero-Days-Thousands-of-Nights-RAND.pdf) | 技术报告 | `PDF` | 1.65 MB |
