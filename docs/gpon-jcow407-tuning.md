# JCOW407 GPON tuning notes (from a working 23.05 build)

These notes come from another JCOW407 user running a custom 23.05
`airoha/en7528` tree (jcow414 base + JCOW407 DTB). They are useful as a
reference when comparing with this repository's 25.12 + external `airoha_all`
(`6.18.64`) build.

## 1. QDMA1 TX congestion / rate limiter

- Endianness on `0x00a0` (`struct qregs_tx_congest_cfg`): on little-endian
  MIPS the half-word order was inverted. The working value was
  `0xe00700fa` for `dyncong_tick = 250 (0x00fa)` + `bitfield_0 = 0xe007`,
  instead of `0x00fae007`.
- Egress rate limiter: `QDMA1 + 0x620`
  (`QDMA_CSR_EGRESS_RATELIMIT_CFG2`). `0x1f40` throttled upload; setting it to
  `0x31` (matching `0x0098 = 0x80010031`, timeslice 49) removed the artificial
  upload ceiling.
- DBA alignment in `qdma_set_tx_dba_report`:
  - `0x0150 = 0x80280019`
  - `0x0160` (`ch_lim_en`) = `0x00000000`
  - `0x009c` (`tx_limit_param`) types 0..3 = `0xfb49`, `0x4000`, `0xfb49`,
    `0x7fff`

## 2. GPON MAC / PSE / GDMA2

- GPON MAC init:
  - `gpon_idle_gem_threshold = 0x001A`
  - `GPON_DBG_TX_SYNC_OFFSET = 0x00000003`
  - `0x40e4[7:0] = 0x0a`
  - clear bit 26 of `0x4200`
- PSE / GDMA2:
  - `PSE_FQ_MAX = 0xe0`
  - `PSE_BUF_TOTAL_THR = 224`
  - `GDMA2_VLAN_CHECK = 0x81000000`
  - `GDMA2_LEN_CFG = 0x07d0003c`

## 3. OMCI extended VLAN / 802.1p mapper

- ME 256 and ME 257: `omci_agent_set_masked_object`, advertise 256 GEMs and
  the `JCOW407` equipment ID.
- ME 171 / ME 84 PCP filtering: when `mapper_pcp` is valid, Extended VLAN
  rules whose filter inner/outer P-bits do not match must be skipped instead
  of overwriting `mapper_pcp`. Guard the `if (filter)` path with
  `if (!mapper_pcp_valid)`. Without this, VLAN WAN traffic can land on a
  wrong/dead queue instead of the active T-CONT/GEM.
- Bottom-up GEM IWTP (ME 266) linking: when the 802.1p mapper (ME 130)
  forward slots are `0` or `0xffff`, scan active GEM IWTP instances pointing
  at the mapper with Interworking Option = 5 (802.1p mapper).

## 4. Debugging aid

Adding a read-only debugfs dumper for:

- `gpon` (`0x1fb64000`)
- `qdma1` (`0x1fb55000`)
- `fe` (`0x1fb50000`)
- last-TX `ch` / `gem` / `q` / `free_desc` (`txinfo`)

made it easy to diff live hardware registers against the stock firmware.

## Applicability to this tree (`airoha_all` / 6.18)

The 23.05 tree and this tree do not share the same driver/OMCI source layout,
so these values cannot be copied in blindly.

| Item | Current `airoha_all` state | Action needed |
|---|---|---|
| QDMA1 `0x00a0` endianness | Different register/struct names; uses newer QDMA/TRTCM code | Needs a target patch against the external tree |
| `0x620` egress rate limiter | Not set to `0x31` in the current code | Needs verification/patch |
| DBA report values | Uses `airoha_qdma_set_gpon_dba_report()` and TRTCM helpers; values differ | Needs a targeted patch |
| `gpon_idle_gem_threshold` | EN7528 uses `GPON_IDLE_GEM_THLD_DEFAULT = 0x00a0` | Change EN7528 to `0x001a` |
| `GPON_DBG_TX_SYNC_OFFSET` | Only read for byte-delay calculations | Add the `0x00000003` write for EN7528 |
| `0x40e4` / `0x4200` | Not present | Needs a targeted patch |
| `PSE_FQ_MAX` | `EN7528_PSE_FQ_MAX = 0xe0` | Already matches |
| `PSE_BUF_TOTAL_THR` | Uses `0x40` in the current EN7528 PSE path | Change to `224` if the stock value is confirmed |
| `GDMA2_VLAN_CHECK` / `GDMA2_LEN_CFG` | Not present | Needs a targeted patch |
| OMCI ME 256/257 | Refactored `net/xpon/omci`; no `agent.c`; ME 256/257 exist | Verify GEM/equipment advertisement |
| ME 171/84 PCP filter | Refactored OMCI code; no `mapper_pcp` symbol in this tree | Port against the new OMCI core |
| ME 266 GEM IWTP | GEM IWTP/802.1p mapper handling exists in `mib.c` | Verify the bottom-up linking case |
| Debugfs dumper | PPE/WED debugfs only | Add GPON/QDMA1/FE dumper if needed |

### Current imported subset

`target/linux/airoha/patches-external-6.18/001-gpon-en7528-stock-tuning.patch`
is applied to the external tree after it is cloned. It carries only the
low-risk, directly mappable changes:

- EN7528 `gpon_idle_gem_threshold` `0x1a`
- EN7528 `GPON_DBG_TX_SYNC_OFFSET = 3`
- `0x40e4[7:0] = 0x0a`
- clear bit 26 of `0x4200`

The QDMA congestion/DBA/rate-limiter, PSE threshold, GDMA2 VLAN and OMCI
changes are **not** included yet; they need a hardware-tested port against the
new driver/OMCI core.

### Important build note

This repository uses `CONFIG_KERNEL_GIT_CLONE_URI` to build against the
external `airoha_all` kernel. In that mode OpenWrt does **not** apply the
normal `target/linux/airoha/patches-6.18` directory. The external patch
directory above is applied by `include/kernel-defaults.mk` after the external
tree is extracted. Other fixes must therefore be carried either:

1. in a small patch set applied to the external kernel tree after cloning, or
2. directly in a fork of `airoha_all`, or
3. by switching back to a patch-based kernel tree.

They cannot be added to the existing target patch directory and expect them
to apply.
