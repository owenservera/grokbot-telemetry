# sandbox_telemetry_parse — 2026-12-12 02:32:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4409551 lines=9954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9705 |
| `store_fuse_start` | 231 |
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
| `chromeBrowserPssKb` | {'int': 9705} |
| `chromeGpuPssKb` | {'int': 9705} |
| `chromeOtherPssKb` | {'int': 9705} |
| `chromeProcesses` | {'int': 9705} |
| `chromeProfiles` | {'int': 9705} |
| `chromeRendererMaxPssKb` | {'int': 9705} |
| `chromeRendererPssKb` | {'int': 9705} |
| `chromeRenderers` | {'int': 9705} |
| `chromeTabs` | {'int': 9705} |
| `chromeTabsProbedProfiles` | {'int': 9705} |
| `chromeUtilityPssKb` | {'int': 9705} |
| `desktopPssKb` | {'int': 9705} |
| `hostPssKb` | {'int': 9705} |
| `kind` | {'str': 9705} |
| `memAvailableKb` | {'int': 9705} |
| `memTotalKb` | {'int': 9705} |
| `otherPssKb` | {'int': 9705} |
| `processes` | {'int': 9705} |
| `pssFallbackProcesses` | {'int': 9705} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 231} |
| `kind` | {'str': 231} |
| `source` | {'str': 231} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
