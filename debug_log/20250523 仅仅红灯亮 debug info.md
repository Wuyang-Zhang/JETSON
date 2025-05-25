[TOC]

### 原始信息

[2025/05/23 17:38:35.203]  →  memM    )   -= .#̢␄n D ␑0@鬳a␡  ѕɁRCE FW context save task with MB2 loader␍␊
I> dce : oem authentication of header done␍␊
I> strt_pg_num(44816) num_of_pgs(1) read_buf(0x4739400d8)␍␊
I> strt_pg_num(44816) num_of_pgs(8) read_buf(0x4739400d8)␍␊
I> dce : meta-blob integrity check is success.␍␊
I> strt_pg_num(44824) num_of_pgs(512) read_buf(0x4738000c0)␍␊
I> strt_pg_num(45336) num_of_pgs(512) read_buf(0x4738400c0)␍␊
I> dce : will be decompressed at 0x47a000000␍␊
I> version 1 Bin 1 BCheckSum 0 content_size 0 Content ChkSum 1 reserved_00  0␍␊
I> Reserved10 0 BlockMaxSize 5 Reserved11 0␍␊
I> strt_pg_num(45848) num_of_pgs(512) read_buf(0x4738800c0)␍␊
I> dce : decompressed to 12079232 bytes␍␊
I> dce: plain binary integrity check is success␍␊
I> Partition name: A_adsp-fw␍␊
I> Size of partition: 2097152␍␊
I> Binary@ device:3/0 block-58240 (partition size: 0x200000), name: A_adsp-fw␍␊
I> strt_pg_num(58240) num_of_pgs(16) read_buf(0x40067a30)␍␊
I> strt_pg_num(58256) num_of_pgs(800) read_buf(0x47d800000)␍␊
I> dce: Authentication Finalize Done␍␊
I> Binary dce loaded successfully at 0x47a000000␍␊
I> Partition name: A_xusb-fw␍␊
I> Size of partition: 262144␍␊
I> Binary@ device:3/0 block-9472 (partition size: 0x40000), name: A_xusb-fw␍␊
I> strt_pg_num(9472) num_of_pgs(16) read_buf(0x40067a30)␍␊
I> strt_pg_num(9488) num_of_pgs(312) read_buf(0x472f00000)␍␊
I> ape: Authentication Finalize Done␍␊
I> Binary ape loaded successfully at 0x47d800000␍␊
I> Successfully register APE FW context save task with MB2 loader␍␊
I> Partition name: A_pva-fw␍␊
I> Size of partition: 262144␍␊
I> Binary@ device:3/0 block-62336 (partition size: 0x40000), name: A_pva-fw␍␊
I> strt_pg_num(62336) num_of_pgs(16) read_buf(0x40067a30)␍␊
I> xusb: Authentication Finalize Done␍␊
I> Binary xusb loaded successfully at 0x472f00000␍␊
I> Successfully register XUSB FW context save task with MB2 loader␍␊
I> pva-fw : oem authentication of header done␍␊
I> strt_pg_num(62352) num_of_pgs(1) read_buf(0x4739400d8)␍␊
I> strt_pg_num(62352) num_of_pgs(8) read_buf(0x4739400d8)␍␊
I> pva-fw : meta-blob integrity check is success.␍␊
I> strt_pg_num(62360) num_of_pgs(512) read_buf(0x4738000c0)␍␊
I> pva-fw : will be decompressed at 0x473180000␍␊
I> version 1 Bin 1 BCheckSum 0 content_size 0 Content ChkSum 1 reserved_00  0␍␊
I> Reserved10 0 BlockMaxSize 5 Reserved11 0␍␊
I> pva-fw : decompressed to 2156512 bytes␍␊
I> pva-fw: plain binary integrity check is success␍␊
I> pva-fw: Authentication Finalize Done␍␊
I> Binary pva-fw loaded successfully at 0x473180000␍␊
I> Successfully register PVA FW context save task with MB2 loader␍␊
I> Task: Check MC errors␍␊
I> Task: Carveout setup␍␊
I> Program remaining OEM carveouts␍␊
I> Task: Enable FSITHERM␍␊
I> Task: Enable FSI VMON␍␊
I> Task: Validate FSI Therm readings␍␊
I> Task: Restore XUSB sec␍␊
I> Task: Enable FSI SE clock␍␊
I> Task: Initialize SBSA UART CAR␍␊
I> Task: Initialize CPUBL Params␍␊
I> CPUBL-params @ 0x476000000␍␊
I> Task: Ratchet update␍␊
W> Skip ratchet update - OPTIN fuse not set␍␊
I> Task: Prepare eeprom data␍␊
I> Task: Revoke PKC fuse␍␊
I> PKC revoke fuse burn not requested␍␊
I> Task: FSI padctl context save␍␊
W> Skipping FSI padctl config save: fsi not enabled␍␊
I> Task: Unpowergate APE␍␊
W> mb2_unpowergate_ape: skip! APE is in unpowergated state␍␊
I> Task: Memctrl reconfig pending clients␍␊
I> Task: OEM firewalls␍␊
I> OEM firewalls configured␍␊
I> Task: Powergate APE␍␊
I> Powergating APE␍␊
I> Powergate done␍␊
I> Task: OEM firewall restore saved settings␍␊
I> Task: Unhalt AUXPs␍␊
I> Unhalting SPE..␍␊
I> Enabling combined UART ␍␊
␀    spe: early_init␍␊
    vic initialized␍␊
    tsc initialized␍␊
    aon lic initialized␍␊
    spe: tag is 5243985d1b1eb3f06fac6d36bd7e74ac␍␊
    spe: SafeRTOS v8.4␍␊
    spe: init␍␊
    scheduler initialized␍␊
    aon hsp initialized␍␊
    tag initialized␍␊
    tcu initialized␍␊
    bpmp ipc initialized␍␊
    spe: late init␍␊
    cpu_nic clock initialized␍␊
    apb clock initialized␍␊
    pm initialized␍␊
    bpmp hsp initialized␍␊
    top1 hsp initialized␍␊
    ccplex ipc initialized␍␊
    spe: start scheduler␍␊
    ␊
