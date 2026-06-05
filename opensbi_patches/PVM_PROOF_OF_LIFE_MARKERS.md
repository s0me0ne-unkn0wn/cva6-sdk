# OpenSBI PVM proof-of-life markers (TEMPORARY DIAGNOSTIC — revert after localizing the hang)

Injects 6 `ecalli #0` (host putchar) markers into OpenSBI so the FPGA UART shows how
far early boot executes. Uses the PROVEN ecalli host-call path (the bootrom
`opensbi_trap_handler` services host-call #0 = putchar(a0=PVM-r7)), NOT the never-on-HW
direct-NS16550-MMIO console path.

Expected UART after launch: `BSHDPC` then the real `OpenSBI v1.7 ...` banner.
- `B` only          => fault/corruption very early (still in _start / a bad code byte)
- `BSHDP` then stop => hang in console-init / the FDT serial scan (between P and C)
- nothing           => PVM-entry / image broken (CSR launch or fetch)

## Mechanism (verified end-to-end via `polkatool disassemble`)
The polkavm linker lowers, in `.text`:
```
.insn r 0xb, 0, 0, zero, zero, zero    # OPCODE_CUSTOM_0, func3=0 ecalli marker
.quad pvm_putc_md                       # 8-byte absolute ptr (R_RISCV_64) to metadata
```
plus a shared `.polkavm_metadata` `ExternMetadataV2` (symbol "host_putchar",
input_regs=1, has_index=1, index=0) into PVM `ecalli 0`, with the char in a0 (=PVM r7
=HW x8, the reg the handler reads). All 6 sites dedup to import index 0 by symbol.
Build uses `-Wl,--emit-relocs -Wl,--no-relax -Wl,-no-pie` (already in ELFFLAGS).

## Files touched (all under buildroot/output/build/opensbi-1.7/)
- `firmware/fw_base.S`  : `PVM_PUTC` asm macro + the shared `pvm_putc_md` metadata
  (in `.polkavm_metadata`), and a `PVM_PUTC 'B'` in `_start` right after a0/a1 are
  saved to s0/s1 (a0 restored from s0 after). 'B' = the very first guest action.
- `include/sbi/pvm_putc.h` : NEW. `pvm_putc(c)` C inline-asm helper (references the
  external `pvm_putc_md`).
- `lib/sbi/sbi_init.c`  : `#include <sbi/pvm_putc.h>` + 5 markers in `init_coldboot`:
  'S' at entry, 'H' after sbi_heap_init, 'D' after sbi_domain_init,
  'P' after sbi_platform_early_init, 'C' just before sbi_boot_print_banner.

## To revert
Remove the `PVM_PUTC`/metadata block + the `_start` 'B' marker from fw_base.S, delete
include/sbi/pvm_putc.h, and remove the include + 5 `pvm_putc(...)` lines from sbi_init.c.
Then rebuild (same make line) + polkatool link --strip + emit-image.
