# Booting Log
```text
Uncompressing Linux... done, booting the kernel.
[    0.000000] Booting Linux on physical CPU 0xf00
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Initializing cgroup subsys cpuacct
[    0.000000] Linux version 4.1.17-v7+ (dc4@dc4-XPS13-9333) (gcc version 4.8.3 20140303 (prerelease) (crosstool-NG linaro-1.13.1+bzr2650 - Linaro
GCC 2014.03) ) #838 SMP Tue Feb 9 13:15:09 GMT 2016
[    0.000000] CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=10c5387d
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[    0.000000] Machine model: Raspberry Pi 2 Model B Rev 1.1
[    0.000000] cma: Reserved 8 MiB at 0x3a400000
[    0.000000] Memory policy: Data cache writealloc
[    0.000000] [bcm2709_smp_init_cpus] enter (9420->f3003010)
[    0.000000] [bcm2709_smp_init_cpus] ncores=4
[    0.000000] PERCPU: Embedded 12 pages/cpu @bafb1000 s20416 r8192 d20544 u49152
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 239540
[    0.000000] Kernel command line: dma.dmachans=0x7f35 bcm2708_fb.fbwidth=656 bcm2708_fb.fbheight=416 bcm2709.boardrev=0xa01041 bcm2709.serial=0xe
467606e smsc95xx.macaddr=B8:27:EB:67:60:6E bcm2708_fb.fbswap=1 bcm2709.uart_clock=3000000 bcm2709.disk_led_gpio=47 bcm2709.disk_led_active_low=0 sd
hci-bcm2708.emmc_clock_freq=250000000 vc_mem.mem_base=0x3dc00000 vc_mem.mem_size=0x3f000000  dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tt
y1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
[    0.000000] PID hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
[    0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
[    0.000000] Memory: 939508K/966656K available (5944K kernel code, 534K rwdata, 1660K rodata, 440K init, 757K bss, 18956K reserved, 8192K cma-res
erved)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
[    0.000000]     vmalloc : 0xbb800000 - 0xff000000   (1080 MB)
[    0.000000]     lowmem  : 0x80000000 - 0xbb000000   ( 944 MB)
[    0.000000]     modules : 0x7f000000 - 0x80000000   (  16 MB)
[    0.000000]       .text : 0x80008000 - 0x807753c4   (7605 kB)
[    0.000000]       .init : 0x80776000 - 0x807e4000   ( 440 kB)
[    0.000000]       .data : 0x807e4000 - 0x80869a68   ( 535 kB)
[    0.000000]        .bss : 0x8086c000 - 0x8092975c   ( 758 kB)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] Hierarchical RCU implementation.
[    0.000000]  Additional per-CPU info printed with stalls.
[    0.000000] NR_IRQS:608
[    0.000000] Architected cp15 timer(s) running at 19.20MHz (phys).
[    0.000000] clocksource arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x46d987e47, max_idle_ns: 440795202767 ns
[    0.000010] sched_clock: 56 bits at 19MHz, resolution 52ns, wraps every 4398046511078ns
[    0.000031] Switching to timer-based delay loop, resolution 52ns
[    0.000311] Console: colour dummy device 80x30
[    0.001507] console [tty1] enabled
[    0.001565] Calibrating delay loop (skipped), value calculated using timer frequency.. 38.40 BogoMIPS (lpj=192000)
[    0.001641] pid_max: default: 32768 minimum: 301
[    0.002015] Mount-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.002072] Mountpoint-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.003372] Initializing cgroup subsys blkio
[    0.003443] Initializing cgroup subsys memory
[    0.003503] Initializing cgroup subsys devices
[    0.003556] Initializing cgroup subsys freezer
[    0.003618] Initializing cgroup subsys net_cls
[    0.003721] CPU: Testing write buffer coherency: ok
[    0.003831] ftrace: allocating 20289 entries in 60 pages
[    0.054145] CPU0: update cpu_capacity 1024
[    0.054221] CPU0: thread -1, cpu 0, socket 15, mpidr 80000f00
[    0.054261] [bcm2709_smp_prepare_cpus] enter
[    0.054410] Setting up static identity map for 0x8240 - 0x8274
[    0.056936] [bcm2709_boot_secondary] cpu:1 started (0) 17
[    0.057379] [bcm2709_secondary_init] enter cpu:1
[    0.057436] CPU1: update cpu_capacity 1024
[    0.057445] CPU1: thread -1, cpu 1, socket 15, mpidr 80000f01
[    0.058026] [bcm2709_boot_secondary] cpu:2 started (0) 18
[    0.058387] [bcm2709_secondary_init] enter cpu:2
[    0.058419] CPU2: update cpu_capacity 1024
[    0.058427] CPU2: thread -1, cpu 2, socket 15, mpidr 80000f02
[    0.058973] [bcm2709_boot_secondary] cpu:3 started (0) 18
[    0.059231] [bcm2709_secondary_init] enter cpu:3
[    0.059259] CPU3: update cpu_capacity 1024
[    0.059268] CPU3: thread -1, cpu 3, socket 15, mpidr 80000f03
[    0.059358] Brought up 4 CPUs
[    0.059470] SMP: Total of 4 processors activated (153.60 BogoMIPS).
[    0.059503] CPU: All CPU(s) started in HYP mode.
[    0.059533] CPU: Virtualization extensions available.
[    0.060516] devtmpfs: initialized
[    0.084520] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 5
[    0.084898] clocksource jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.086040] pinctrl core: initialized pinctrl subsystem
[    0.086874] NET: Registered protocol family 16
[    0.092597] DMA: preallocated 4096 KiB pool for atomic coherent allocations
[    0.093901] bcm2709.uart_clock = 3000000
[    0.098707] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.098767] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.098995] Serial: AMBA PL011 UART driver
[    0.099204] 3f201000.uart: ttyAMA0 at MMIO 0x3f201000 (irq = 83, base_baud = 0) is a PL011 rev2
[    0.606190] console [ttyAMA0] enabled
[    0.610456] bcm2835-mbox 3f00b880.mailbox: mailbox enabled
[    0.689390] bcm2708-dmaengine 3f007000.dma: DMA legacy API manager at f3007000, dmachans=0xf35
[    0.698126] bcm2708-dmaengine 3f007000.dma: Initialized 7 DMA channels (+ 1 legacy)
[    0.706522] bcm2708-dmaengine 3f007000.dma: Load BCM2835 DMA engine driver
[    0.713437] bcm2708-dmaengine 3f007000.dma: dma_debug:0
[    0.719394] SCSI subsystem initialized
[    0.723401] usbcore: registered new interface driver usbfs
[    0.729026] usbcore: registered new interface driver hub
[    0.734492] usbcore: registered new device driver usb
[    0.740260] raspberrypi-firmware soc:firmware: Attached to firmware from 2016-02-01 17:51
[    0.775855] Switched to clocksource arch_sys_counter
[    0.828108] FS-Cache: Loaded
[    0.831360] CacheFiles: Loaded
[    0.845717] NET: Registered protocol family 2
[    0.851415] TCP established hash table entries: 8192 (order: 3, 32768 bytes)
[    0.858667] TCP bind hash table entries: 8192 (order: 4, 65536 bytes)
[    0.865318] TCP: Hash tables configured (established 8192 bind 8192)
[    0.871848] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.877867] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.884702] NET: Registered protocol family 1
[    0.889529] RPC: Registered named UNIX socket transport module.
[    0.895470] RPC: Registered udp transport module.
[    0.900227] RPC: Registered tcp transport module.
[    0.904947] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.912586] hw perfevents: enabled with armv7_cortex_a7 PMU driver, 5 counters available
[    0.922151] futex hash table entries: 1024 (order: 4, 65536 bytes)
[    0.944625] VFS: Disk quotas dquot_6.6.0
[    0.948992] VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
[    0.958611] FS-Cache: Netfs 'nfs' registered for caching
[    0.965080] NFS: Registering the id_resolver key type
[    0.970253] Key type id_resolver registered
[    0.974453] Key type id_legacy registered
[    0.981170] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
[    0.988837] io scheduler noop registered
[    0.992791] io scheduler deadline registered (default)
[    0.998301] io scheduler cfq registered
[    1.004600] BCM2708FB: allocated DMA memory fa800000
[    1.009701] BCM2708FB: allocated DMA channel 0 @ f3007000
[    1.020745] Console: switching to colour frame buffer device 82x26
[    1.032191] Serial: 8250/16550 driver, 0 ports, IRQ sharing disabled
[    1.041469] vc-cma: Videocore CMA driver
[    1.047096] vc-cma: vc_cma_base      = 0x00000000
[    1.053463] vc-cma: vc_cma_size      = 0x00000000 (0 MiB)
[    1.060482] vc-cma: vc_cma_initial   = 0x00000000 (0 MiB)
[    1.067662] vc-mem: phys_addr:0x00000000 mem_base=0x3dc00000 mem_size:0x3f000000(1008 MiB)
[    1.094581] brd: module loaded
[    1.108093] loop: module loaded
[    1.113715] vchiq: vchiq_init_state: slot_zero = 0xba880000, is_master = 0
[    1.123872] Loading iSCSI transport class v2.0-870.
[    1.131261] usbcore: registered new interface driver smsc95xx
[    1.138650] dwc_otg: version 3.00a 10-AUG-2012 (platform bus)
[    1.346344] Core Release: 2.80a
[    1.350947] Setting default values for core params
[    1.357273] Finished setting default values for core params
[    1.564765] Using Buffer DMA mode
[    1.569607] Periodic Transfer Interrupt Enhancement - disabled
[    1.577001] Multiprocessor Interrupt Enhancement - disabled
[    1.584148] OTG VER PARAM: 0, OTG VER FLAG: 0
[    1.590084] Dedicated Tx FIFOs mode
[    1.595443] WARN::dwc_otg_hcd_init:1047: FIQ DMA bounce buffers: virt = 0xba814000 dma = 0xfa814000 len=9024
[    1.608482] FIQ FSM acceleration enabled for :
[    1.608482] Non-periodic Split Transactions
[    1.608482] Periodic Split Transactions
[    1.608482] High-Speed Isochronous Endpoints
[    1.631692] WARN::hcd_init_fiq:412: FIQ on core 1 at 0x803fcf78
[    1.639227] WARN::hcd_init_fiq:413: FIQ ASM at 0x803fd2d4 length 36
[    1.647118] WARN::hcd_init_fiq:438: MPHI regs_base at 0xbb89a000
[    1.654735] dwc_otg 3f980000.usb: DWC OTG Controller
[    1.661321] dwc_otg 3f980000.usb: new USB bus registered, assigned bus number 1
[    1.670275] dwc_otg 3f980000.usb: irq 32, io mem 0x00000000
[    1.677471] Init: Port Power? op_state=1
[    1.682916] Init: Power Port (0)
[    1.687928] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
[    1.696315] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.705095] usb usb1: Product: DWC OTG Controller
[    1.711352] usb usb1: Manufacturer: Linux 4.1.17-v7+ dwc_otg_hcd
[    1.718920] usb usb1: SerialNumber: 3f980000.usb
[    1.726027] hub 1-0:1.0: USB hub found
[    1.731344] hub 1-0:1.0: 1 port detected
[    1.737642] usbcore: registered new interface driver usb-storage
[    1.745355] mousedev: PS/2 mouse device common for all mice
[    1.753220] bcm2835-cpufreq: min=600000 max=900000
[    1.759866] sdhci: Secure Digital Host Controller Interface driver
[    1.767586] sdhci: Copyright(c) Pierre Ossman
[    1.773897] mmc-bcm2835 3f300000.mmc: mmc_debug:0 mmc_debug2:0
[    1.781292] mmc-bcm2835 3f300000.mmc: DMA channels allocated
[    1.826200] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.839506] ledtrig-cpu: registered to indicate activity on CPUs
[    1.847400] hidraw: raw HID events driver (C) Jiri Kosina
[    1.855668] usbcore: registered new interface driver usbhid
[    1.863863] usbhid: USB HID core driver
[    1.869818] Initializing XFRM netlink socket
[    1.876771] NET: Registered protocol family 17
[    1.882945] Key type dns_resolver registered
[    1.890405] Registering SWP/SWPB emulation handler
[    1.899756] registered taskstats version 1
[    1.905565] vc-sm: Videocore shared memory driver
[    1.911798] [vc_sm_connected_init]: start
[    1.918046] [vc_sm_connected_init]: end - returning 0
[    1.926319] Waiting for root device /dev/mmcblk0p2...
[    1.936026] Indeed it is in host mode hprt0 = 00021501
[    1.945915] mmc0: host does not support reading read-only switch, assuming write-enable
[    1.959187] mmc0: new high speed SDHC card at address 59b4
[    1.966937] mmcblk0: mmc0:59b4 NCard 14.7 GiB
[    1.974379]  mmcblk0: p1 p2
[    2.101225] EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
[    2.112543] VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
[    2.115925] usb 1-1: new high-speed USB device number 2 using dwc_otg
[    2.121127] Indeed it is in host mode hprt0 = 00001101
[    2.146061] devtmpfs: mounted
[    2.151393] Freeing unused kernel memory: 440K (80776000 - 807e4000)
[    2.316274] usb 1-1: New USB device found, idVendor=0424, idProduct=9514
[    2.324810] usb 1-1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[    2.334671] hub 1-1:1.0: USB hub found
[    2.340357] hub 1-1:1.0: 5 ports detected
[    2.625905] usb 1-1.1: new high-speed USB device number 3 using dwc_otg
[    2.746199] usb 1-1.1: New USB device found, idVendor=0424, idProduct=ec00
[    2.754942] usb 1-1.1: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[    2.766995] smsc95xx v1.0.4
[    2.829930] smsc95xx 1-1.1:1.0 eth0: register 'smsc95xx' at usb-3f980000.usb-1.1, smsc95xx USB 2.0 Ethernet, b8:27:eb:67:60:6e
[    3.813957] random: systemd urandom read with 68 bits of entropy available
[    3.827816] systemd[1]: systemd 215 running in system mode. (+PAM +AUDIT +SELINUX +IMA +SYSVINIT +LIBCRYPTSETUP +GCRYPT +ACL +XZ -SECCOMP -APPAR
MOR)
[    3.845596] systemd[1]: Detected architecture 'arm'.
[    3.970451] NET: Registered protocol family 10
[    3.978697] systemd[1]: Inserted module 'ipv6'
[    3.988542] systemd[1]: Set hostname to <raspberrypi>.
[    4.081428] uart-pl011 3f201000.uart: no DMA platform data
[    4.438548] systemd[1]: Cannot add dependency job for unit display-manager.service, ignoring: Unit display-manager.service failed to load: No su
ch file or directory.
[    4.462850] systemd[1]: Starting Forward Password Requests to Wall Directory Watch.
[    4.474896] systemd[1]: Started Forward Password Requests to Wall Directory Watch.
[    4.486581] systemd[1]: Expecting device dev-ttyAMA0.device...
[    4.497110] systemd[1]: Starting Remote File Systems (Pre).
[    4.507073] systemd[1]: Reached target Remote File Systems (Pre).
[    4.515288] systemd[1]: Starting Arbitrary Executable File Formats File System Automount Point.
[    4.530871] systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
[    4.544523] systemd[1]: Starting Encrypted Volumes.
[    4.554105] systemd[1]: Reached target Encrypted Volumes.
[    4.561752] systemd[1]: Starting Swap.
[    4.570026] systemd[1]: Reached target Swap.
[    4.576378] systemd[1]: Expecting device dev-mmcblk0p1.device...
[    4.586635] systemd[1]: Starting Root Slice.
[    4.595051] systemd[1]: Created slice Root Slice.
[    4.601756] systemd[1]: Starting User and Session Slice.
[    4.611303] systemd[1]: Created slice User and Session Slice.
[    4.618982] systemd[1]: Starting Delayed Shutdown Socket.
[    4.628490] systemd[1]: Listening on Delayed Shutdown Socket.
[    4.636076] systemd[1]: Starting /dev/initctl Compatibility Named Pipe.
[    4.646706] systemd[1]: Listening on /dev/initctl Compatibility Named Pipe.
[    4.655422] systemd[1]: Starting Journal Socket (/dev/log).
[    4.664979] systemd[1]: Listening on Journal Socket (/dev/log).
[    4.672751] systemd[1]: Starting udev Control Socket.
[    4.681772] systemd[1]: Listening on udev Control Socket.
[    4.689032] systemd[1]: Starting udev Kernel Socket.
[    4.697965] systemd[1]: Listening on udev Kernel Socket.
[    4.705101] systemd[1]: Starting Journal Socket.
[    4.713759] systemd[1]: Listening on Journal Socket.
[    4.720630] systemd[1]: Starting System Slice.
[    4.729111] systemd[1]: Created slice System Slice.
[    4.735815] systemd[1]: Starting File System Check on Root Device...
[    4.749340] systemd[1]: Starting system-systemd\x2dfsck.slice.
[    4.760157] systemd[1]: Created slice system-systemd\x2dfsck.slice.
[    4.768454] systemd[1]: Starting system-getty.slice.
[    4.778224] systemd[1]: Created slice system-getty.slice.
[    4.785664] systemd[1]: Starting system-serial\x2dgetty.slice.
[    4.796141] systemd[1]: Created slice system-serial\x2dgetty.slice.
[    4.804408] systemd[1]: Starting Increase datagram queue length...
[    4.818050] systemd[1]: Starting Restore / save the current clock...
[    4.837415] systemd[1]: Mounted Huge Pages File System.
[    4.845603] systemd[1]: Mounting Debug File System...
[    4.879606] systemd[1]: Starting Load Kernel Modules...
[    4.899885] systemd[1]: Starting Create list of required static device nodes for the current kernel...
[    4.920108] systemd[1]: Mounting POSIX Message Queue File System...
[    4.938087] systemd[1]: Starting udev Coldplug all Devices...
[    4.996064] systemd[1]: Started Set Up Additional Binary Formats.
[    5.004804] systemd[1]: Starting Slices.
[    5.013316] systemd[1]: Reached target Slices.
[    5.026101] systemd[1]: Mounted POSIX Message Queue File System.
[    5.037193] systemd[1]: Mounted Debug File System.
[    5.050573] systemd[1]: Started Increase datagram queue length.
[    5.077132] systemd[1]: Started Load Kernel Modules.
[    5.088976] systemd[1]: Started Create list of required static device nodes for the current kernel.
[    5.106703] systemd[1]: Started Restore / save the current clock.
[    5.137982] systemd[1]: Time has been changed
[    5.185134] systemd[1]: Started udev Coldplug all Devices.
[    5.323395] systemd[1]: Starting Create Static Device Nodes in /dev...
[    5.337972] systemd[1]: Starting Apply Kernel Variables...
[    5.353029] systemd[1]: Mounting Configuration File System...
[    5.367724] systemd[1]: Mounted FUSE Control File System.
[    5.375514] systemd[1]: Starting Syslog Socket.

Raspbian GNU/Linux 8 raspberrypi ttyAMA0

raspberrypi login:
```