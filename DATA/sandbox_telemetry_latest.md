# sandbox_telemetry_parse — 2026-12-11 12:06:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4160445 lines=9287
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9177 |
| `store_fuse_start` | 92 |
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
| `chromeBrowserPssKb` | {'int': 9177} |
| `chromeGpuPssKb` | {'int': 9177} |
| `chromeOtherPssKb` | {'int': 9177} |
| `chromeProcesses` | {'int': 9177} |
| `chromeProfiles` | {'int': 9177} |
| `chromeRendererMaxPssKb` | {'int': 9177} |
| `chromeRendererPssKb` | {'int': 9177} |
| `chromeRenderers` | {'int': 9177} |
| `chromeTabs` | {'int': 9177} |
| `chromeTabsProbedProfiles` | {'int': 9177} |
| `chromeUtilityPssKb` | {'int': 9177} |
| `desktopPssKb` | {'int': 9177} |
| `hostPssKb` | {'int': 9177} |
| `kind` | {'str': 9177} |
| `memAvailableKb` | {'int': 9177} |
| `memTotalKb` | {'int': 9177} |
| `otherPssKb` | {'int': 9177} |
| `processes` | {'int': 9177} |
| `pssFallbackProcesses` | {'int': 9177} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 92} |
| `kind` | {'str': 92} |
| `source` | {'str': 92} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