I> Task: Trigger mailbox for PSC-BL1 exit␍␊
I> Sending opcode 0x4d420802 to psc␍␊
I> Received ACK from psc␍␊
I> Task: Start secure NOR provision␍␊
I> Skip Secure NOR provisioning␍␊
I> Task: Trigger load FSI keyblob␍␊
I> Task: Complete load FSI keyblob␍␊
I> Task: MB2-PSC_FW Key Manager Init␍␊
I> Sending opcode OP_PSC_KEY_MANAGER to psc-fw␍␊
I> Sending opcode 0x4b45594d to psc␍␊
  ␊
hwwdt_init: WDT boot cfg 0x710010 sts 0x10␍␊
bpmp: socket 0␍␊
bpmp: base binary md5 is da583751bbfe2b7f6e204562d97ff39e␍␊
bpmp: combined binary md5 is dc3fd3cac60f9b918e11d435834d12a3␍␊
bpmp: firmware tag is dc3fd3cac60f9b918e11-da583751bbf␍␊
initialized vwdt␍␊
initialized mail_early␍␊
initialized fuse␍␊
initialized vfrel␍␊
initialized adc␍␊
fmon_populate_monitors: found 199 monitors␍␊
initialized fmon␍␊
initialized mc␍␊
initialized reset␍␊
initialized uphy_early␍␊
initialized emc_early␍␊
initialized pm␍␊
465 clocks registered␍␊
initialized clk_mach␍␊
initialized clk_cal_early␍␊
initialized clk_mach_early_config␍␊
initialized io_dpd␍␊
initialized soctherm␍␊
initialized regime␍␊
initialized i2c␍␊
vrmon_dt_init: vrmon node not found␍␊
vrmon_chk_boot_state: found 0 rail monitors␍␊
initialized vrmon␍␊
initialized regulator␍␊
  I> Received ACK from psc␍␊
I> Task: Unhalt FSI␍␊
I> FSI unhalt skipped␍␊
I> Task: Unhalt AUXPs␍␊
I> Unhalting RCE␍␊
I> RCE unhalt successful␍␊
I> Unhalting DCE␍␊
I> DCE unhalt successful␍␊
I> APE unhalt skipped␍␊
I> Tas  initialized avfs_clk_platform␍␊
initialized powergate␍␊
  k:   [     2.553589] Camera-FW on t234-rce-safe started␍␊
  ini  TCU early console enabled.␍␊
  tialized dvs␍␊
initialized clk_mach_config␍␊
initialized suspend␍␊
initialized strap␍␊
initialized mce_dbell␍␊
  Load HV/CPUBL␍␊
I> Task: Load TOS␍␊
I> Task: Trigger load TSEC leyblob␍␊
I> Sending opcode 0x53535452 to psc␍␊
I> Sent opcode to psc␍␊
I> Task: Load and authenticate registered FWs␍␊
I> Partition name: A_cpu-bootloader␍␊
  ␊
  I> Size of partition: 3670016␍␊
I> Binary@ device:3/0 block-24832 (partition size: 0x380000), name: A_cpu-bootloader␍␊
I> strt_pg_num(24832) num_of_pgs(16) read_buf(0x40067a30)␍␊
I> cpubl : oem authentication   initialized emc␍␊
initialized emc_mrq␍␊
  of header done␍␊
I> strt_pg_num(248  initialized clk_cal␍␊
initialized uphy_dt␍␊
initialized uphy_mrq␍␊
HSIO UPHY reset has been de-asserted 0x0␍␊
initialized uphy␍␊
  DCE Started␍␊
DCE_R5_In  initialized pg_late␍␊
initialized pg_mrq_init␍␊
swdtimer_init: reg polling start w period 47 ms␍␊
initialized swdtimer␍␊
initialized hwwdt_late␍␊
initialized bwmgr␍␊
initialized thermal_host_trip␍␊
initialized thermal_mrq␍␊
initialized oc_mrq␍␊
initialized reset_mrq␍␊
initialized mail_mrq␍␊
initialized fmon_mrq␍␊
initialized clk_mrq␍␊
initialized avfs_mrq␍␊
initialized i2c_mrq␍␊
initialized tag_mrq␍␊
initialized bwmgr_mrq␍␊
initialized console_mrq␍␊
missing prod DT calibration data for 199 fmons␍␊
initialized clk_sync_fmon_post␍␊
  48) num_of_pgs(1) read_buf(0x473943c98)␍␊
  it␍␊
