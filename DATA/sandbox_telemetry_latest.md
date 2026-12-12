# sandbox_telemetry_parse — 2026-12-12 12:27:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4581075 lines=10421
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10067 |
| `store_fuse_start` | 336 |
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
| `chromeBrowserPssKb` | {'int': 10067} |
| `chromeGpuPssKb` | {'int': 10067} |
| `chromeOtherPssKb` | {'int': 10067} |
| `chromeProcesses` | {'int': 10067} |
| `chromeProfiles` | {'int': 10067} |
| `chromeRendererMaxPssKb` | {'int': 10067} |
| `chromeRendererPssKb` | {'int': 10067} |
| `chromeRenderers` | {'int': 10067} |
| `chromeTabs` | {'int': 10067} |
| `chromeTabsProbedProfiles` | {'int': 10067} |
| `chromeUtilityPssKb` | {'int': 10067} |
| `desktopPssKb` | {'int': 10067} |
| `hostPssKb` | {'int': 10067} |
| `kind` | {'str': 10067} |
| `memAvailableKb` | {'int': 10067} |
| `memTotalKb` | {'int': 10067} |
| `otherPssKb` | {'int': 10067} |
| `processes` | {'int': 10067} |
| `pssFallbackProcesses` | {'int': 10067} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 336} |
| `kind` | {'str': 336} |
| `source` | {'str': 336} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
