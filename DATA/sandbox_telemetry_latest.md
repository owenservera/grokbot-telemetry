# sandbox_telemetry_parse — 2026-12-12 00:51:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4382215 lines=9881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9647 |
| `store_fuse_start` | 216 |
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
| `chromeBrowserPssKb` | {'int': 9647} |
| `chromeGpuPssKb` | {'int': 9647} |
| `chromeOtherPssKb` | {'int': 9647} |
| `chromeProcesses` | {'int': 9647} |
| `chromeProfiles` | {'int': 9647} |
| `chromeRendererMaxPssKb` | {'int': 9647} |
| `chromeRendererPssKb` | {'int': 9647} |
| `chromeRenderers` | {'int': 9647} |
| `chromeTabs` | {'int': 9647} |
| `chromeTabsProbedProfiles` | {'int': 9647} |
| `chromeUtilityPssKb` | {'int': 9647} |
| `desktopPssKb` | {'int': 9647} |
| `hostPssKb` | {'int': 9647} |
| `kind` | {'str': 9647} |
| `memAvailableKb` | {'int': 9647} |
| `memTotalKb` | {'int': 9647} |
| `otherPssKb` | {'int': 9647} |
| `processes` | {'int': 9647} |
| `pssFallbackProcesses` | {'int': 9647} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 216} |
| `kind` | {'str': 216} |
| `source` | {'str': 216} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