MPU enabled␍␊
DCE_SW_Init␍␊
  I> strt_pg_num(248  initialized clk_cal_late␍␊
initialized noc_late␍␊
initialized cvc␍␊
  48) num_of_pgs(8) read_buf(0x4739  initialized avfs_clk_mach_post␍␊
initialized avfs_clk_platform_post␍␊
initialized cvc_late␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 0/2 have not matching zones 0/1␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 0/3 have not matching zone list sizes 1/3␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 0/3 have not matching zones 0/2␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 2/0 have not matching zones 1/0␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 2/3 have not matching zone list sizes 1/3␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 2/3 have not matching zones 1/2␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 3/0 have not matching zone list sizes 3/1␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 3/0 have not matching zones 2/0␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 3/2 have not matching zone list sizes 3/1␍␊
WARNING @ [platform/drivers/rm/rm.c]: shared rails 3/2 have not matching zones 2/1␍␊
initialized rm␍␊
initialized console_late␍␊
handling unreferenced clks␍␊
enable can1_core␍␊
enable can1_host␍␊
enable can2_core␍␊
enable can2_host␍␊
enable pwm3␍␊
enable sdmmc4_axicif␍␊
enable mss_encrypt␍␊
enable maud␍␊
enable pllg_ref␍␊
enable dsi_core  [     2.785271] Camera-FW on t234-rce-safe ready SHA1=e2238c99 (crt 12.420 ms,  ␍␊
enable aza_2xbit␍␊
enable xusb_ss␍␊
enable xusb_fs␍␊
enable xusb_falcon␍␊
enable   total boot 245.173 ms)␍␊
   xusb_core_mux␍␊
enable dsi_lp␍␊
initialized clk_mach_post␍␊
initialized pg_post␍␊
initialized regulator_post␍␊
initialized profile␍␊
initialized mrq␍␊
initialized patrol_scrubber␍␊
initialized cactmon␍␊
initialized extras_post␍␊
bpmp: init complete␍␊
  43c98)␍␊
  Admin Task Init␍␊
Admin Task Init compl  I> cpubl : meta-blob integrity check is success.␍␊
I> strt_pg_num(24856) num_of_pgs(512) read_buf(0x473803c80)␍␊
  ete␍␊
Print Task Init␍␊
RM Task Init␍␊
SHA Task   I> strt_pg_num(25368) num_of_pgs(512) read_buf(0x473843c80)␍␊
  Init␍␊
Admin Tas  I> cpubl : will be decompressed at 0x472000000␍␊
I> version 1 Bin 1 BCheckSum 0  k Started␍␊
DCE SC7 SHA Enabled␍␊
RM Task Started␍␊
RM Task Running␍␊
Print Task S   content_size 0 Content ChkSum 1 reserved_00  0␍␊
I> Reserved10 0 BlockMaxSize 5 Reserved11 0␍␊
  tarted␍␊
Print Task Running␍␊
SHA Task Started␍␊
DCE: FW Boot Complete␍␊
Admin Task Running␍␊
SHA Task Running␍␊
  I> strt_pg_num(25880) num_of_pgs(512) read_buf(0x473883c80)␍␊
I> strt_pg_num(26392) num_of_pgs(512) read_buf(0x4738c3c80)␍␊
I> strt_pg_num(26904) num_of_pgs(512) read_buf(0x473903c80)␍␊
I> strt_pg_num(27416) num_of_pgs(512) read_buf(0x473803c80)␍␊
I> strt_pg_num(27928) num_of_pgs(512) read_buf(0x473843c80)␍␊
I> strt_pg_num(28440) num_of_pgs(512) read_buf(0x473883c80)␍␊
I> strt_pg_num(28952) num_of_pgs(512) read_buf(0x4738c3c80)␍␊
I> strt_pg_num(29464) num_of_pgs(512) read_buf(0x473903c80)␍␊
I> strt_pg_num(29976) num_of_pgs(512) read_buf(0x473803c80)␍␊
I> strt_pg_num(30488) num_of_pgs(512) read_buf(0x473843c80)␍␊
I> strt_pg_num(31000) num_of_pgs(512) read_buf(0x473883c80)␍␊
I> cpubl : decompressed to 3543168 bytes␍␊
I> cpubl: plain binary integrity check is success␍␊
I> Partition name: A_secure-os␍␊
I> Size of partition: 4194304␍␊
I> Binary@ device:3/0 block-32000 (partition size: 0x400000), name: A_secure-os␍␊
I> strt_pg_num(32000) num_of_pgs(16) read_buf(0x40067a30)␍␊
I> strt_pg_num(32016) num_of_pgs(3672) read_buf(0xc1d35000   

[2025/05/23 17:38:35.426]  →  )␍␊
I> MB2-params @ 0x40060000␍␊
I> NSDRAM carveout base: 0x80000000, size: 0x3f25f0000␍␊
I> cpubl_params: nsdram: carveout: 1, encryption: 1␍␊
I> cpubl: Authentication Finalize Done␍␊
I> Binary cpubl loaded successfully at 0x472000000␍␊
I> tos: Authentication Finalize Done␍␊
I> Binary tos loaded successfully at 0xc1d35000␍␊
I> Relocating OP-TEE dtb from: 0xc1eff180 to 0xbe040020, size: 0x2754␍␊
I> [0] START: 0x80000000, SIZE: 0x3f25f0000␍␊
I> [1] START: 0x476000000, SIZE: 0x2000000␍␊
I> Setting NS memory ranges to OP-TEE dtb finished.␍␊
I> Partition name: A_eks␍␊
I> Size of partition: 262144␍␊
I> Binary@ device:3/0 block-44288 (partition size: 0x40000), name: A_eks␍␊
I> strt_pg_num(44288) num_of_pgs(16) read_buf(0x40067a30)␍␊
I> strt_pg_num(44304) num_of_pgs(8) read_buf(0xbe020000)␍␊
I> eks: Authentication Finalize Done␍␊
I> Binary eks loaded successfully at 0xbe020000␍␊
I> EKB detected (length: 0x410) @ VA:0xbe020000␍␊
I> Task: Add cpubl params integrity check␍␊
I> Added cpubl params digest.␍␊
I> Task: Prepare TOS params␍␊
I> Setting EKB blob info to OPTEE dtb finished.␍␊
I> Setting OPTEE arg3: 0xbe040020␍␊
I> NVRNG: Health check success␍␊
I> NVRNG: Health check success␍␊
I> Task: OEM SC7 context save␍␊
I> OEM sc7 context saved␍␊
I> Task: Disable MSS perf stats␍␊
I> Task: Program display sticky bits␍␊
I> Task: Storage device deinit␍␊
I> Task: SMMU init␍␊
I> Task: Program GICv3 registers␍␊
I> Task: Audit firewall settings␍␊
I> Task: Bootchain failure check␍␊
I> Current Boot-Chain Slot: 0␍␊
I> BR-BCT Boot-Chain is 0, and status is 1. Set UPDATE_BRBCT bit to 0␍␊
I> Task: Burn RESERVED_ODM0 fuse␍␊
I> Task: Lock fusing␍␊
I> Task: Clear dec source key␍␊
I> MB2 finished␊
␍␊
  NOTICE:  BL31: v2.8(release):e12e3fa93␍␊
