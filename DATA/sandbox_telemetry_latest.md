# sandbox_telemetry_parse — 2026-12-12 01:11:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4386508 lines=9893
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9656 |
| `store_fuse_start` | 219 |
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
| `chromeBrowserPssKb` | {'int': 9656} |
| `chromeGpuPssKb` | {'int': 9656} |
| `chromeOtherPssKb` | {'int': 9656} |
| `chromeProcesses` | {'int': 9656} |
| `chromeProfiles` | {'int': 9656} |
| `chromeRendererMaxPssKb` | {'int': 9656} |
| `chromeRendererPssKb` | {'int': 9656} |
| `chromeRenderers` | {'int': 9656} |
| `chromeTabs` | {'int': 9656} |
| `chromeTabsProbedProfiles` | {'int': 9656} |
| `chromeUtilityPssKb` | {'int': 9656} |
| `desktopPssKb` | {'int': 9656} |
| `hostPssKb` | {'int': 9656} |
| `kind` | {'str': 9656} |
| `memAvailableKb` | {'int': 9656} |
| `memTotalKb` | {'int': 9656} |
| `otherPssKb` | {'int': 9656} |
| `processes` | {'int': 9656} |
| `pssFallbackProcesses` | {'int': 9656} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 219} |
| `kind` | {'str': 219} |
| `source` | {'str': 219} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
