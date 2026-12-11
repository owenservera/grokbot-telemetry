# sandbox_telemetry_parse — 2026-12-11 15:19:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4218447 lines=9442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9300 |
| `store_fuse_start` | 124 |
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
| `chromeBrowserPssKb` | {'int': 9300} |
| `chromeGpuPssKb` | {'int': 9300} |
| `chromeOtherPssKb` | {'int': 9300} |
| `chromeProcesses` | {'int': 9300} |
| `chromeProfiles` | {'int': 9300} |
| `chromeRendererMaxPssKb` | {'int': 9300} |
| `chromeRendererPssKb` | {'int': 9300} |
| `chromeRenderers` | {'int': 9300} |
| `chromeTabs` | {'int': 9300} |
| `chromeTabsProbedProfiles` | {'int': 9300} |
| `chromeUtilityPssKb` | {'int': 9300} |
| `desktopPssKb` | {'int': 9300} |
| `hostPssKb` | {'int': 9300} |
| `kind` | {'str': 9300} |
| `memAvailableKb` | {'int': 9300} |
| `memTotalKb` | {'int': 9300} |
| `otherPssKb` | {'int': 9300} |
| `processes` | {'int': 9300} |
| `pssFallbackProcesses` | {'int': 9300} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 124} |
| `kind` | {'str': 124} |
| `source` | {'str': 124} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