NOTICE:  BL31: Built : 21:01:44, Sep 12 2024␍␊
[2025/05/23 17:38:35.590]  →  I/TC: ␍␊
I/TC: Non-secure external DT found␍␊␊
␊
[2025/05/23 17:38:35.744]  →  I/TC: OP-TEE version: 4.2 (gcc version 11.3.0 (Buildroot 2022.08)) #2 Fri Sep 13 04:10:17 UTC 2024 aarch64␍␊
I/TC: WARNING: This OP-TEE configuration might be insecure!␍␊
I/TC: WARNING: Please check https://optee.readthedocs.io/en/latest/architecture/porting_guidelines.html␍␊
I/TC: Primary CPU initializing␍␊

[2025/05/23 17:38:36.054]  →  I/TC: Test OEM keys are being used. This is insecure for shipping products!␍␊
I/TC: fTPM ID is not enabled.␍␊
I/TC: ftpm-helper PTA: fTPM DT or EKB is not available. fTPM provisioning is not supported.␍␊
I/TC: Primary CPU switching to normal world boot␍␊
  ␊
Jetson UEFI firmware (version 36.4.0-gcid-37537400 built on 2024-09-13T04:02:39+00:00)␍␊
␊


␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
  I/TC: Reserved shared memory is disabled␍␊
I/TC: Dynamic shared memory is enabled␍␊
I/TC: Normal World virtualization support is disabled␍␊
I/TC: Asynchronous notifications are disabled␍␊

[2025/05/23 17:36:52.397]  →  I/TC: WARNING: Test UEFI variable auth key is being used !␍␊
I/TC: WARNING: UEFI variable protection is not fully enabled !␍␊

ASSERT [FvbNorFlashStandaloneMm] /out/nvidia/optee_ftpm.t234-uefi/StandaloneMmOptee_RELEASE/edk2-nvidia/Silicon/NVIDIA/Drivers/FvbNorFlashDxe/FvbNorFlashStandaloneMm.c(937): ((BOOLEAN)(0==1))␍␊

------

### 中文

