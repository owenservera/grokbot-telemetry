# sandbox_telemetry_parse — 2026-12-12 05:13:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4449403 lines=10068
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9788 |
| `store_fuse_start` | 262 |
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
| `chromeBrowserPssKb` | {'int': 9788} |
| `chromeGpuPssKb` | {'int': 9788} |
| `chromeOtherPssKb` | {'int': 9788} |
| `chromeProcesses` | {'int': 9788} |
| `chromeProfiles` | {'int': 9788} |
| `chromeRendererMaxPssKb` | {'int': 9788} |
| `chromeRendererPssKb` | {'int': 9788} |
| `chromeRenderers` | {'int': 9788} |
| `chromeTabs` | {'int': 9788} |
| `chromeTabsProbedProfiles` | {'int': 9788} |
| `chromeUtilityPssKb` | {'int': 9788} |
| `desktopPssKb` | {'int': 9788} |
| `hostPssKb` | {'int': 9788} |
| `kind` | {'str': 9788} |
| `memAvailableKb` | {'int': 9788} |
| `memTotalKb` | {'int': 9788} |
| `otherPssKb` | {'int': 9788} |
| `processes` | {'int': 9788} |
| `pssFallbackProcesses` | {'int': 9788} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 262} |
| `kind` | {'str': 262} |
| `source` | {'str': 262} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
