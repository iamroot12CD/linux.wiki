raspberry pi2 kernel version 4.1.6 base

```text
$ readelf -h vmlinux
ELF Header:
  Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF32
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           ARM
  Version:                           0x1
  Entry point address:               0x80008000
  Start of program headers:          52 (bytes into file)
  Start of section headers:          84968860 (bytes into file)
  Flags:                             0x5000202, has entry point, Version5 EABI, soft-float ABI
  Size of this header:               52 (bytes)
  Size of program headers:           32 (bytes)
  Number of program headers:         6
  Size of section headers:           40 (bytes)
  Number of section headers:         43
  Section header string table index: 40

```

```text
$ readelf -S vmlinux

There are 43 section headers, starting at offset 0x510859c:

Section Headers:
  [Nr] Name              Type            Addr     Off    Size   ES Flg Lk Inf Al
  [ 0]                   NULL            00000000 000000 000000 00      0   0  0
  [ 1] .head.text        PROGBITS        80008000 008000 000214 00  AX  0   0  4
  [ 2] .text             PROGBITS        80008240 008240 57f598 00  AX  0   0 64
  [ 3] .fixup            PROGBITS        805877d8 5877d8 000028 00  AX  0   0  4
  [ 4] .rodata           PROGBITS        80588000 588000 1639f4 00   A  0   0 64
  [ 5] __bug_table       PROGBITS        806eb9f8 6eb9f8 006d5c 00   A  0   0  1
  [ 6] __ksymtab         PROGBITS        806f2754 6f2754 007100 00   A  0   0  4
  [ 7] __ksymtab_gpl     PROGBITS        806f9854 6f9854 0055b8 00   A  0   0  4
  [ 8] __kcrctab         PROGBITS        806fee0c 6fee0c 003880 00   A  0   0  4
  [ 9] __kcrctab_gpl     PROGBITS        8070268c 70268c 002adc 00   A  0   0  4
  [10] __ksymtab_strings PROGBITS        80705168 705168 01c938 00   A  0   0  1
  [11] __param           PROGBITS        80721aa0 721aa0 000ef0 00   A  0   0  4
  [12] __modver          PROGBITS        80722990 722990 000670 00   A  0   0  4
  [13] __ex_table        PROGBITS        80723000 723000 0010b0 00   A  0   0  8
  [14] .ARM.unwind_idx   ARM_EXIDX       807240b0 7240b0 0304a8 00  AL 19   0  4
  [15] .ARM.unwind_tab   PROGBITS        80754558 754558 048554 00   A  0   0  4
  [16] .notes            NOTE            8079caac 79caac 000024 00  AX  0   0  4
  [17] .vectors          PROGBITS        00000000 7a0000 000020 00  AX  0   0  4
  [18] .stubs            PROGBITS        00001000 7a1000 0002c0 00  AX  0   0 32
  [19] .init.text        PROGBITS        8079d2e0 7ad2e0 042148 00  AX  0   0 32
  [20] .exit.text        PROGBITS        807df428 7ef428 0015b0 00  AX  0   0  4
  [21] .init.proc.info   PROGBITS        807e09d8 7f09d8 00023c 00   A  0   0  1
  [22] .init.arch.info   PROGBITS        807e0c14 7f0c14 0000c8 00   A  0   0  4
  [23] .init.tagtable    PROGBITS        807e0cdc 7f0cdc 000048 00   A  0   0  4
  [24] .init.smpalt      PROGBITS        807e0d24 7f0d24 006590 00   A  0   0  4
  [25] .init.data        PROGBITS        807e72c0 7f72c0 01d044 00  WA  0   0 32
  [26] .data..percpu     PROGBITS        80805000 815000 005080 00  WA  0   0 64
  [27] .data             PROGBITS        8080c000 81c000 085abc 00  WA  0   0 64
  [28] .data..page_align PROGBITS        80892000 8a2000 002000 00  WA  0   0 4096
  [29] .bss              NOBITS          80894000 8a4000 0bd79c 00  WA  0   0 64
  [30] .comment          PROGBITS        00000000 8a4000 00003a 01  MS  0   0  1
  [31] .ARM.attributes   ARM_ATTRIBUTES  00000000 8a403a 00002f 00      0   0  1
  [32] .debug_line       PROGBITS        00000000 8a4069 3a5060 00      0   0  1
  [33] .debug_info       PROGBITS        00000000 c490c9 392ef2a 00      0   0  1
  [34] .debug_abbrev     PROGBITS        00000000 4577ff3 1b3d6b 00      0   0  1
  [35] .debug_aranges    PROGBITS        00000000 472bd60 00d1b0 00      0   0  8
  [36] .debug_ranges     PROGBITS        00000000 4738f10 060318 00      0   0  8
  [37] .debug_frame      PROGBITS        00000000 4799228 13e660 00      0   0  4
  [38] .debug_str        PROGBITS        00000000 48d7888 1e3d90 01  MS  0   0  1
  [39] .debug_loc        PROGBITS        00000000 4abb618 3319df 00      0   0  1
  [40] .shstrtab         STRTAB          00000000 4decff7 0001d9 00      0   0  1
  [41] .symtab           SYMTAB          00000000 4ded1d0 1ad150 10     42 82972  4
  [42] .strtab           STRTAB          00000000 4f9a320 16e27a 00      0   0  1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings)
  I (info), L (link order), G (group), T (TLS), E (exclude), x (unknown)
  O (extra OS processing required) o (OS specific), p (processor specific)

```