[2025/05/23 17:38:35.203]  →  memM    )   -= .#̢␄n D ␑0@鬳a␡  ѕɁRCE 固件上下文保存任务与 MB2 加载程序␍␊
I> dce : OEM 对头部的身份验证已完成␍␊
I> 起始页号(44816) 页数(1) 读取缓冲区(0x4739400d8)␍␊
I> 起始页号(44816) 页数(8) 读取缓冲区(0x4739400d8)␍␊
I> dce : 元数据块完整性检查成功。␍␊
I> 起始页号(44824) 页数(512) 读取缓冲区(0x4738000c0)␍␊
I> 起始页号(45336) 页数(512) 读取缓冲区(0x4738400c0)␍␊
I> dce : 将在 0x47a000000 处解压缩␍␊
I> 版本 1 二进制文件 1 二进制文件校验和 0 内容大小 0 内容校验和 1保留值_00  0␍␊
I> 保留值10 0 块最大大小 5 保留值11 0␍␊
I> 起始页号(45848) 页数(512) 读取缓冲区(0x4738800c0)␍␊
I> dce : 解压缩到 12079232 字节␍␊
I> dce: 平面二进制文件完整性检查成功␍␊
I> 分区名称: A_adsp-fw␍␊
I> 分区大小: 2097152␍␊
I> 二进制文件位于设备:3/0 块-58240 (分区大小: 0x200000), 名称: A_adsp-fw␍␊
I> 起始页号(58240) 页数(16) 读取缓冲区(0x40067a30)␍␊
I> 起始页号(58256) 页数(800) 读取缓冲区(0x47d800000)␍␊
I> dce: 身份验证最终完成␍␊
I> 二进制文件 dce 成功加载到 0x47a000000␍␊
I> 分区名称: A_xusb-fw␍␊
I> 分区大小: 262144␍␊
I> 二进制文件位于设备:3/0 块-9472 (分区大小: 0x40000), 名称: A_xusb-fw␍␊
I> 起始页号(9472) 页数(16) 读取缓冲区(0x40067a30)␍␊
I> 起始页号(9488) 页数(312) 读取缓冲区(0x472f00000)␍␊
I> ape: 身份验证最终完成␍␊
I> 二进制文件 ape 成功加载到 0x47d800000␍␊
I> 成功注册 APE 固件上下文保存任务与 MB2 加载程序␍␊
I> 分区名称: A_pva-fw␍␊
I> 分区大小: 262144␍␊
I> 二进制文件位于设备:3/0 块-62336 (分区大小: 0x40000), 名称: A_pva-fw␍␊
I> 起始页号(62336) 页数(16) 读取缓冲区(0x40067a30)␍␊
I> xusb: 身份验证最终完成␍␊
I> 二进制文件 xusb 成功加载到 0x472f00000␍␊
I> 成功注册 XUSB 固件上下文保存任务与 MB2 加载程序␍␊
I> pva-fw : OEM 对头部的身份验证已完成␍␊
I> 起始页号(62352) 页数(1) 读取缓冲区(0x4739400d8)␍␊
I> 起始页号(62352) 页数(8) 读取缓冲区(0x4739400d8)␍␊
I> pva-fw : 元数据块完整性检查成功。␍␊
I> 起始页号(62360) 页数(512) 读取缓冲区(0x4738000c0)␍␊
I> pva-fw : 将在 0x473180000 处解压缩␍␊
I> 版本 1 二进制文件 1 二进制文件校验和 0 内容大小 0 内容校验和 1保留值_00  0␍␊
I> 保留值10 0 块最大大小 5 保留值11 0␍␊
I> pva-fw : 解压缩到 2156512 字节␍␊
I> pva-fw: 平面二进制文件完整性检查成功␍␊
I> pva-fw: 身份验证最终完成␍␊
I> 二进制文件 pva-fw 成功加载到 0x473180000␍␊
I> 成功注册 PVA 固件上下文保存任务与 MB2 加载程序␍␊
I> 任务: 检查 MC 错误␍␊
I> 任务: 划分保留内存区域␍␊
I> 编程剩余 OEM 划分保留内存区域␍␊
I> 任务: 启用 FSITHERM␍␊
I> 任务: 启用 FSI VMON␍␊
I> 任务: 验证 FSI 温度读数␍␊
I> 任务: 恢复 XUSB 安全性␍␊
I> 任务: 启用 FSI SE 时钟␍␊
I> 任务: 初始化 SBSA UART CAR␍␊
I> 任务: 初始化 CPUBL 参数␍␊
I> CPUBL-参数位于 0x476000000␍␊
I> 任务: 更新保险丝熔断设置␍␊
W> 跳过更新保险丝熔断设置 - 未设置 OPTIN 保险丝␍␊
I> 任务: 准备 EEPROM 数据␍␊
I> 任务: 撤销 PKC 保险丝熔断设置␍␊
I> 未请求 PKC 保险丝熔断设置撤销␍␊
I> 任务: 保存 FSI padctl 配置␍␊
W> 跳过保存 FSI padctl 配置: fsi 未启用␍␊
I> 任务: 取消对 APE 的电源门控␍␊
W> mb2_unpowergate_ape: 跳过! APE 处于未电源门控状态␍␊
I> 任务: 重新配置内存控制器挂起的客户端␍␊
I> 任务: OEM 防火墙␍␊
I> OEM 防火墙已配置␍␊
I> 任务: 对 APE 进行电源门控␍␊
I> 对 APE 进行电源门控␍␊
I> 电源门控完成␍␊
I> 任务: 恢复 OEM 防火墙保存的设置␍␊
I> 任务: 取消对 AUXPs 的挂起␍␊
I> 取消对 SPE 的挂起..␍␊
I> 启用组合 UART ␍␊
␀    spe: 早期初始化␍␊
    vic 已初始化␍␊
    tsc 已初始化␍␊
    aon lic 已初始化␍␊
    spe: 标签为 5243985d1b1eb3f06fac6d36bd7e74ac␍␊
    spe: SafeRTOS v8.4␍␊
    spe: 初始化␍␊
    调度程序已初始化␍␊
    aon hsp 已初始化␍␊
    标签已初始化␍␊
    tcu 已初始化␍␊
    bpmp ipc 已初始化␍␊
    spe: 晚期初始化␍␊
    cpu_nic 时钟已初始化␍␊
    apb 时钟已初始化␍␊
    pm 已初始化␍␊
    bpmp hsp 已初始化␍␊
    top1 hsp 已初始化␍␊
    ccplex ipc 已初始化␍␊
    spe: 启动调度程序␍␊
    ␊
