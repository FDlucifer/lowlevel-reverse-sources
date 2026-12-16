<a id="top"></a>

# 电子书与架构规范索引（Ebooks）

[← 返回主索引](../README.md) · [切换到论文板块 →](../papers/README.md)

> 本目录收录 **76 份**电子书与官方架构规范，合计 **3.05 GiB**（其中 **21 份 `>= 50 MiB`** 使用 Git LFS 托管，其余 55 份走普通 Git）。

## 专题导航

| 专题分类 | 子目录 | 数量 | 体积 | 核心关键词 |
| :--- | :--- | :---: | ---: | :--- |
| [Android · 系统与内核](#ebook-android-internals) | [`android/system-internals/`](android/system-internals/) | 10 | 897.2 MB | AOSP、HAL、内核设计、驱动移植、ART/Dalvik 虚拟机 |
| [Android · 安全与逆向](#ebook-android-security) | [`android/security-reverse/`](android/security-reverse/) | 5 | 166.9 MB | 逆向反编译、恶意软件分析、用户态/内核态 Fuzzing |
| [Android · 应用开发](#ebook-android-dev) | [`android/app-development/`](android/app-development/) | 6 | 446.8 MB | 应用实战、进阶编程、IOIO 硬件外设 |
| [Linux 系统与内核](#ebook-linux-systems) | [`linux-systems/`](linux-systems/) | 7 | 394.0 MB | BPF/eBPF、内核调试、内存管理、网络栈、SELinux、并发 |
| [Windows 安全与内核机制](#ebook-windows-security) | [`windows-security/`](windows-security/) | 4 | 72.5 MB | EDR 对抗、Rootkit/Bootkit、安全认证、杀软逆向 |
| [Apple / macOS / iOS](#ebook-apple) | [`apple-macos-ios/`](apple-macos-ios/) | 5 | 94.0 MB | Apple 平台安全、XNU 内核态、macOS 恶意软件攻防 |
| [二进制分析与漏洞研究](#ebook-binary-vuln) | [`binary-vuln-research/`](binary-vuln-research/) | 5 | 75.9 MB | 内核利用、调试器实现、glibc 堆利用、二进制插桩 |
| [软件保护与代码虚拟化](#ebook-software-protection) | [`software-protection/`](software-protection/) | 3 | 246.1 MB | 代码混淆、代码虚拟化、反混淆与自动化分析 |
| [恶意软件攻防与检测工程](#ebook-malware) | [`malware-offense-defense/`](malware-offense-defense/) | 8 | 226.1 MB | 红队免杀、恶意软件开发、威胁检测、SOC/蓝队 |
| [虚拟化技术](#ebook-virtualization) | [`virtualization/`](virtualization/) | 3 | 18.5 MB | QEMU/KVM 源码、crosvm、硬件/软件虚拟化支持 |
| [硬件 / FPGA / 嵌入式](#ebook-hardware) | [`hardware-fpga/`](hardware-fpga/) | 5 | 162.5 MB | FPGA/SystemVerilog、PCIe、ARM 汇编、MCU 利用 |
| [ARM 官方架构规范](#ebook-arm-specs) | [`hardware-fpga/arm-specs/`](hardware-fpga/arm-specs/) | 2 | 14.8 MB | GIC 中断控制器规范、SMMU 架构规范 |
| [编译器与解释器](#ebook-compilers) | [`compilers-interpreters/`](compilers-interpreters/) | 3 | 182.2 MB | 编译器设计、解释器实现、SICP (JavaScript 版) |
| [网络协议与密码学](#ebook-network-crypto) | [`network-crypto/`](network-crypto/) | 5 | 57.2 MB | TLS/PKI、浏览器网络性能、现代密码学、零知识证明 |
| [文化杂项](#ebook-culture) | [`culture-misc/`](culture-misc/) | 1 | 35.1 MB | 非技术文化读物 |
| [小说](#ebook-novel) | [`novel/`](novel/) | 4 | 31.6 MB | 文学与译本读物 |

---

<a id="ebook-android-internals"></a>
### Android · 系统与内核

> **主题**：AOSP、HAL、内核设计、驱动移植、ART/Dalvik 虚拟机  
> **目录**：[`ebooks/android/system-internals/`](android/system-internals/) · **共 10 份**（897.2 MB · 含 `6` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Android 底层驱动分析和移植](android/system-internals/Android%E5%BA%95%E5%B1%82%E9%A9%B1%E5%8A%A8%E5%88%86%E6%9E%90%E5%92%8C%E7%A7%BB%E6%A4%8D%20%28%E9%AB%98%E9%87%91%E6%98%8C%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | 高金昌 | `EPUB` | 6.76 MB |
| [Android 系统移植和驱动开发](android/system-internals/Android%E7%B3%BB%E7%BB%9F%E7%A7%BB%E6%A4%8D%E5%92%8C%E9%A9%B1%E5%8A%A8%E5%BC%80%E5%8F%91%20%28Unknown%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | — | `PDF` | 7.11 MB |
| [Android 系统级深入开发——移植与调试](android/system-internals/Android%E7%B3%BB%E7%BB%9F%E7%BA%A7%E6%B7%B1%E5%85%A5%E5%BC%80%E5%8F%91%E2%80%94%E7%A7%BB%E6%A4%8D%E4%B8%8E%E8%B0%83%E8%AF%95.pdf) | — | `PDF` | 65.30 MB · `LFS` |
| [Android 系统编程：移植、定制和调试（Android HAL）](android/system-internals/Android%E7%B3%BB%E7%BB%9F%E7%BC%96%E7%A8%8B%E7%A7%BB%E6%A4%8D%E3%80%81%E5%AE%9A%E5%88%B6%E5%92%8C%E8%B0%83%E8%AF%95%28Android%20HAL%20-%20Android%20System%20Programming%20Porting%2C%20customizing%2C%20and%20debugging%20Android%20HAL%29%20%28%E4%BD%9A%E5%90%8D%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | — | `EPUB` | 6.85 MB |
| [深入理解 Android 卷 I](android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%20%E5%8D%B7I.pdf) | — | `PDF` | 39.97 MB |
| [深入理解 Android 卷 II](android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%20%E5%8D%B7II%20%28%E9%9D%9E%E9%AB%98%E6%B8%85%29.pdf) | 非高清版 | `PDF` | 175.2 MB · `LFS` |
| [深入理解 Android 卷 III](android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%20%E5%8D%B7III.pdf) | — | `PDF` | 264.3 MB · `LFS` |
| [深入理解 Android 内核设计思想（上·第 2 版）](android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%E5%86%85%E6%A0%B8%E8%AE%BE%E8%AE%A1%E6%80%9D%E6%83%B3%20%E4%B8%8A%20%E7%AC%AC2%E7%89%88%20%28%E6%9E%97%E5%AD%A6%E6%A3%AE%E8%91%97%29%20%28Z-Library%29.pdf) | 林学森 | `PDF` | 124.4 MB · `LFS` |
| [深入理解 Android 内核设计思想（下·第 2 版）](android/system-internals/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Android%E5%86%85%E6%A0%B8%E8%AE%BE%E8%AE%A1%E6%80%9D%E6%83%B3%20%E4%B8%8B%20%E7%AC%AC2%E7%89%88%20%28Pdg2Pic%2C%20%E6%9E%97%E5%AD%A6%E6%A3%AE%E8%91%97%29%20%28Z-Library%29.pdf) | 林学森 | `PDF` | 76.08 MB · `LFS` |
| [深入解析 Android 虚拟机（带书签高清版）](android/system-internals/%E9%92%9F%E4%B8%96%E7%A4%BC-%E6%B7%B1%E5%85%A5%E8%A7%A3%E6%9E%90ANDROID%E8%99%9A%E6%8B%9F%E6%9C%BA%28%E5%B8%A6%E4%B9%A6%E7%AD%BE%E5%AE%8C%E6%95%B4%E9%AB%98%E6%B8%85%E7%89%88%29.pdf) | 钟世礼 | `PDF` | 131.2 MB · `LFS` |

<a id="ebook-android-security"></a>
### Android · 安全与逆向

> **主题**：逆向反编译、恶意软件分析、用户态/内核态 Fuzzing  
> **目录**：[`ebooks/android/security-reverse/`](android/security-reverse/) · **共 5 份**（166.9 MB · 含 `1` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Android 安全笔记](android/security-reverse/Android%20%E5%AE%89%E5%85%A8%E7%AC%94%E8%AE%B0%EF%BC%88JnuSimba%EF%BC%89%20%28it-ebooks%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | JnuSimba | `EPUB` | 9.89 MB |
| [Android 系统安全和反编译实战](android/security-reverse/Android%E7%B3%BB%E7%BB%9F%E5%AE%89%E5%85%A8%E5%92%8C%E5%8F%8D%E7%BC%96%E8%AF%91%E5%AE%9E%E6%88%98-%E6%9D%A8%E5%B3%BB%20%28%E6%9D%A8%E5%B3%BB%29%20%28Z-Library%29.pdf) | 杨峻 | `PDF` | 5.93 MB |
| [Android 软件安全与逆向分析](android/security-reverse/Android%E8%BD%AF%E4%BB%B6%E5%AE%89%E5%85%A8%E4%B8%8E%E9%80%86%E5%90%91%E5%88%86%E6%9E%90%20%28%E4%B8%B0%E7%94%9F%E5%BC%BA%E7%BC%96%29%20%28Z-Library%29.pdf) | 丰生强 | `PDF` | 97.75 MB · `LFS` |
| [Fuzzing Android: Finding Vulnerabilities in Userspace and the Kernel](android/security-reverse/Fuzzing%20Android%20Finding%20Vulnerabilities%20in%20Userspace%20and%20the%20Kernel%20%28Hamzeh%20Zawawy%2C%20Eugene%20Rodionov.%20Xuan%20Xing%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Hamzeh Zawawy, Eugene Rodionov, Xuan Xing et al. | `EPUB` | 27.96 MB |
| [The Android Malware Handbook: Detection and Analysis by Human and Machine](android/security-reverse/The%20Android%20Malware%20Handbook%20Detection%20and%20Analysis%20by%20Human%20and%20Machine%20%28Qian%20Han%2C%20Sai%20Deep%20Tetali%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Qian Han, Sai Deep Tetali et al. | `EPUB` | 25.34 MB |

<a id="ebook-android-dev"></a>
### Android · 应用开发

> **主题**：应用实战、进阶编程、IOIO 硬件外设  
> **目录**：[`ebooks/android/app-development/`](android/app-development/) · **共 6 份**（446.8 MB · 含 `5` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Android 学习精要](android/app-development/Android%E5%AD%A6%E4%B9%A0%E7%B2%BE%E8%A6%81%20%28%E9%AB%98%E6%B4%AA%E5%B2%A9%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 高洪岩 | `PDF` | 69.59 MB · `LFS` |
| [Android 开发应用实战详解](android/app-development/Android%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E5%AE%9E%E6%88%98%E8%AF%A6%E8%A7%A3.pdf) | — | `PDF` | 114.3 MB · `LFS` |
| [Android 高级编程](android/app-development/Android%E9%AB%98%E7%BA%A7%E7%BC%96%E7%A8%8B.pdf) | — | `PDF` | 45.18 MB |
| [Android 高级进阶](android/app-development/Android%E9%AB%98%E7%BA%A7%E8%BF%9B%E9%98%B6.pdf) | — | `PDF` | 66.01 MB · `LFS` |
| [Making Android Accessories with IOIO](android/app-development/Makeing_Android_Accessories_with_IOIO.pdf) | — | `PDF` | 53.09 MB · `LFS` |
| [Android 从入门到精通](android/app-development/%5BAndroid%E4%BB%8E%E5%85%A5%E9%97%A8%E5%88%B0%E7%B2%BE%E9%80%9A%5D.%E5%AD%99%E6%9B%B4%E6%96%B0%E7%AD%89.pdf) | 孙更新 等 | `PDF` | 98.61 MB · `LFS` |

<a id="ebook-linux-systems"></a>
### Linux 系统与内核

> **主题**：BPF/eBPF、内核调试、内存管理、网络栈、SELinux、并发  
> **目录**：[`ebooks/linux-systems/`](linux-systems/) · **共 7 份**（394.0 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [BPF 之巅：洞悉 Linux 系统和应用性能](linux-systems/BPF%E4%B9%8B%E5%B7%85%20%E6%B4%9E%E6%82%89Linux%E7%B3%BB%E7%BB%9F%E5%92%8C%E5%BA%94%E7%94%A8%E6%80%A7%E8%83%BD%20%28Brendan%20Gregg%20%E5%AD%99%E5%AE%87%E8%81%AA%20%E5%90%95%E5%AE%8F%E5%88%A9%20%E5%88%98%E6%99%93%E8%88%9F%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Brendan Gregg（孙宇聪 等译） | `PDF` | 114.3 MB · `LFS` |
| [Is Parallel Programming Hard, And, If So, What Can You Do About It? (perfbook 2026.06.21a)](linux-systems/Is-Parallel-Programming-Hard-perfbook-2026.06.21a.pdf) | — | `PDF` | 9.35 MB |
| [Linux Kernel Debugging](linux-systems/Linux%20Kernel%20Debugging%20Leverage%20open%20source%20tools%20and%20advanced%20techniques%20to%20debug%20Linux%20kernel%20or%20module%20issues%20%28Kaiwan%20N%20Billimoria%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Kaiwan N. Billimoria | `EPUB` | 46.92 MB |
| [The Linux Memory Manager](linux-systems/The%20Linux%20Memory%20Manager%20%28Lorenzo%20Stoakes%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Lorenzo Stoakes | `PDF` | 8.12 MB |
| [The SELinux Notebook](linux-systems/The-SELinux-Notebook.pdf) | — | `PDF` | 2.01 MB |
| [多处理器编程的艺术](linux-systems/%E5%A4%9A%E5%A4%84%E7%90%86%E5%99%A8%E7%BC%96%E7%A8%8B%E7%9A%84%E8%89%BA%E6%9C%AF%20%28%EF%BC%88%E7%BE%8E%EF%BC%89%E5%B8%83%E6%9C%97%E5%A4%A7%E5%AD%A6%EF%BC%8C%EF%BC%88%E4%BB%A5%EF%BC%89%E7%89%B9%E6%8B%89%E7%BB%B4%E5%A4%AB%E5%A4%A7%E5%AD%A6%E8%91%97%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | （美）布朗大学 / （以）特拉维夫大学 | `PDF` | 43.84 MB |
| [深入理解 Linux 网络：修炼底层内功，掌握高性能原理](linux-systems/%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3Linux%E7%BD%91%E7%BB%9C%E4%BF%AE%E7%82%BC%E5%BA%95%E5%B1%82%E5%86%85%E5%8A%9F%2C%E6%8E%8C%E6%8F%A1%E9%AB%98%E6%80%A7%E8%83%BD%E5%8E%9F%E7%90%86%20%28%E5%BC%A0%E5%BD%A6%E9%A3%9E%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 张彦飞 | `PDF` | 169.5 MB · `LFS` |

<a id="ebook-windows-security"></a>
### Windows 安全与内核机制

> **主题**：EDR 对抗、Rootkit/Bootkit、安全认证、杀软逆向  
> **目录**：[`ebooks/windows-security/`](windows-security/) · **共 4 份**（72.5 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Evading EDR: The Definitive Guide to Defeating Endpoint Detection Systems](windows-security/Evading%20EDR%20The%20Definitive%20Guide%20to%20Defeating%20Endpoint%20Detection%20Systems%20%28Matt%20Hand%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Matt Hand | `PDF` | 13.42 MB |
| [Rootkits and Bootkits: Reversing Modern Malware and Next Generation Threats](windows-security/Rootkits%20and%20Bootkits%20Reversing%20Modern%20Malware%20and%20Next%20Generation%20Threats%20%28Matrosov%2C%20Alex%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Alex Matrosov | `EPUB` | 26.01 MB |
| [The Antivirus Hacker's Handbook](windows-security/The%20Antivirus%20Hackers%20Handbook%20%28Bachaalany%2C%20Elias%20Koret%2C%20Joxean%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Joxean Koret, Elias Bachaalany | `PDF` | 10.00 MB |
| [Windows Security Internals: A Deep Dive into Windows Authentication, Authorization, and Auditing](windows-security/Windows%20Security%20Internals%20A%20Deep%20Dive%20into%20Windows%20Authentication%2C%20Authorization%2C%20and%20Auditing%20%28James%20Forshaw%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | James Forshaw | `PDF` | 23.05 MB |

<a id="ebook-apple"></a>
### Apple / macOS / iOS

> **主题**：Apple 平台安全、XNU 内核态、macOS 恶意软件攻防  
> **目录**：[`ebooks/apple-macos-ios/`](apple-macos-ios/) · **共 5 份**（94.0 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Apple Platform Security](apple-macos-ios/Apple%20Platform%20Security%20%28Apple%20Inc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Apple Inc. | `PDF` | 2.29 MB |
| [*OS Internals (macOS & iOS Internals, 2nd Ed.), Vol. II: Kernel Mode](apple-macos-ios/OS%20Internals%20%28MacOS%20and%20iOS%20Internals%2C%202nd%20Edition%29%2C%20Volume%20II%20Kernel%20Mode%20%28Jonathan%20Levin%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Jonathan Levin | `PDF` | 23.67 MB |
| [*OS Internals, Vol. III: Security & Insecurity](apple-macos-ios/OS%20Internals%2C%20Volume%20III%20Security%20%20Insecurity%20%28Jonathan%20Levin%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Jonathan Levin | `PDF` | 49.90 MB |
| [The Art of Mac Malware, Vol. 1: The Guide to Analyzing Malicious Software](apple-macos-ios/The%20Art%20of%20Mac%20Malware%2C%20Volume%201%20The%20Guide%20to%20Analyzing%20Malicious%20Software%20%28Patrick%20Wardle%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Patrick Wardle | `PDF` | 13.52 MB |
| [The Art of Mac Malware, Vol. 2: Detecting Malicious Software](apple-macos-ios/The%20Art%20of%20Mac%20Malware%2C%20Volume%202%20Detecting%20Malicious%20Software%20%28Patrick%20Wardle%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Patrick Wardle | `EPUB` | 4.61 MB |

<a id="ebook-binary-vuln"></a>
### 二进制分析与漏洞研究

> **主题**：内核利用、调试器实现、glibc 堆利用、二进制插桩  
> **目录**：[`ebooks/binary-vuln-research/`](binary-vuln-research/) · **共 5 份**（75.9 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [A Guide to Kernel Exploitation: Attacking the Core](binary-vuln-research/A-Guide-to-Kernel-Exploitation-Attacking-the-Core.pdf) | — | `PDF` | 5.21 MB |
| [Building a Debugger: Write a Native x64 Debugger from Scratch](binary-vuln-research/Building%20a%20Debugger%20%28Sy%20Brand%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Sy Brand | `EPUB` | 19.43 MB |
| [From Day Zero to Zero Day: A Hands-On Guide to Vulnerability Research](binary-vuln-research/From%20Day%20Zero%20to%20Zero%20Day%20A%20Hands-On%20Guide%20to%20Vulnerability%20Research%20%28Eugene%20Lim%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Eugene Lim | `PDF` | 31.57 MB |
| [Heap Exploitation (glibc)](binary-vuln-research/Heap-Exploitation-glibc.pdf) | — | `PDF` | 774 KB |
| [Practical Binary Analysis: Build Your Own Linux Tools for Binary Instrumentation, Analysis, and Disassembly](binary-vuln-research/Practical%20binary%20analysis%20build%20your%20own%20Linux%20tools%20for%20binary%20instrumentation%2C%20analysis%2C%20and%20disassembly%20%28Dennis%20Andriesse%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Dennis Andriesse | `EPUB` | 18.89 MB |

<a id="ebook-software-protection"></a>
### 软件保护与代码虚拟化

> **主题**：代码混淆、代码虚拟化、反混淆与自动化分析  
> **目录**：[`ebooks/software-protection/`](software-protection/) · **共 3 份**（246.1 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Surreptitious Software（软件加密与解密）](software-protection/Surreptitious-Software-%E8%BD%AF%E4%BB%B6%E5%8A%A0%E5%AF%86%E4%B8%8E%E8%A7%A3%E5%AF%86-Collberg.pdf) | Collberg | `PDF` | 65.07 MB · `LFS` |
| [代码虚拟与自动化分析](software-protection/%E4%BB%A3%E7%A0%81%E8%99%9A%E6%8B%9F%E4%B8%8E%E8%87%AA%E5%8A%A8%E5%8C%96%E5%88%86%E6%9E%90%20%28%E7%AB%A0%E7%AB%8B%E6%98%A5%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 章立春 | `PDF` | 148.3 MB · `LFS` |
| [软件保护技术](software-protection/%E8%BD%AF%E4%BB%B6%E4%BF%9D%E6%8A%A4%E6%8A%80%E6%9C%AF%20%28%E7%8E%8B%E5%BB%BA%E6%B0%91%EF%BC%8C%E7%8E%8B%E6%9C%9D%E5%9D%A4%EF%BC%8C%E4%BD%99%E5%BF%97%E4%BC%9F%E7%BC%96%E8%91%97%2C%20Jianmin%20Wang%2C%20Chaokun%20Wang%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | 王建民、王朝坤、余志伟 | `PDF` | 32.78 MB |

<a id="ebook-malware"></a>
### 恶意软件攻防与检测工程

> **主题**：红队免杀、恶意软件开发、威胁检测、SOC/蓝队  
> **目录**：[`ebooks/malware-offense-defense/`](malware-offense-defense/) · **共 8 份**（226.1 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Blue Team Handbook: SOC, SIEM, and Threat Hunting](malware-offense-defense/Blue%20Team%20Handbook%20SOC%2C%20SIEM%2C%20and%20Threat%20Hunting%20%28for%20Raymond%20Rhine%29%20%28Don%20Murdoch%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Don Murdoch | `EPUB` | 11.15 MB |
| [Cyberjutsu: Cybersecurity for the Modern Ninja](malware-offense-defense/Cyberjutsu%20Cybersecurity%20for%20the%20Modern%20Ninja%20%28Ben%20McCarty%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Ben McCarty | `EPUB` | 6.45 MB |
| [Evasion Engineering: Building Custom Red Team Tools for Modern Defenses](malware-offense-defense/Evasion%20Engineering%20Building%20Custom%20Red%20Team%20Tools%20for%20Modern%20Defenses%20%28Dennis%20Chow%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Dennis Chow | `EPUB` | 34.96 MB |
| [Evasive Malware: A Field Guide to Detecting, Analyzing, and Defeating Advanced Threats](malware-offense-defense/Evasive%20Malware%20%20A%20Field%20Guide%20to%20Detecting%2C%20Analyzing%2C%20and%20Defeating%20Advanced%20Threats%20%28Kyle%20Cucci%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Kyle Cucci | `EPUB` | 60.04 MB · `LFS` |
| [Malware Development for Ethical Hackers](malware-offense-defense/Malware%20Development%20for%20Ethical%20Hackers.pdf) | — | `PDF` | 51.55 MB · `LFS` |
| [Malware Analysis and Detection Engineering](malware-offense-defense/Malware-Analysis-and-Detection-Engineering.pdf) | — | `PDF` | 18.90 MB |
| [Practical Threat Detection Engineering](malware-offense-defense/Practical%20Threat%20Detection%20Engineering.pdf) | — | `PDF` | 8.07 MB |
| [The Reign of Botnets: Defending Against Abuses, Bots and Fraud on the Internet](malware-offense-defense/The%20Reign%20of%20Botnets%20Defending%20Against%20Abuses%2C%20Bots%20and%20Fraud%20on%20the%20Internet%20%28--%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | — | `EPUB` | 34.95 MB |

<a id="ebook-virtualization"></a>
### 虚拟化技术

> **主题**：QEMU/KVM 源码、crosvm、硬件/软件虚拟化支持  
> **目录**：[`ebooks/virtualization/`](virtualization/) · **共 3 份**（18.5 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [The Book of crosvm](virtualization/Book%20of%20crosvm.pdf) | — | `PDF` | 2.31 MB |
| [Hardware and Software Support for Virtualization](virtualization/Hardware%20and%20Software%20Support%20for%20Virtualization.pdf) | — | `PDF` | 1.60 MB |
| [QEMU/KVM 源码解析与应用](virtualization/QEMUKVM%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90%E4%B8%8E%E5%BA%94%E7%94%A8%20%28%E6%9D%8E%E5%BC%BA%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | 李强 | `EPUB` | 14.60 MB |

<a id="ebook-hardware"></a>
### 硬件 / FPGA / 嵌入式

> **主题**：FPGA/SystemVerilog、PCIe、ARM 汇编、MCU 利用  
> **目录**：[`ebooks/hardware-fpga/`](hardware-fpga/) · **共 5 份**（162.5 MB · 含 `1` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Advanced FPGA Design: Architecture, Implementation, and Optimization](hardware-fpga/Advanced%20FPGA%20Design%20Architecture%2C%20Implementation%2C%20and%20Optimization.pdf) | — | `PDF` | 6.24 MB |
| [FPGA Prototyping by SystemVerilog Examples](hardware-fpga/FPGA%20Prototyping%20by%20SystemVerilog%20Examples%20%28Pong%20P.%20Chu%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Pong P. Chu | `EPUB` | 25.57 MB |
| [Microcontroller Exploits](hardware-fpga/Microcontroller%20Exploits%20%28Travis%20Goodspeed%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Travis Goodspeed | `EPUB` | 62.97 MB · `LFS` |
| [PCI Express 体系结构导读](hardware-fpga/PCI%20Express%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84%E5%AF%BC%E8%AF%BB%20%28%E7%8E%8B%E9%BD%90%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | 王齐 | `EPUB` | 30.50 MB |
| [The Art of ARM Assembly, Volume 1](hardware-fpga/The-Art-of-ARM-Assembly-Volume-1.pdf) | — | `PDF` | 37.27 MB |

<a id="ebook-arm-specs"></a>
### ARM 官方架构规范

> **主题**：GIC 中断控制器规范、SMMU 架构规范  
> **目录**：[`ebooks/hardware-fpga/arm-specs/`](hardware-fpga/arm-specs/) · **共 2 份**（14.8 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [ARM GIC Architecture Specification (IHI 0069H.b)](hardware-fpga/arm-specs/IHI0069H_b_gic_architecture_specification.pdf) | ARM 官方规范 | `PDF` | 9.48 MB |
| [ARM System Memory Management Unit Architecture Specification (IHI 0070H.a)](hardware-fpga/arm-specs/IHI0070H_a-System_Memory_Management_Unit_Architecture_Specification.pdf) | ARM 官方规范 | `PDF` | 5.31 MB |

<a id="ebook-compilers"></a>
### 编译器与解释器

> **主题**：编译器设计、解释器实现、SICP (JavaScript 版)  
> **目录**：[`ebooks/compilers-interpreters/`](compilers-interpreters/) · **共 3 份**（182.2 MB · 含 `2` 份 LFS 大文件） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Crafting Interpreters](compilers-interpreters/Crafting%20Interpreters%20%28Robert%20Nystrom%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Robert Nystrom | `EPUB` | 5.95 MB |
| [编译器设计（第 2 版）](compilers-interpreters/%E7%BC%96%E8%AF%91%E5%99%A8%E8%AE%BE%E8%AE%A1%20%E7%AC%AC2%E7%89%88%20%28%E4%BD%9C%E8%80%85%EF%BC%9A%20%5B%E7%BE%8E%5D%20Keith%20D.%20Cooper%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Keith D. Cooper et al. | `PDF` | 97.46 MB · `LFS` |
| [计算机程序的构造和解释（SICP · JavaScript 版）](compilers-interpreters/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A8%8B%E5%BA%8F%E7%9A%84%E6%9E%84%E9%80%A0%E5%92%8C%E8%A7%A3%E9%87%8A%EF%BC%88JavaScript%E7%89%88%EF%BC%89%20%28%5B%E7%BE%8E%5D%E5%93%88%E7%BD%97%E5%BE%B7%C2%B7%E9%98%BF%E8%B4%9D%E5%B0%94%E6%A3%AE%2C%20%5B%E7%BE%8E%5D%E6%9D%B0%E6%8B%89%E5%B0%94%E5%BE%B7%C2%B7%E6%9D%B0%E4%BC%8A%C2%B7%E8%90%A8%E6%96%AF%E6%9B%BC%2C%20%5B%E5%BE%B7%5D%E9%A9%AC%E4%B8%81%C2%B7%E4%BA%A8%E8%8C%A8%20etc.%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Harold Abelson, Gerald Jay Sussman 等 | `PDF` | 78.75 MB · `LFS` |

<a id="ebook-network-crypto"></a>
### 网络协议与密码学

> **主题**：TLS/PKI、浏览器网络性能、现代密码学、零知识证明  
> **目录**：[`ebooks/network-crypto/`](network-crypto/) · **共 5 份**（57.2 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Bulletproof TLS and PKI (2nd Edition)](network-crypto/Bulletproof%20TLS%20and%20PKI%2C%20Second%20Edition%20Understanding%20and%20Deploying%20SSLTLS%20and%20PKI%20to%20Secure%20Servers%20and%20Web%20Applications%20%28Ivan%20Ristic%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | Ivan Ristic | `PDF` | 7.99 MB |
| [High Performance Browser Networking](network-crypto/High%20Performance%20Browser%20Networking%20What%20every%20web%20developer%20should%20know%20about%20networking%20and%20web%20performance%20%28Ilya%20Grigorik%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | Ilya Grigorik | `EPUB` | 10.89 MB |
| [Proofs, Arguments, and Zero-Knowledge](network-crypto/Proofs%20Arguments%20and%20Zero-Knowledge%20%28Justin%20Thaler%29.pdf) | Justin Thaler | `PDF` | 5.13 MB |
| [Real-World Cryptography](network-crypto/Real-World%20Cryptography%20%28David%20Wong%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | David Wong | `EPUB` | 21.73 MB |
| [精通比特币（第 2 版）](network-crypto/%E3%80%8A%E7%B2%BE%E9%80%9A%E6%AF%94%E7%89%B9%E5%B8%81%E3%80%8B%E7%AC%AC%E4%BA%8C%E7%89%88%20%28wizardforcel%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | wizardforcel 译 | `EPUB` | 11.43 MB |

<a id="ebook-culture"></a>
### 文化杂项

> **主题**：非技术文化读物  
> **目录**：[`ebooks/culture-misc/`](culture-misc/) · **共 1 份**（35.1 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [中国古代玄学秘术全书](culture-misc/%E4%B8%AD%E5%9B%BD%E5%8F%A4%E4%BB%A3%E7%8E%84%E5%AD%A6%E7%A7%98%E6%9C%AF%E5%85%A8%E4%B9%A6.epub) | — | `EPUB` | 35.11 MB |

<a id="ebook-novel"></a>
### 小说

> **主题**：文学与译本读物  
> **目录**：[`ebooks/novel/`](novel/) · **共 4 份**（31.6 MB） · [↑ 返回顶部](#top)

| 书名 / 规范 | 作者 / 备注 | 格式 | 大小 |
| :--- | :--- | :---: | ---: |
| [Evading Darkness (The Darkness Duet, Book 1)](novel/Evading%20Darkness%20%28The%20Darkness%20Duet%20Book%201%29%20%28K.M.%20Baker%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.epub) | K.M. Baker | `EPUB` | 861 KB |
| [Evading the Dark](novel/Evading%20the%20Dark%20%28E%20M%20Rinaldi%29%20%28z-library.sk%2C%201lib.sk%2C%20z-lib.sk%29.pdf) | E. M. Rinaldi | `PDF` | 10.64 MB |
| [入侵（Invasive）· 简体中文全文初译](novel/Invasive_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87_%E5%85%A8%E6%96%87%E5%88%9D%E8%AF%91.epub) | EPUB 版 | `EPUB` | 299 KB |
| [入侵（Invasive）· 简体中文全文初译](novel/Invasive_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87_%E5%85%A8%E6%96%87%E5%88%9D%E8%AF%91.pdf) | PDF 版 | `PDF` | 19.82 MB |
