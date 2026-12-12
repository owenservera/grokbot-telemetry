# sandbox_telemetry_parse — 2026-12-12 02:42:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4411963 lines=9961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9710 |
| `store_fuse_start` | 233 |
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
| `chromeBrowserPssKb` | {'int': 9710} |
| `chromeGpuPssKb` | {'int': 9710} |
| `chromeOtherPssKb` | {'int': 9710} |
| `chromeProcesses` | {'int': 9710} |
| `chromeProfiles` | {'int': 9710} |
| `chromeRendererMaxPssKb` | {'int': 9710} |
| `chromeRendererPssKb` | {'int': 9710} |
| `chromeRenderers` | {'int': 9710} |
| `chromeTabs` | {'int': 9710} |
| `chromeTabsProbedProfiles` | {'int': 9710} |
| `chromeUtilityPssKb` | {'int': 9710} |
| `desktopPssKb` | {'int': 9710} |
| `hostPssKb` | {'int': 9710} |
| `kind` | {'str': 9710} |
| `memAvailableKb` | {'int': 9710} |
| `memTotalKb` | {'int': 9710} |
| `otherPssKb` | {'int': 9710} |
| `processes` | {'int': 9710} |
| `pssFallbackProcesses` | {'int': 9710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 233} |
| `kind` | {'str': 233} |
| `source` | {'str': 233} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