I> 任务: 触发 PSC-BL1 退出的邮箱␍␊
I> 向 psc 发送操作码 0x4d420802␍␊
I> 收到来自 psc 的确认信号␍␊
I> 任务: 开始安全 NOR 配置␍␊
I> 跳过安全 NOR 配置␍␊
I> 任务: 触发加载 FSI 密钥Blob␍␊
I> 任务: 完成加载 FSI 密钥Blob␍␊
I> 任务: MB2-PSC_FW 密钥管理器初始化␍␊
I> 向 psc-fw 发送操作码 OP_PSC_KEY_MANAGER␍␊
I> 向 psc 发送操作码 0x4b45594d␍␊
  ␊
hwwdt_init: WDT 引导配置 0x710010 状态 0x10␍␊
bpmp: 套接字 0␍␊
bpmp: 基础二进制文件的 md5 值为 da583751bbfe2b7f6e204562d97ff39e␍␊
bpmp: 组合二进制文件的 md5 值为 dc3fd3cac60f9b918e11d435834d12a3␍␊
bpmp: 固件标签为 dc3fd3cac60f9b918e11-da583751bbf␍␊
已初始化 vwdt␍␊
已初始化 mail_early␍␊
已初始化 fuse␍␊
已初始化 vfrel␍␊
已初始化 adc␍␊
fmon_populate_monitors: 找到 199 个监控器␍␊
已初始化 fmon␍␊
已初始化 mc␍␊
已初始化 reset␍␊
已初始化 uphy_early␍␊
已初始化 emc_early␍␊
已初始化 pm␍␊
已注册 465 个时钟␍␊
已初始化 clk_mach␍␊
已初始化 clk_cal_early␍␊
已初始化 clk_mach_early_config␍␊
已初始化 io_dpd␍␊
已初始化 soctherm␍␊
已初始化 regime␍␊
已初始化 i2c␍␊
vrmon_dt_init: 未找到 vrmon 节点␍␊
vrmon_chk_boot_state: 找到 0 个电源轨监控器␍␊
已初始化 vrmon␍␊
已初始化 regulator␍␊
  I> 收到来自 psc 的确认信号␍␊
I> 任务: 取消对 FSI 的挂起␍␊
I> 跳过取消对 FSI 的挂起␍␊
I> 任务: 取消对 AUXPs 的挂起␍␊
I> 取消对 RCE 的挂起␍␊
I> RCE 挂起取消成功␍␊
I> 取消对 DCE 的挂起␍␊
I> DCE 挂起取消成功␍␊
I> APE 挂起取消跳过␍␊
I> Tas 已初始化 avfs_clk_platform␍␊
已初始化 powergate␍␊
  k:   [     2.553589] 相机-FW 在 t234-rce-safe 上启动␍␊
  ini  TCU 早期控制台已启用。␍␊
  tialized dvs␍␊
已初始化 clk_mach_config␍␊
已初始化 suspend␍␊
已初始化 strap␍␊
已初始化 mce_dbell␍␊
  加载 HV/CPUBL␍␊
I> 任务: 加载 TOS␍␊
I> 任务: 触发加载 TSEC 密钥Blob␍␊
I> 向 psc 发送操作码 0x53535452␍␊
I> 已向 psc 发送操作码␍␊
I> 任务: 加载和身份验证已注册的固件␍␊
I> 分区名称: A_cpu-bootloader␍␊
  ␊
  I> 分区大小: 3670016␍␊
I> 二进制文件位于设备:3/0 块-24832 (分区大小: 0x380000), 名称: A_cpu-bootloader␍␊
I> 起始页号(24832) 页数(16) 读取缓冲区(0x40067a30)␍␊
I> cpubl : OEM 对头部的身份验证已初始化 emc␍␊
已初始化 emc_mrq␍␊
  完成␍␊
I> 起始页号(248  已初始化 clk_cal␍␊
已初始化 uphy_dt␍␊
已初始化 uphy_mrq␍␊
HSIO UPHY 复位已取消断言 0x0␍␊
已初始化 uphy␍␊
  DCE 已启动␍␊
DCE_R5_入  已初始化 pg_late␍␊
已初始化 pg_mrq_init␍␊
swdtimer_init: 开始轮询寄存器，周期为 47 毫秒␍␊
已初始化 swdtimer␍␊
已初始化 hwwdt_late␍␊
已初始化 bwmgr␍␊
已初始化 thermal_host_trip␍␊
已初始化 thermal_mrq␍␊
已初始化 oc_mrq␍␊
已初始化 reset_mrq␍␊
已初始化 mail_mrq␍␊
已初始化 fmon_mrq␍␊
已初始化 clk_mrq␍␊
已初始化 avfs_mrq␍␊
已初始化 i2c_mrq␍␊
已初始化 tag_mrq␍␊
已初始化 bwmgr_mrq␍␊
已初始化 console_mrq␍␊
缺少 199 个 fmons 的生产 DT 校准数据␍␊
已初始化 clk_sync_fmon_post␍␊
  48) 页数(1) 读取缓冲区(0x473943c98)␍␊
  其它任务␍␊
