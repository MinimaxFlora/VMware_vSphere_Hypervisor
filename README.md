# VMware vSphere Hypervisor (ESXi) 集成驱动版

基于官方 ESXi 底包，用官方 PowerCLI Image Builder 规范封装的集成版 ISO。两个版本集成内容相同，按需下载：

- **8.0U3f**（build 24784735）：[Release 8.0U3f-custom](https://github.com/MinimaxFlora/VMware_vSphere_Hypervisor/releases/tag/8.0U3f-custom)，已完整真装验证
- **8.0U3d**（build 24585383）：[Release 8.0U3d-custom](https://github.com/MinimaxFlora/VMware_vSphere_Hypervisor/releases/tag/8.0U3d-custom)，与 U3f 版相同封装方法与驱动，未单独真装验证

## 集成内容

- **RTL 网卡驱动**：Realtek Network Driver for ESXi 1.101.01（if-re），支持 RTL8111 / 8125 / 8126 / 8127
- **NVMe 驱动**：Community NVMe Driver 1.2（nvme-community 1.0.1.0），识别一批不在官方 HCL 上的消费级 NVMe 盘
- **不受支持的 CPU 可安装**：启动参数 `allowLegacyCPU=true`
- **虚拟缓存改小**：`autoPartitionOSDataSize=4096`，ESX-OSData 分区约 4GB（原版默认最大 128GB）
- **管理页面简体中文**：官方 Host Client 自带完整 zh_CN 语言包，登录后在用户名菜单 Settings / Language 选简体中文（浏览器中文时一般自动显示）。安装器为英文（官方无中文语言包）。
- **引导**：BIOS + UEFI 双引导

## 成品信息

| 版本 | 文件 | 大小 | SHA256 |
| --- | --- | --- | --- |
| 8.0U3f | `ESXi-8.0U3f-24784735-custom-rtl-nvme.iso` | 649,396,224 字节（约 620MB） | `75b1e55f401e0edb438be1d9157cb748411e21c2cf81a50557ad78ad5cabe2e7` |
| 8.0U3d | `ESXi-8.0U3d-24585383-custom-rtl-nvme.iso` | 636,878,848 字节（约 607MB） | `6563abf02922add5b6ab7c087eebee3b876105919d934ab13a8359ae9e00e8c3` |

底包为官方 depot.zip，SHA256 与 Broadcom 官方公布一致。

## 验证情况

U3f 版已在虚拟机完整真装验证：安装成功、重启进管理界面、驱动清单含 if-re 与 nvme-community、OSData 分区约 4GB、不受支持 CPU 参数生效，中文管理界面实测正常。U3d 版未单独真装验证。无真实 RTL 网卡/老 NVMe 盘，驱动识别效果以真机实测为准。

## 限制说明

- 不支持 NVMe 协议 1.3 以下的硬盘
- RTL 驱动仅基础连接，无 TSO/LRO/WOL 等卸载功能；RTL8127 为有限测试
- 不受支持 CPU 仍有下限（约 Intel Sandy Bridge / AMD Bulldozer 起，需 XSAVE），更老的加参数也装不了
- Intel 12 代+大小核若启动报错，可能需另加 `cpuUniformityHardCheckPanic=FALSE`（本版未默认加入）
- 非官方定制，仅供技术交流学习，请勿用于生产环境；使用风险自担

## 安装提示

用 Ventoy 或 Rufus 写 U 盘引导安装；升级已有系统时选 `Upgrade ESXi, preserve VMFS datastore`。装完浏览器打开 `https://主机IP/ui` 登录管理。
