# sandbox_telemetry_parse — 2026-12-11 22:52:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4352532 lines=9797
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9585 |
| `store_fuse_start` | 194 |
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
| `chromeBrowserPssKb` | {'int': 9585} |
| `chromeGpuPssKb` | {'int': 9585} |
| `chromeOtherPssKb` | {'int': 9585} |
| `chromeProcesses` | {'int': 9585} |
| `chromeProfiles` | {'int': 9585} |
| `chromeRendererMaxPssKb` | {'int': 9585} |
| `chromeRendererPssKb` | {'int': 9585} |
| `chromeRenderers` | {'int': 9585} |
| `chromeTabs` | {'int': 9585} |
| `chromeTabsProbedProfiles` | {'int': 9585} |
| `chromeUtilityPssKb` | {'int': 9585} |
| `desktopPssKb` | {'int': 9585} |
| `hostPssKb` | {'int': 9585} |
| `kind` | {'str': 9585} |
| `memAvailableKb` | {'int': 9585} |
| `memTotalKb` | {'int': 9585} |
| `otherPssKb` | {'int': 9585} |
| `processes` | {'int': 9585} |
| `pssFallbackProcesses` | {'int': 9585} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 194} |
| `kind` | {'str': 194} |
| `source` | {'str': 194} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
