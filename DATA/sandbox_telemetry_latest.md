# sandbox_telemetry_parse — 2026-12-11 19:08:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4285353 lines=9620
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9442 |
| `store_fuse_start` | 160 |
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
| `chromeBrowserPssKb` | {'int': 9442} |
| `chromeGpuPssKb` | {'int': 9442} |
| `chromeOtherPssKb` | {'int': 9442} |
| `chromeProcesses` | {'int': 9442} |
| `chromeProfiles` | {'int': 9442} |
| `chromeRendererMaxPssKb` | {'int': 9442} |
| `chromeRendererPssKb` | {'int': 9442} |
| `chromeRenderers` | {'int': 9442} |
| `chromeTabs` | {'int': 9442} |
| `chromeTabsProbedProfiles` | {'int': 9442} |
| `chromeUtilityPssKb` | {'int': 9442} |
| `desktopPssKb` | {'int': 9442} |
| `hostPssKb` | {'int': 9442} |
| `kind` | {'str': 9442} |
| `memAvailableKb` | {'int': 9442} |
| `memTotalKb` | {'int': 9442} |
| `otherPssKb` | {'int': 9442} |
| `processes` | {'int': 9442} |
| `pssFallbackProcesses` | {'int': 9442} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 160} |
| `kind` | {'str': 160} |
| `source` | {'str': 160} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
