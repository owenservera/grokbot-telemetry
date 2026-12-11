# sandbox_telemetry_parse — 2026-12-11 12:37:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4170467 lines=9315
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9198 |
| `store_fuse_start` | 99 |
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
| `chromeBrowserPssKb` | {'int': 9198} |
| `chromeGpuPssKb` | {'int': 9198} |
| `chromeOtherPssKb` | {'int': 9198} |
| `chromeProcesses` | {'int': 9198} |
| `chromeProfiles` | {'int': 9198} |
| `chromeRendererMaxPssKb` | {'int': 9198} |
| `chromeRendererPssKb` | {'int': 9198} |
| `chromeRenderers` | {'int': 9198} |
| `chromeTabs` | {'int': 9198} |
| `chromeTabsProbedProfiles` | {'int': 9198} |
| `chromeUtilityPssKb` | {'int': 9198} |
| `desktopPssKb` | {'int': 9198} |
| `hostPssKb` | {'int': 9198} |
| `kind` | {'str': 9198} |
| `memAvailableKb` | {'int': 9198} |
| `memTotalKb` | {'int': 9198} |
| `otherPssKb` | {'int': 9198} |
| `processes` | {'int': 9198} |
| `pssFallbackProcesses` | {'int': 9198} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 99} |
| `kind` | {'str': 99} |
| `source` | {'str': 99} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
