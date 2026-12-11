# sandbox_telemetry_parse — 2026-12-11 23:32:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4362028 lines=9823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9605 |
| `store_fuse_start` | 200 |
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
| `chromeBrowserPssKb` | {'int': 9605} |
| `chromeGpuPssKb` | {'int': 9605} |
| `chromeOtherPssKb` | {'int': 9605} |
| `chromeProcesses` | {'int': 9605} |
| `chromeProfiles` | {'int': 9605} |
| `chromeRendererMaxPssKb` | {'int': 9605} |
| `chromeRendererPssKb` | {'int': 9605} |
| `chromeRenderers` | {'int': 9605} |
| `chromeTabs` | {'int': 9605} |
| `chromeTabsProbedProfiles` | {'int': 9605} |
| `chromeUtilityPssKb` | {'int': 9605} |
| `desktopPssKb` | {'int': 9605} |
| `hostPssKb` | {'int': 9605} |
| `kind` | {'str': 9605} |
| `memAvailableKb` | {'int': 9605} |
| `memTotalKb` | {'int': 9605} |
| `otherPssKb` | {'int': 9605} |
| `processes` | {'int': 9605} |
| `pssFallbackProcesses` | {'int': 9605} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 200} |
| `kind` | {'str': 200} |
| `source` | {'str': 200} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
