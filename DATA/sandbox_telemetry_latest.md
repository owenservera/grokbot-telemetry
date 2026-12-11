# sandbox_telemetry_parse — 2026-12-11 03:54:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4012794 lines=8902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8862 |
| `store_fuse_start` | 22 |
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
| `chromeBrowserPssKb` | {'int': 8862} |
| `chromeGpuPssKb` | {'int': 8862} |
| `chromeOtherPssKb` | {'int': 8862} |
| `chromeProcesses` | {'int': 8862} |
| `chromeProfiles` | {'int': 8862} |
| `chromeRendererMaxPssKb` | {'int': 8862} |
| `chromeRendererPssKb` | {'int': 8862} |
| `chromeRenderers` | {'int': 8862} |
| `chromeTabs` | {'int': 8862} |
| `chromeTabsProbedProfiles` | {'int': 8862} |
| `chromeUtilityPssKb` | {'int': 8862} |
| `desktopPssKb` | {'int': 8862} |
| `hostPssKb` | {'int': 8862} |
| `kind` | {'str': 8862} |
| `memAvailableKb` | {'int': 8862} |
| `memTotalKb` | {'int': 8862} |
| `otherPssKb` | {'int': 8862} |
| `processes` | {'int': 8862} |
| `pssFallbackProcesses` | {'int': 8862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 22} |
| `kind` | {'str': 22} |
| `source` | {'str': 22} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
