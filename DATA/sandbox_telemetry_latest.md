# sandbox_telemetry_parse — 2026-12-12 01:24:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4391174 lines=9905
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9666 |
| `store_fuse_start` | 221 |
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
| `chromeBrowserPssKb` | {'int': 9666} |
| `chromeGpuPssKb` | {'int': 9666} |
| `chromeOtherPssKb` | {'int': 9666} |
| `chromeProcesses` | {'int': 9666} |
| `chromeProfiles` | {'int': 9666} |
| `chromeRendererMaxPssKb` | {'int': 9666} |
| `chromeRendererPssKb` | {'int': 9666} |
| `chromeRenderers` | {'int': 9666} |
| `chromeTabs` | {'int': 9666} |
| `chromeTabsProbedProfiles` | {'int': 9666} |
| `chromeUtilityPssKb` | {'int': 9666} |
| `desktopPssKb` | {'int': 9666} |
| `hostPssKb` | {'int': 9666} |
| `kind` | {'str': 9666} |
| `memAvailableKb` | {'int': 9666} |
| `memTotalKb` | {'int': 9666} |
| `otherPssKb` | {'int': 9666} |
| `processes` | {'int': 9666} |
| `pssFallbackProcesses` | {'int': 9666} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 221} |
| `kind` | {'str': 221} |
| `source` | {'str': 221} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
