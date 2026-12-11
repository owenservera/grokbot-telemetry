# sandbox_telemetry_parse — 2026-12-11 14:33:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4204060 lines=9406
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9269 |
| `store_fuse_start` | 119 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 9269} |
| `chromeGpuPssKb` | {'int': 9269} |
| `chromeOtherPssKb` | {'int': 9269} |
| `chromeProcesses` | {'int': 9269} |
| `chromeProfiles` | {'int': 9269} |
| `chromeRendererMaxPssKb` | {'int': 9269} |
| `chromeRendererPssKb` | {'int': 9269} |
| `chromeRenderers` | {'int': 9269} |
| `chromeTabs` | {'int': 9269} |
| `chromeTabsProbedProfiles` | {'int': 9269} |
| `chromeUtilityPssKb` | {'int': 9269} |
| `desktopPssKb` | {'int': 9269} |
| `hostPssKb` | {'int': 9269} |
| `kind` | {'str': 9269} |
| `memAvailableKb` | {'int': 9269} |
| `memTotalKb` | {'int': 9269} |
| `otherPssKb` | {'int': 9269} |
| `processes` | {'int': 9269} |
| `pssFallbackProcesses` | {'int': 9269} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 119} |
| `kind` | {'str': 119} |
| `source` | {'str': 119} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