MPU 已启用␍␊
DCE_SW_Init␍␊
  I> 起始页号(248  已初始化 clk_cal_late␍␊
已初始化 noc_late␍␊
已初始化 cvc␍␊
  48) 页数(8) 读取缓冲区(0x4739  已初始化 avfs_clk_mach_post␍␊
已初始化 avfs_clk_platform_post␍␊
已初始化 cvc_late␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 0/2 的区域不匹配 0/1␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 0/3 的区域列表大小不匹配 1/3␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 0/3 的区域不匹配 0/2␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 2/0 的区域不匹配 1/0␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 2/3 的区域列表大小不匹配 1/3␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 2/3 的区域不匹配 1/2␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 3/0 的区域列表大小不匹配 3/1␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 3/0 的区域不匹配 2/0␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 3/2 的区域列表大小不匹配 3/1␍␊
警告 @ [platform/drivers/rm/rm.c]: 共享电源轨 3/2 的区域不匹配 2/1␍␊
已初始化 rm␍␊
已初始化 console_late␍␊
处理未引用的时钟␍␊
启用 can1_core␍␊
启用 can1_host␍␊
启用 can2_core␍␊
启用 can2_host␍␊
启用 pwm3␍␊
启用 sdmmc4_axicif␍␊
启用 mss_encrypt␍␊
启用 maud␍␊
启用 pllg_ref␍␊
启用 dsi_core  [     2.785271] 相机-FW 在 t234-rce-safe 上已就绪 SHA1=e2238c99 (crt 12.420 ms,  ␍␊
启用 aza_2xbit␍␊
启用 xusb_ss␍␊
启用 xusb_fs␍␊
启用 xusb_falcon␍␊
启用   总引导时间为 245.173 毫秒)␍␊
   xusb_core_mux␍␊
启用 dsi_lp␍␊
已初始化 clk_mach_post␍␊
已初始化 pg_post␍␊
已初始化 regulator_post␍␊
已初始化 profile␍␊
已初始化 mrq␍␊
已初始化 patrol_scrubber␍␊
已初始化 cactmon␍␊
已初始化 extras_post␍␊
bpmp: 初始化完成␍␊
  43c98)␍␊
  管理任务初始化␍␊
管理任务初始化完成  I> cpubl : 元数据块完整性检查成功。␍␊
I> 起始页号(24856) 页数(512) 读取缓冲区(0x473803c80)␍␊
  等等␍␊
打印任务初始化␍␊
RM 任务初始化␍␊
SHA 任务   I> 起始页号(25368) 页数(512) 读取缓冲区(0x473843c80)␍␊
  初始化␍␊
管理任  I> cpubl : 将在 0x472000000 处解压缩␍␊
I> 版本 1 二进制文件 1 二进制文件校验和 0  k 开始␍␊
DCE SC7 SHA 已启用␍␊
RM 任务已启动␍␊
RM 任务正在运行␍␊
打印任务 S   内容大小 0 内容校验和 1 保留值_00  0␍␊
I> 保留值10 0 块最大大小 5 保留值11 0␍␊
  tarted␍␊
打印任务正在运行␍␊
SHA 任务已启动␍␊
DCE: 固件引导完成␍␊
管理任务正在运行␍␊
SHA 任务正在运行␍␊
  I> 起始页号(25880) 页数(512) 读取缓冲区(0x473883c80)␍␊
I> 起始页号(26392) 页数(512) 读取缓冲区(0x4738c3c80)␍␊
I> 起始页号(26904) 页数(512) 读取缓冲区(0x473903c80)␍␊
I> 起始页号(27416) 页数(512) 读取缓冲区(0x473803c80)␍␊
I> 起始页号(27928) 页数(512) 读取缓冲区(0x473843c80)␍␊
I> 起始页号(28440) 页数(512) 读取缓冲区(0x473883c80)␍␊
I> 起始页号(28952) 页数(512) 读取缓冲区(0x4738c3c80)␍␊
I> 起始页号(29464) 页数(512) 读取缓冲区(0x473903c80)␍␊
I> 起始页号(29976) 页数(512) 读取缓冲区(0x473803c80)␍␊
I> 起始页号(30488) 页数(512) 读取缓冲区(0x473843c80)␍␊
I> 起始页号(31000) 页数(512) 读取缓冲区(0x473883c80)␍␊
I> cpubl : 解压缩到 3543168 字节␍␊
I> cpubl: 平面二进制文件完整性检查成功␍␊
I> 分区名称: A_secure-os␍␊
I> 分区大小: 4194304␍␊
I> 二进制文件位于设备:3/0 块-32000 (分区大小: 0x400000), 名称: A_secure-os␍␊
I> 起始页号(32000) 页数(16) 读取缓冲区(0x40067a30)␍␊
I> 起始页号(32016) 页数(3672) 读取缓冲区(0xc1d35000   

[2025/05/23 17:38:35.426]  →  )␍␊
I> MB2-params 位于 0x40060000␍␊
I> NSDRAM 划分保留内存区域基址: 0x80000000, 大小: 0x3f25f0000␍␊
I> cpubl_params: nsdram: 划分保留内存区域: 1, 加密: 1␍␊
I> cpubl: 身份验证最终完成␍␊
I> 二进制文件 cpubl 成功加载到 0x472000000␍␊
I> tos: 身份验证最终完成␍␊
I> 二进制文件 tos 成功加载到 0xc1d35000␍␊
I> 重新定位 OP-TEE dtb 从: 0xc1eff180 到 0xbe040020, 大小: 0x2754␍␊
I> [0] 起始地址: 0x80000000, 大小: 0x3f25f0000␍␊
I> [1] 起始地址: 0x476000000, 大小: 0x2000000␍␊
I> 设置 NS 内存范围到 OP-TEE dtb 已完成。␍␊
I> 分区名称: A_eks␍␊
I> 分区大小: 262144␍␊
I> 二进制文件位于设备:3/0 块-44288 (分区大小: 0x40000), 名称: A_eks␍␊
I> 起始页号(44288) 页数(16) 读取缓冲区(0x40067a30)␍␊
I> 起始页号(44304) 页数(8) 读取缓冲区(0xbe020000)␍␊
I> eks: 身份验证最终完成␍␊
I> 二进制文件 eks 成功加载到 0xbe020000␍␊
I> 检测到 EKB (长度: 0x410) @ VA:0xbe020000␍␊
I> 任务: 添加 cpubl 参数完整性检查␍␊
I> 已添加 cpubl 参数摘要。␍␊
I> 任务: 准备 TOS 参数␍␊
I> 设置 EKB blob 信息到 OPTEE dtb 已完成。␍␊
I> 设置 OPTEE arg3: 0xbe040020␍␊
I> NVRNG: 健康检查成功␍␊
I> NVRNG: 健康检查成功␍␊
I> 任务: OEM SC7 上下文保存␍␊
I> OEM sc7 上下文已保存␍␊
I> 任务: 禁用 MSS 性能统计␍␊
I> 任务: 编程显示粘滞位␍␊
I> 任务: 存储设备反初始化␍␊
I> 任务: SMMU 初始化␍␊
I> 任务: 编程 GICv3 寄存器␍␊
I> 任务: 审核防火墙设置␍␊
I> 任务: 引导链故障检查␍␊
I> 当前引导链槽: 0␍␊
I> BR-BCT 引导链为 0，状态为 1。将 UPDATE_BRBCT 位设置为 0␍␊
I> 任务: 烧录 RESERVED_ODM0 保险丝␍␊
I> 任务: 锁定保险丝熔断设置␍␊
I> 任务: 清除解密源密钥␍␊
I> MB2 已完成␍␊
␍␊
  注意:  BL31: v2.8(发布版):e12e3fa93␍␊
