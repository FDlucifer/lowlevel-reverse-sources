<a id="top"></a>

# 论文、幻灯片与技术报告索引（Papers）

[← 返回主索引](../README.md) · [切换到电子书板块 →](../ebooks/README.md)

> 本目录收录 **158 份**学术论文、会议 Slides、白皮书、专利与研究笔记，合计 **237.8 MB**（全部 `< 50 MiB`，走普通 Git 存储，GitHub 网页点击 PDF 即可直接预览）。

## 专题导航

| 专题分类 | 子目录 | 数量 | 体积 | 核心关键词 |
| :--- | :--- | :---: | ---: | :--- |
| [Linux 内核利用与加固](#paper-linux-kernel) | [`linux-kernel-exploit/`](linux-kernel-exploit/) | 27 | 45.1 MB | Cross-Cache、Page Spray、DirtyCred、KFENCE、MTE、竞态 Fuzz、AI Agent |
| [Windows 内核利用](#paper-win-kernel) | [`windows-kernel-exploit/`](windows-kernel-exploit/) | 16 | 35.0 MB | Pool/Heap 布局、WNF/NTFS、SMEP 绕过、LPE 0day、内核竞态 |
| [Windows EDR 与恶意软件分析](#paper-win-edr) | [`windows-edr-malware/`](windows-edr-malware/) | 17 | 33.1 MB | EDR 遥测、PTE 内存取证、BYOVD、API Hook、Shellcode 检测 |
| [内存安全与分配器](#paper-memory-safety) | [`memory-safety-allocator/`](memory-safety-allocator/) | 20 | 19.9 MB | UAF、Heap Feng Shui、ptmalloc、Slab、内存损坏缓解 |
| [内存系统与数据中心内存](#paper-memory-systems) | [`memory-systems/`](memory-systems/) | 1 | 1.3 MB | 数据中心内存回收与 OS 内存管理 |
| [Android 与移动安全](#paper-android-sec) | [`android-mobile-security/`](android-mobile-security/) | 14 | 14.2 MB | GPU/系统服务 Fuzzing、沙箱逃逸、固件策略分析、内核补丁生态 |
| [虚拟化与移动虚拟化](#paper-virtualization) | [`virtualization/`](virtualization/) | 11 | 9.3 MB | KVM/ARM、Cells、容器化 Android、机密计算、Hypervisor 测试 |
| [虚拟化 · 幻灯片与笔记](#paper-virt-slides) | [`virtualization/slides-notes/`](virtualization/slides-notes/) | 5 | 0.9 MB | guest_memfd、pKVM + SMMUv3 Stage-2、Android 虚拟化资料汇总 |
| [软件混淆与去混淆](#paper-obfuscation) | [`software-obfuscation/`](software-obfuscation/) | 10 | 9.7 MB | 虚拟化混淆反分析、JavaScript 虚拟化与 LLM 去混淆、相关专利 |
| [网络审查、指纹与 Bot 检测](#paper-network-fp) | [`network-censorship-fingerprint/`](network-censorship-fingerprint/) | 23 | 47.1 MB | GFW/QUIC/TLS 审查、代理指纹、V8 浏览器指纹、Bot 检测专利 |
| [JavaScript 与 Web 安全](#paper-js-web) | [`javascript-web-security/`](javascript-web-security/) | 4 | 2.9 MB | JS 形式化语义、动态安全分析、现代 JS 完整性 |
| [硬件 / IOMMU / PCIe 安全](#paper-hardware) | [`hardware-iommu-pcie/`](hardware-iommu-pcie/) | 2 | 5.7 MB | 恶意 PCIe 外设利用、Thunderclap DMA 攻击 |
| [Apple / macOS 安全](#paper-apple) | [`apple-macos/`](apple-macos/) | 1 | 2.1 MB | Apple Silicon 推测执行侧信道与 KASLR 绕过 |
| [智能合约与零知识证明](#paper-sc-zk) | [`smart-contract-zk/`](smart-contract-zk/) | 5 | 9.2 MB | 智能合约 Fuzzing、符号执行、ZK 电路流水线测试 |
| [系统软件形式化验证](#paper-sys-verify) | [`systems-verification/`](systems-verification/) | 1 | 0.7 MB | 分离逻辑与系统级 C 代码验证 |
| [漏洞研究与产业报告](#paper-vuln-reports) | [`vuln-research-reports/`](vuln-research-reports/) | 1 | 1.6 MB | 0day 漏洞生命周期与产业分析报告 (RAND) |

---

<a id="paper-linux-kernel"></a>
### Linux 内核利用与加固

> **主题**：Cross-Cache、Page Spray、DirtyCred、KFENCE、MTE、竞态 Fuzz、AI Agent  
> **目录**：[`papers/linux-kernel-exploit/`](linux-kernel-exploit/) · **共 27 份**（45.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [ARM MTE Performance in Practice (Preprint)](linux-kernel-exploit/ARM-MTE-Performance-in-Practice-prepub.pdf) | Preprint | `PDF` | 2.03 MB |
| [ARM MTE Performance in Practice](linux-kernel-exploit/ARM-MTE-Performance-in-Practice.pdf) | 论文 | `PDF` | 2.29 MB |
| [ARM MTE Performance (Slides)](linux-kernel-exploit/ARM-MTE-Performance-slides.pdf) | Slides | `PDF` | 2.53 MB |
| [Beyond Control Novel File System Objects Data-Only Attacks Linux](linux-kernel-exploit/Beyond-Control-Novel-File-System-Objects-Data-Only-Attacks-Linux.pdf) | 论文 | `PDF` | 801 KB |
| [CROSS-X Generalized Stable Cross-Cache Attack Linux Kernel](linux-kernel-exploit/CROSS-X-Generalized-Stable-Cross-Cache-Attack-Linux-Kernel.pdf) | 论文 | `PDF` | 1.94 MB |
| [Cross-Cache Attacks Linux Kernel PCP Massaging](linux-kernel-exploit/Cross-Cache-Attacks-Linux-Kernel-PCP-Massaging.pdf) | 论文 | `PDF` | 11.21 MB |
| [Cross-Cache Attacks (Slides)](linux-kernel-exploit/Cross-Cache-Attacks-slides.pdf) | Slides | `PDF` | 2.02 MB |
| [DMGuard Safeguarding Kernels Physical Page Attacks](linux-kernel-exploit/DMGuard-Safeguarding-Kernels-Physical-Page-Attacks.pdf) | 论文 | `PDF` | 835 KB |
| [DMGuard: Safeguarding Kernels Against Physical Page Attacks (Artifact Appendix)](linux-kernel-exploit/DMGuard-artifact-appendix.pdf) | Appendix | `PDF` | 224 KB |
| [DirtyCred Escalating Privilege in Linux Kernel](linux-kernel-exploit/DirtyCred-Escalating-Privilege-in-Linux-Kernel.pdf) | 论文 | `PDF` | 667 KB |
| [ELOISE Elastic Objects in Kernel Exploitation](linux-kernel-exploit/ELOISE-Elastic-Objects-in-Kernel-Exploitation.pdf) | 论文 | `PDF` | 921 KB |
| [Evaluating Coding Agents on Kernel Exploit Generation](linux-kernel-exploit/Evaluating-Coding-Agents-on-Kernel-Exploit-Generation.pdf) | 论文 | `PDF` | 454 KB |
| [Exploit Engineering Attacking the Linux Kernel](linux-kernel-exploit/Exploit-Engineering-Attacking-the-Linux-Kernel.pdf) | 论文 | `PDF` | 7.15 MB |
| [ExploitGym AI Agents Security Vulnerabilities Real Attacks](linux-kernel-exploit/ExploitGym-AI-Agents-Security-Vulnerabilities-Real-Attacks.pdf) | 论文 | `PDF` | 938 KB |
| [Fence2Pwn KFENCE Enabled Kernel Exploitation](linux-kernel-exploit/Fence2Pwn-KFENCE-Enabled-Kernel-Exploitation.pdf) | 论文 | `PDF` | 2.31 MB |
| [Futexes Are Tricky](linux-kernel-exploit/Futexes-Are-Tricky.pdf) | 论文 | `PDF` | 233 KB |
| [Kernel Exploitation Via Uninitialized Stack](linux-kernel-exploit/Kernel-Exploitation-Via-Uninitialized-Stack.pdf) | 论文 | `PDF` | 565 KB |
| [Kruiser Semi-synchronized Kernel Heap Overflow Monitoring](linux-kernel-exploit/Kruiser-Semi-synchronized-Kernel-Heap-Overflow-Monitoring.pdf) | 论文 | `PDF` | 444 KB |
| [LockDoc: Trace-Based Analysis of Locking in the Linux Kernel](linux-kernel-exploit/LockDoc-Trace-Based-Analysis-of-Locking-Linux-Kernel.pdf) | 论文 | `PDF` | 702 KB |
| [PhantomMap GPU Assisted Kernel Exploitation](linux-kernel-exploit/PhantomMap-GPU-Assisted-Kernel-Exploitation.pdf) | 论文 | `PDF` | 519 KB |
| [PhantomMap (Slides)](linux-kernel-exploit/PhantomMap-slides.pdf) | Slides | `PDF` | 1.42 MB |
| [PsPray Timing Side-Channel Linux Kernel Heap Exploitation](linux-kernel-exploit/PsPray-Timing-Side-Channel-Linux-Kernel-Heap-Exploitation.pdf) | 论文 | `PDF` | 1.37 MB |
| [Razzer: Finding Kernel Race Bugs through Fuzzing](linux-kernel-exploit/Razzer-Finding-Kernel-Race-Bugs-through-Fuzzing.pdf) | 论文 | `PDF` | 313 KB |
| [Requeue-PI: Making Glibc Condvars PI-Aware](linux-kernel-exploit/Requeue-PI-Making-Glibc-Condvars-PI-Aware.pdf) | 论文 | `PDF` | 404 KB |
| [SeaK Secure Allocator for OS Kernel](linux-kernel-exploit/SeaK-Secure-Allocator-for-OS-Kernel.pdf) | 论文 | `PDF` | 1.54 MB |
| [SoK Linux Kernel Hardening Effectiveness](linux-kernel-exploit/SoK-Linux-Kernel-Hardening-Effectiveness.pdf) | 论文 | `PDF` | 1.04 MB |
| [Take a Step Further Page Spray Linux Kernel Exploitation](linux-kernel-exploit/Take-a-Step-Further-Page-Spray-Linux-Kernel-Exploitation.pdf) | 论文 | `PDF` | 369 KB |

<a id="paper-win-kernel"></a>
### Windows 内核利用

> **主题**：Pool/Heap 布局、WNF/NTFS、SMEP 绕过、LPE 0day、内核竞态  
> **目录**：[`papers/windows-kernel-exploit/`](windows-kernel-exploit/) · **共 16 份**（35.0 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Advanced Heap Manipulation Windows 8 (Slides)](windows-kernel-exploit/Advanced-Heap-Manipulation-Windows-8-slides.pdf) | Slides | `PDF` | 6.12 MB |
| [Attacking the Windows Kernel](windows-kernel-exploit/Attacking-the-Windows-Kernel.pdf) | 论文 | `PDF` | 294 KB |
| [Bypassing Windows Heap Protections](windows-kernel-exploit/Bypassing-Windows-Heap-Protections.pdf) | 论文 | `PDF` | 88 KB |
| [Identifying Exploiting Windows Kernel Race Conditions](windows-kernel-exploit/Identifying-Exploiting-Windows-Kernel-Race-Conditions.pdf) | 论文 | `PDF` | 1.02 MB |
| [Integrity Checking Function Pointers Kernel Pools VMI](windows-kernel-exploit/Integrity-Checking-Function-Pointers-Kernel-Pools-VMI.pdf) | 论文 | `PDF` | 752 KB |
| [Journey Hunting ITW Windows LPE 0day](windows-kernel-exploit/Journey-Hunting-ITW-Windows-LPE-0day.pdf) | 论文 | `PDF` | 1.28 MB |
| [Kernel Pool Exploitation on Windows 7](windows-kernel-exploit/Kernel-Pool-Exploitation-on-Windows-7.pdf) | 论文 | `PDF` | 1.94 MB |
| [Locking Down Windows Kernel Mitigating Null Pointer Exploitation](windows-kernel-exploit/Locking-Down-Windows-Kernel-Mitigating-Null-Pointer-Exploitation.pdf) | 论文 | `PDF` | 435 KB |
| [Practical Windows XP 2003 Heap Exploitation](windows-kernel-exploit/Practical-Windows-XP-2003-Heap-Exploitation.pdf) | 论文 | `PDF` | 1.72 MB |
| [Pwning Windows 10 Kernel NTFS WNF POC2021 (Slides)](windows-kernel-exploit/Pwning-Windows-10-Kernel-NTFS-WNF-POC2021-slides.pdf) | Slides | `PDF` | 3.24 MB |
| [Remote Local Exploitation of Network Drivers](windows-kernel-exploit/Remote-Local-Exploitation-of-Network-Drivers.pdf) | 论文 | `PDF` | 674 KB |
| [Scoop the Windows 10 Pool Overflow 19H1](windows-kernel-exploit/Scoop-the-Windows-10-Pool-Overflow-19H1.pdf) | 论文 | `PDF` | 981 KB |
| [Shell On Earth From Browser To System Compromise](windows-kernel-exploit/Shell-On-Earth-From-Browser-To-System-Compromise.pdf) | 论文 | `PDF` | 13.19 MB |
| [Taking Windows 10 Kernel Exploitation Write-What-Where Creators Update](windows-kernel-exploit/Taking-Windows-10-Kernel-Exploitation-Write-What-Where-Creators-Update.pdf) | 论文 | `PDF` | 2.00 MB |
| [Windows Kernel Exploitation Tutorial Pool Feng Shui Overflow](windows-kernel-exploit/Windows-Kernel-Exploitation-Tutorial-Pool-Feng-Shui-Overflow.pdf) | 论文 | `PDF` | 438 KB |
| [Windows SMEP Bypass: U=S](windows-kernel-exploit/Windows-SMEP-Bypass-U-equals-S.pdf) | 论文 | `PDF` | 966 KB |

<a id="paper-win-edr"></a>
### Windows EDR 与恶意软件分析

> **主题**：EDR 遥测、PTE 内存取证、BYOVD、API Hook、Shellcode 检测  
> **目录**：[`papers/windows-edr-malware/`](windows-edr-malware/) · **共 17 份**（33.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Back to the Whiteboard Memory Forensic Techniques (Slides)](windows-edr-malware/Back-to-the-Whiteboard-Memory-Forensic-Techniques-slides.pdf) | Slides | `PDF` | 3.83 MB |
| [Back to the Whiteboard Memory Forensic Techniques](windows-edr-malware/Back-to-the-Whiteboard-Memory-Forensic-Techniques.pdf) | 论文 | `PDF` | 3.15 MB |
| [BlueGuard Accelerated Host-Guest Introspection](windows-edr-malware/BlueGuard-Accelerated-Host-Guest-Introspection.pdf) | 论文 | `PDF` | 764 KB |
| [DRAKVUF Scalability Fidelity Stealth Malware Analysis](windows-edr-malware/DRAKVUF-Scalability-Fidelity-Stealth-Malware-Analysis.pdf) | 论文 | `PDF` | 2.56 MB |
| [Defeating EDR Evading Malware with Memory Forensics](windows-edr-malware/Defeating-EDR-Evading-Malware-with-Memory-Forensics.pdf) | 论文 | `PDF` | 590 KB |
| [Forecasting Malware Capabilities From Cyber Attack Memory Images](windows-edr-malware/Forecasting-Malware-Capabilities-From-Cyber-Attack-Memory-Images.pdf) | 论文 | `PDF` | 1.43 MB |
| [Forecasting Malware Capabilities Memory Images (Slides)](windows-edr-malware/Forecasting-Malware-Capabilities-Memory-Images-slides.pdf) | Slides | `PDF` | 10.33 MB |
| [HookTracer API Hooks (Slides)](windows-edr-malware/HookTracer-API-Hooks-slides.pdf) | Slides | `PDF` | 328 KB |
| [HookTracer Automated Accessible API Hooks Analysis](windows-edr-malware/HookTracer-Automated-Accessible-API-Hooks-Analysis.pdf) | 论文 | `PDF` | 1.77 MB |
| [Kernel Driver mmap Handler Exploitation MWR](windows-edr-malware/Kernel-Driver-mmap-Handler-Exploitation-MWR.pdf) | 论文 | `PDF` | 615 KB |
| [Provenance Tracing on Windows EDR Telemetry](windows-edr-malware/Provenance-Tracing-on-Windows-EDR-Telemetry.pdf) | 论文 | `PDF` | 2.00 MB |
| [Real-Time Detection Windows Shellcode Injection Cross-Process W^X](windows-edr-malware/Real-Time-Detection-Windows-Shellcode-Injection-Cross-Process-WX.pdf) | 论文 | `PDF` | 1.85 MB |
| [Unveiling BYOVD Threats Malware Use Abuse Kernel Drivers](windows-edr-malware/Unveiling-BYOVD-Threats-Malware-Use-Abuse-Kernel-Drivers.pdf) | 论文 | `PDF` | 1.01 MB |
| [Unveiling BYOVD Threats (Slides)](windows-edr-malware/Unveiling-BYOVD-Threats-slides.pdf) | Slides | `PDF` | 519 KB |
| [Windows Memory Forensics Hidden Injected Code PTE (Slides)](windows-edr-malware/Windows-Memory-Forensics-Hidden-Injected-Code-PTE-slides.pdf) | Slides | `PDF` | 728 KB |
| [Windows Memory Forensics Hidden Injected Code Page Table Entries](windows-edr-malware/Windows-Memory-Forensics-Hidden-Injected-Code-Page-Table-Entries.pdf) | 论文 | `PDF` | 819 KB |
| [Windows Memory Forensics Malicious Modifications Memory-Mapped Images](windows-edr-malware/Windows-Memory-Forensics-Malicious-Modifications-Memory-Mapped-Images.pdf) | 论文 | `PDF` | 927 KB |

<a id="paper-memory-safety"></a>
### 内存安全与分配器

> **主题**：UAF、Heap Feng Shui、ptmalloc、Slab、内存损坏缓解  
> **目录**：[`papers/memory-safety-allocator/`](memory-safety-allocator/) · **共 20 份**（19.9 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [AAHEG Automatic Advanced Heap Exploit Generation](memory-safety-allocator/AAHEG-Automatic-Advanced-Heap-Exploit-Generation.pdf) | 论文 | `PDF` | 564 KB |
| [All Use-After-Free Vulnerabilities Are Not Created Equal: An Empirical Study on Their Characteristics and Detectability](memory-safety-allocator/All-Use-After-Free-Vulnerabilities-Are-Not-Created-Equal.pdf) | 论文 | `PDF` | 684 KB |
| [Automatic Heap Layout Manipulation USENIX Sec 2018](memory-safety-allocator/Automatic-Heap-Layout-Manipulation-USENIX-Sec-2018.pdf) | 论文 | `PDF` | 385 KB |
| [Automatic Heap Layout Manipulation for Exploitation](memory-safety-allocator/Automatic-Heap-Layout-Manipulation-for-Exploitation.pdf) | 论文 | `PDF` | 368 KB |
| [Automatic Techniques Discover New Heap Exploitation Primitives](memory-safety-allocator/Automatic-Techniques-Discover-New-Heap-Exploitation-Primitives.pdf) | 论文 | `PDF` | 1018 KB |
| [BlackHat USA 2010 Meer History of Memory Corruption Attacks (Whitepaper)](memory-safety-allocator/BlackHat-USA-2010-Meer-History-of-Memory-Corruption-Attacks-wp.pdf) | 技术报告 | `PDF` | 3.79 MB |
| [The Slab Allocator: An Object-Caching Kernel Memory Allocator (Jeff Bonwick)](memory-safety-allocator/Bonwick-Slab-Allocator.txt) | 论文 | `TXT` | 51 KB |
| [Cling: A Memory Allocator to Mitigate Dangling Pointers](memory-safety-allocator/Cling-Memory-Allocator-Mitigate-Dangling-Pointers.pdf) | 论文 | `PDF` | 444 KB |
| [Defects-in-Depth: Analyzing the Integration of Effective Defenses against One-Day Exploits in Android Kernels](memory-safety-allocator/Defects-in-Depth-Analyzing-Integration-of-Memory-Safety.pdf) | 论文 | `PDF` | 2.41 MB |
| [Defects-in-Depth: Artifact Appendix](memory-safety-allocator/Defects-in-Depth-artifact-appendix.pdf) | Appendix | `PDF` | 323 KB |
| [Empirical Study on Use-After-Free Vulnerabilities Thesis](memory-safety-allocator/Empirical-Study-on-Use-After-Free-Vulnerabilities-Thesis.pdf) | 学位论文 | `PDF` | 166 KB |
| [HeapHopper Bounded Model Checking Heap Implementation Security](memory-safety-allocator/HeapHopper-Bounded-Model-Checking-Heap-Implementation-Security.pdf) | 论文 | `PDF` | 843 KB |
| [Heelan Automatic Heap Layout Manipulation USENIX18](memory-safety-allocator/Heelan-Automatic-Heap-Layout-Manipulation-USENIX18.pdf) | 论文 | `PDF` | 535 KB |
| [MAZE: Towards Automated Heap Feng Shui (Slides)](memory-safety-allocator/MAZE-Towards-Automated-Heap-Feng-Shui-slides.pdf) | Slides | `PDF` | 3.43 MB |
| [MAZE: Towards Automated Heap Feng Shui](memory-safety-allocator/MAZE-Towards-Automated-Heap-Feng-Shui.pdf) | 论文 | `PDF` | 587 KB |
| [Melting the Flesh of PHP’s Memory Hardening](memory-safety-allocator/Melting-Flesh-of-PHP-Memory-Hardening.pdf) | 论文 | `PDF` | 763 KB |
| [New Exploit Methods against Ptmalloc of GLIBC](memory-safety-allocator/New-Exploit-Methods-against-Ptmalloc-of-GLIBC.pdf) | 论文 | `PDF` | 313 KB |
| [Practical Mitigations Memory Corruption Transient Execution Dissertation](memory-safety-allocator/Practical-Mitigations-Memory-Corruption-Transient-Execution-Dissertation.pdf) | 学位论文 | `PDF` | 1.08 MB |
| [Preventing Exploits Against Memory Corruption Song Dissertation](memory-safety-allocator/Preventing-Exploits-Against-Memory-Corruption-Song-Dissertation.pdf) | 学位论文 | `PDF` | 1.29 MB |
| [Dynamic storage allocation: A survey and critical review](memory-safety-allocator/Wilson-Alloc-Survey-1995.pdf) | 论文 | `PDF` | 1007 KB |

<a id="paper-memory-systems"></a>
### 内存系统与数据中心内存

> **主题**：数据中心内存回收与 OS 内存管理  
> **目录**：[`papers/memory-systems/`](memory-systems/) · **共 1 份**（1.3 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [MDK Rethinking Data Center Memory Reclamation OSDI26](memory-systems/MDK-Rethinking-Data-Center-Memory-Reclamation-OSDI26.pdf) | 论文 | `PDF` | 1.26 MB |

<a id="paper-android-sec"></a>
### Android 与移动安全

> **主题**：GPU/系统服务 Fuzzing、沙箱逃逸、固件策略分析、内核补丁生态  
> **目录**：[`papers/android-mobile-security/`](android-mobile-security/) · **共 14 份**（14.2 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [An Investigation of the Android Kernel Patch Ecosystem](android-mobile-security/An-Investigation-of-the-Android-Kernel-Patch-Ecosystem.pdf) | 论文 | `PDF` | 1.46 MB |
| [BIGMAC: Fine-Grained Policy Analysis of Android Firmware](android-mobile-security/BIGMAC-Fine-Grained-Policy-Analysis-Android-Firmware.pdf) | 论文 | `PDF` | 587 KB |
| [BIGMAC (Slides)](android-mobile-security/BIGMAC-slides.pdf) | Slides | `PDF` | 2.16 MB |
| [The Droid is in the Details: Environment-aware Evasion of Android Sandboxes](android-mobile-security/Droid-in-the-Details-Environment-aware-Evasion.pdf) | 论文 | `PDF` | 424 KB |
| [DroidScope Dynamic Android Malware Analysis](android-mobile-security/DroidScope-Dynamic-Android-Malware-Analysis.pdf) | 论文 | `PDF` | 594 KB |
| [DroidScope: Seamlessly Reconstructing the OS and Dalvik Semantic Views for Dynamic Android Malware Analysis](android-mobile-security/DroidScope-slides.pdf) | Slides | `PDF` | 523 KB |
| [DroidScraper: A Tool for Android In-Memory Object Recovery and Reconstruction](android-mobile-security/DroidScraper-Android-In-Memory-Object-Recovery.pdf) | 论文 | `PDF` | 1.67 MB |
| [Moneta: Ex-Vivo GPU Driver Fuzzing by Recalling In-Vivo Execution States](android-mobile-security/Moneta-Ex-Vivo-GPU-Driver-Fuzzing.pdf) | 论文 | `PDF` | 581 KB |
| [Moneta: Ex-Vivo GPU Driver Fuzzing (Slides / Extended)](android-mobile-security/Moneta-slides-or-extended.pdf) | Slides | `PDF` | 1.97 MB |
| [NASS: Fuzzing All Native Android System Services with Interface Awareness and Coverage](android-mobile-security/NASS-Fuzzing-All-Native-Android-System-Services.pdf) | 论文 | `PDF` | 1.82 MB |
| [NASS: Fuzzing All Native Android System Services (Artifact Appendix)](android-mobile-security/NASS-artifact-appendix.pdf) | Appendix | `PDF` | 433 KB |
| [Practical Android Software Protection in the Wild](android-mobile-security/Practical-Android-Software-Protection-in-the-Wild.pdf) | 论文 | `PDF` | 540 KB |
| [The Dark Side of Native Code on Android](android-mobile-security/The-Dark-Side-of-Native-Code-on-Android.pdf) | 论文 | `PDF` | 582 KB |
| [The Doom of Device Drivers: Your Android Device (Most Likely) has N-Day Kernel Vulnerabilities](android-mobile-security/The-Doom-of-Device-Drivers-Android.pdf) | 论文 | `PDF` | 1000 KB |

<a id="paper-virtualization"></a>
### 虚拟化与移动虚拟化

> **主题**：KVM/ARM、Cells、容器化 Android、机密计算、Hypervisor 测试  
> **目录**：[`papers/virtualization/`](virtualization/) · **共 11 份**（9.3 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Bringing Confidential Computing to Android](virtualization/Bringing-Confidential-Computing-to-Android.pdf) | 论文 | `PDF` | 675 KB |
| [Cells A Virtual Mobile Smartphone Architecture](virtualization/Cells%20A%20Virtual%20Mobile%20Smartphone%20Architecture.pdf) | 论文 | `PDF` | 1.28 MB |
| [Ghost in the Android Shell Test oracle Hypervisor](virtualization/Ghost-in-the-Android-Shell-Test-oracle-Hypervisor.pdf) | 论文 | `PDF` | 583 KB |
| [KVM/ARM Design Implementation Linux ARM Hypervisor](virtualization/KVM-ARM-Design-Implementation-Linux-ARM-Hypervisor.pdf) | 论文 | `PDF` | 568 KB |
| [Mobile Virtualization Technologies](virtualization/Mobile%20Virtualization%20Technologies.pdf) | 论文 | `PDF` | 483 KB |
| [Optimizing Design Implementation Linux ARM Hypervisor](virtualization/Optimizing-Design-Implementation-Linux-ARM-Hypervisor.pdf) | 论文 | `PDF` | 394 KB |
| [Security of OS-level virtualization technologies](virtualization/Security%20of%20OS-level%20virtualization%20technologies.pdf) | 论文 | `PDF` | 389 KB |
| [基于 Driver 命名空间的 Android 操作系统虚拟化设计与实现](virtualization/%E5%9F%BA%E4%BA%8E%20Driver%20%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4%E7%9A%84%20Android%20%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E8%99%9A%E6%8B%9F%E5%8C%96%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0.pdf) | 论文 | `PDF` | 2.50 MB |
| [基于 LXC 的 Android 系统虚拟化技术](virtualization/%E5%9F%BA%E4%BA%8E%20LXC%20%E7%9A%84%20Android%20%E7%B3%BB%E7%BB%9F%E8%99%9A%E6%8B%9F%E5%8C%96%E6%8A%80%E6%9C%AF.pdf) | 论文 | `PDF` | 403 KB |
| [移动平台 Android 操作系统虚拟化技术的实现](virtualization/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0%20Android%20%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E8%99%9A%E6%8B%9F%E5%8C%96%E6%8A%80%E6%9C%AF%E7%9A%84%E5%AE%9E%E7%8E%B0.pdf) | 论文 | `PDF` | 865 KB |
| [移动虚拟化技术与 Android 安全（艾奇伟）](virtualization/%E7%A7%BB%E5%8A%A8%E8%99%9A%E6%8B%9F%E5%8C%96%E6%8A%80%E6%9C%AF%E4%B8%8EAndroid%E5%AE%89%E5%85%A8_%E8%89%BE%E5%A5%87%E4%BC%9F.pdf) | 论文 | `PDF` | 1.30 MB |

<a id="paper-virt-slides"></a>
### 虚拟化 · 幻灯片与笔记

> **主题**：guest_memfd、pKVM + SMMUv3 Stage-2、Android 虚拟化资料汇总  
> **目录**：[`papers/virtualization/slides-notes/`](virtualization/slides-notes/) · **共 5 份**（0.9 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Guestmemfd folio state page type](virtualization/slides-notes/Guestmemfd%20folio%20state%20page_type.pdf) | 论文 | `PDF` | 103 KB |
| [LPC 2024 guestmemfd](virtualization/slides-notes/LPC-2024-guestmemfd.pdf) | 论文 | `PDF` | 299 KB |
| [LPC 2026 KVM SMMUv3 Stage2 Sharing arm64 pKVM](virtualization/slides-notes/LPC-2026-KVM-SMMUv3-Stage2-Sharing-arm64-pKVM.pdf) | 论文 | `PDF` | 476 KB |
| [VirtualAndroid · Android 虚拟化研究导览](virtualization/slides-notes/VirtualAndroid-README.md) | 笔记 | `MD` | 40 B |
| [Android 虚拟化与容器化参考资料汇总](virtualization/slides-notes/%E8%B5%84%E6%96%99%E6%B1%87%E6%80%BB.md) | 笔记 | `MD` | 1 KB |

<a id="paper-obfuscation"></a>
### 软件混淆与去混淆

> **主题**：虚拟化混淆反分析、JavaScript 虚拟化与 LLM 去混淆、相关专利  
> **目录**：[`papers/software-obfuscation/`](software-obfuscation/) · **共 10 份**（9.7 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Automatic Simplification of Obfuscated JavaScript SERE2012](software-obfuscation/Automatic-Simplification-of-Obfuscated-JavaScript-SERE2012.pdf) | 论文 | `PDF` | 763 KB |
| [CN108614960B · 基于前端字节码的 JavaScript 虚拟化保护方法](software-obfuscation/CN108614960B-%E5%9F%BA%E4%BA%8E%E5%89%8D%E7%AB%AF%E5%AD%97%E8%8A%82%E7%A0%81%E7%9A%84JavaScript%E8%99%9A%E6%8B%9F%E5%8C%96%E4%BF%9D%E6%8A%A4%E6%96%B9%E6%B3%95.pdf) | 专利 | `PDF` | 773 KB |
| [Deobfuscation of Virtualization Obfuscated Software CCS11](software-obfuscation/Deobfuscation-of-Virtualization-Obfuscated-Software-CCS11.pdf) | 论文 | `PDF` | 192 KB |
| [Hiding in Plain Site Detecting JavaScript Obfuscation IMC20](software-obfuscation/Hiding-in-Plain-Site-Detecting-JavaScript-Obfuscation-IMC20.pdf) | 论文 | `PDF` | 706 KB |
| [JsDeObsBench Measuring Benchmarking LLMs for JavaScript Deobfuscation](software-obfuscation/JsDeObsBench-Measuring-Benchmarking-LLMs-for-JavaScript-Deobfuscation.pdf) | 论文 | `PDF` | 1.61 MB |
| [Leveraging WebAssembly for Numerical JavaScript Code Virtualization](software-obfuscation/Leveraging-WebAssembly-for-Numerical-JavaScript-Code-Virtualization.pdf) | 论文 | `PDF` | 2.87 MB |
| [SoK Automatic Deobfuscation of Virtualization protected Applications](software-obfuscation/SoK-Automatic-Deobfuscation-of-Virtualization-protected-Applications.pdf) | 论文 | `PDF` | 629 KB |
| [Towards Static Analysis of Virtualization Obfuscated Binaries](software-obfuscation/Towards-Static-Analysis-of-Virtualization-Obfuscated-Binaries.pdf) | 论文 | `PDF` | 284 KB |
| [具有时间多样性的 JavaScript 代码保护方法](software-obfuscation/%E5%85%B7%E6%9C%89%E6%97%B6%E9%97%B4%E5%A4%9A%E6%A0%B7%E6%80%A7%E7%9A%84JavaScript%E4%BB%A3%E7%A0%81%E4%BF%9D%E6%8A%A4%E6%96%B9%E6%B3%95.pdf) | 论文 | `PDF` | 943 KB |
| [虚拟化混淆程序的指令提取方法](software-obfuscation/%E8%99%9A%E6%8B%9F%E5%8C%96%E6%B7%B7%E6%B7%86%E7%A8%8B%E5%BA%8F%E7%9A%84%E6%8C%87%E4%BB%A4%E6%8F%90%E5%8F%96%E6%96%B9%E6%B3%95.pdf) | 论文 | `PDF` | 1.08 MB |

<a id="paper-network-fp"></a>
### 网络审查、指纹与 Bot 检测

> **主题**：GFW/QUIC/TLS 审查、代理指纹、V8 浏览器指纹、Bot 检测专利  
> **目录**：[`papers/network-censorship-fingerprint/`](network-censorship-fingerprint/) · **共 23 份**（47.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Akamai Bot Manager Product Brief](network-censorship-fingerprint/Akamai-Bot-Manager-Product-Brief.pdf) | 技术报告 | `PDF` | 768 KB |
| [Byte by Byte: Unmasking Browser Fingerprinting at the Function Level using V8 Bytecode Transformers](network-censorship-fingerprint/Byte-by-Byte-Unmasking-Browser-Fingerprinting-V8-Bytecode.pdf) | 论文 | `PDF` | 1.06 MB |
| [CircumVolve: Automated Discovery of Censorship Evasion Strategies Using Large Language Models](network-censorship-fingerprint/CircumVolve-Automated-Discovery-Censorship-Evasion-LLMs.pdf) | 论文 | `PDF` | 2.54 MB |
| [The Discriminative Power of Cross-layer RTTs in Fingerprinting Proxy Traffic](network-censorship-fingerprint/Discriminative-Power-of-Cross-layer-RTTs-Proxy-Fingerprinting.pdf) | 论文 | `PDF` | 7.76 MB |
| [Exposing and Circumventing SNI-based QUIC Censorship of the Great Firewall of China](network-censorship-fingerprint/Exposing-Circumventing-SNI-based-QUIC-Censorship-GFW.pdf) | 论文 | `PDF` | 629 KB |
| [FP-Inconsistent: Measurement and Analysis of Fingerprint Inconsistencies in Evasive Bot Traffic](network-censorship-fingerprint/FP-Inconsistent-Fingerprint-Inconsistencies-Evasive-Bot-Traffic.pdf) | 论文 | `PDF` | 1.46 MB |
| [FPMON Empower Users Against Web Browser Fingerprinting](network-censorship-fingerprint/FPMON-Empower-Users-Against-Web-Browser-Fingerprinting.pdf) | 论文 | `PDF` | 847 KB |
| [Fingerprinting Obfuscated Proxy Traffic (Preprint)](network-censorship-fingerprint/Fingerprinting-Obfuscated-Proxy-Traffic-prepub.pdf) | Preprint | `PDF` | 5.74 MB |
| [Fingerprinting Obfuscated Proxy Traffic with Encapsulated TLS Handshakes](network-censorship-fingerprint/Fingerprinting-Obfuscated-Proxy-Traffic.pdf) | 论文 | `PDF` | 6.00 MB |
| [GFWeb: Measuring the Great Firewall's Web Censorship at Scale (Preprint)](network-censorship-fingerprint/GFWeb-Measuring-GFW-Web-Censorship-prepub.pdf) | Preprint | `PDF` | 1016 KB |
| [GFWeb: Measuring the Great Firewall's Web Censorship at Scale](network-censorship-fingerprint/GFWeb-Measuring-GFW-Web-Censorship.pdf) | 论文 | `PDF` | 1.27 MB |
| [How China Detects and Blocks Shadowsocks](network-censorship-fingerprint/How-China-Detects-and-Blocks-Shadowsocks.pdf) | 论文 | `PDF` | 3.62 MB |
| [How the Great Firewall of China Detects and Blocks Fully Encrypted Traffic](network-censorship-fingerprint/How-GFW-Detects-Blocks-Fully-Encrypted-Traffic.pdf) | 论文 | `PDF` | 818 KB |
| [Large Scale Measurement Mitigation of Web Browser Fingerprinting](network-censorship-fingerprint/Large-Scale-Measurement-Mitigation-of-Web-Browser-Fingerprinting.pdf) | 论文 | `PDF` | 1.72 MB |
| [QUIC SNI Censorship (Poster)](network-censorship-fingerprint/QUIC-SNI-Censorship-poster.pdf) | Poster | `PDF` | 624 KB |
| [QUIC SNI Censorship (Slides)](network-censorship-fingerprint/QUIC-SNI-Censorship-slides.pdf) | Slides | `PDF` | 2.56 MB |
| [The Matter of Heartbleed](network-censorship-fingerprint/The-Matter-of-Heartbleed.pdf) | 论文 | `PDF` | 341 KB |
| [The use of TLS in Censorship Circumvention](network-censorship-fingerprint/The-use-of-TLS-in-Censorship-Circumvention.pdf) | 论文 | `PDF` | 513 KB |
| [Tracking Without Borders WebViews Mobile Web Tracking](network-censorship-fingerprint/Tracking-Without-Borders-WebViews-Mobile-Web-Tracking.pdf) | 论文 | `PDF` | 2.75 MB |
| [US11245722 CDN-Based Bot Detection Service Patent](network-censorship-fingerprint/US11245722-CDN-Based-Bot-Detection-Service-Patent.pdf) | 专利 | `PDF` | 2.95 MB |
| [US12212598 Patent Bot CDN related](network-censorship-fingerprint/US12212598-Patent-Bot-CDN-related.pdf) | 专利 | `PDF` | 863 KB |
| [Understanding Server-side Commercial Fingerprinting](network-censorship-fingerprint/Understanding-Server-side-Commercial-Fingerprinting.pdf) | 论文 | `PDF` | 641 KB |
| [eu 17 Shuster Passive Fingerprinting Of HTTP2 Clients (Whitepaper)](network-censorship-fingerprint/eu-17-Shuster-Passive-Fingerprinting-Of-HTTP2-Clients-wp.pdf) | 技术报告 | `PDF` | 833 KB |

<a id="paper-js-web"></a>
### JavaScript 与 Web 安全

> **主题**：JS 形式化语义、动态安全分析、现代 JS 完整性  
> **目录**：[`papers/javascript-web-security/`](javascript-web-security/) · **共 4 份**（2.9 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Dynamic Security Analysis of JavaScript: Are We There Yet?](javascript-web-security/Dynamic-Security-Analysis-of-JavaScript-Are-We-There-Yet.pdf) | 论文 | `PDF` | 579 KB |
| [The More Things Change, the More They Stay the Same: Integrity of Modern JavaScript](javascript-web-security/Integrity-of-Modern-JavaScript-WWW2023.pdf) | 论文 | `PDF` | 725 KB |
| [JSSpecVis: A JavaScript Language Specification Visualization Tool](javascript-web-security/JSSpecVis-JavaScript-Language-Specification-Visualization.pdf) | 论文 | `PDF` | 1.20 MB |
| [A tested semantics for getters, setters, and eval in JavaScript](javascript-web-security/S5-Semantics-for-Getters-Setters-and-Eval-in-JavaScript.pdf) | 论文 | `PDF` | 414 KB |

<a id="paper-hardware"></a>
### 硬件 / IOMMU / PCIe 安全

> **主题**：恶意 PCIe 外设利用、Thunderclap DMA 攻击  
> **目录**：[`papers/hardware-iommu-pcie/`](hardware-iommu-pcie/) · **共 2 份**（5.7 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Exploitation from malicious PCI express peripherals](hardware-iommu-pcie/Exploitation-from-malicious-PCI-Express-peripherals.pdf) | 论文 | `PDF` | 4.68 MB |
| [Thunderclap: Exploring Vulnerabilities in Operating System IOMMU Protection via DMA from Untrustworthy Peripherals](hardware-iommu-pcie/Thunderclap-IOMMU-DMA-from-Untrustworthy-Peripherals.pdf) | 论文 | `PDF` | 1.07 MB |

<a id="paper-apple"></a>
### Apple / macOS 安全

> **主题**：Apple Silicon 推测执行侧信道与 KASLR 绕过  
> **目录**：[`papers/apple-macos/`](apple-macos/) · **共 1 份**（2.1 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [SysBumps: Exploiting Speculative Execution in System Calls for Breaking KASLR in macOS for Apple Silicon](apple-macos/SysBumps-Speculative-Execution-Breaking-KASLR-macOS-Apple-Silicon.pdf) | 论文 | `PDF` | 2.13 MB |

<a id="paper-sc-zk"></a>
### 智能合约与零知识证明

> **主题**：智能合约 Fuzzing、符号执行、ZK 电路流水线测试  
> **目录**：[`papers/smart-contract-zk/`](smart-contract-zk/) · **共 5 份**（9.2 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Fuzzing Processing Pipelines for Zero-Knowledge Circuits](smart-contract-zk/Fuzzing-Processing-Pipelines-for-Zero-Knowledge-Circuits.pdf) | 论文 | `PDF` | 690 KB |
| [ItyFuzz Snapshot-Based Fuzzer for Smart Contract](smart-contract-zk/ItyFuzz-Snapshot-Based-Fuzzer-for-Smart-Contract.pdf) | 论文 | `PDF` | 3.04 MB |
| [SmarTest Hunting Vulnerable Transaction Sequences](smart-contract-zk/SmarTest-Hunting-Vulnerable-Transaction-Sequences.pdf) | 论文 | `PDF` | 2.27 MB |
| [SmarTest: Hunting Vulnerable Transaction Sequences (Preprint / Extended)](smart-contract-zk/SmarTest-prepub-or-extended.pdf) | Preprint | `PDF` | 2.08 MB |
| [SmarTest (Slides)](smart-contract-zk/SmarTest-slides.pdf) | Slides | `PDF` | 1.12 MB |

<a id="paper-sys-verify"></a>
### 系统软件形式化验证

> **主题**：分离逻辑与系统级 C 代码验证  
> **目录**：[`papers/systems-verification/`](systems-verification/) · **共 1 份**（0.7 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [CN Verifying Systems C Code Separation Logic](systems-verification/CN-Verifying-Systems-C-Code-Separation-Logic.pdf) | 论文 | `PDF` | 694 KB |

<a id="paper-vuln-reports"></a>
### 漏洞研究与产业报告

> **主题**：0day 漏洞生命周期与产业分析报告 (RAND)  
> **目录**：[`papers/vuln-research-reports/`](vuln-research-reports/) · **共 1 份**（1.6 MB） · [↑ 返回顶部](#top)

| 标题 | 类型 | 格式 | 大小 |
| :--- | :---: | :---: | ---: |
| [Zero Days Thousands of Nights RAND](vuln-research-reports/Zero-Days-Thousands-of-Nights-RAND.pdf) | 技术报告 | `PDF` | 1.65 MB |