注意:  BL31: 构建时间: 21:01:44, 2024 年 9 月 12 日␍␊
[2025/05/23 17:38:35.590]  →  I/TC: ␍␊
I/TC: 找到非安全外部 DT␊
␊
[2025/05/23 17:38:35.744]  →  I/TC: OP-TEE 版本: 4.2 (gcc 版本 11.3.0 (Buildroot 2022.08)) #2 2024 年 9 月 13 日 04:10:17 UTC aarch64␍␊
I/TC: 警告: 此 OP-TEE 配置可能不安全!␍␊
I/TC: 请检查 <url id="d0o4iehic4udj2hmhlqg" type="url" status="parsed" title="移植指南 — OP-TEE 文档" wc="19875">https://optee.readthedocs.io/en/latest/architecture/porting_guidelines.html</url> ␍␊
I/TC: 主 CPU 正在初始化␍␊

[2025/05/23 17:38:36.054]  →  I/TC: 正在使用测试 OEM 密钥。这对出货产品来说是不安全的!␍␊
I/TC: fTPM ID 未启用。␍␊
I/TC: ftpm-helper PTA: fTPM DT 或 EKB 不可用。fTPM 配置不支持。␍␊
I/TC: 主 CPU 切换到正常世界引导␍␊
  ␊
Jetson UEFI 固件 (版本 36.4.0-gcid-37537400 构建于 2024-09-13T04:02:39+00:00)␍␊
␊



␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
␊
  I/TC: 已禁用保留共享内存␍␊
I/TC: 已启用动态共享内存␍␊
I/TC: 已禁用正常世界虚拟化支持␍␊
I/TC: 已禁用异步通知␍␊

[2025/05/23 17:36:52.397]  →  I/TC: 警告: 正在使用测试 UEFI 变量身份验证密钥!␍␊
I/TC: 警告: UEFI 变量保护未完全启用!␍␊

断言 [FvbNorFlashStandaloneMm] /out/nvidia/optee_ftpm.t234-uefi/StandaloneMmOptee_RELEASE/edk2-nvidia/Silicon/NVIDIA/Drivers/FvbNorFlashDxe/FvbNorFlashStandaloneMm.c(937): ((BOOLEAN)(0==1))␍␊

### 回答

关机重启后只显示有供电，但是进不去系统，屏幕什么也不显示

***

之前用的是 6.1 版本吗？

这个报错我查了下nvidia 官方论坛也有相关现象，版本的bug，在断电关机的情况下有极低的概率会出现qspi访问越界导致这个情况，出现之后只能通过重刷系统解决。

![f1b37fddb97534dd5ae466c0c9cbef4](image/20250523 仅仅红灯亮 debug info/f1b37fddb97534dd5ae466c0c9cbef4.png)

------

可是我是通过power off 按钮关机， 不是直接断电的

***

请问哪种关机方式能避免出现各种各样的问题呢。每次关机重启几乎都有问题 ，因为这已经是一周内的第三次了，，， 有点频繁了有点 

***

这样么？ 我看nvidia论坛上反馈的 都是断电之后开机出现的。
建议是先重刷一下 ，然后先在不配置任何环境的情况下 多重启几次测试看看是否还会有同样情况