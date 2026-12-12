# sandbox_telemetry_parse — 2026-12-12 10:58:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4550188 lines=10341
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10001 |
| `store_fuse_start` | 322 |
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
| `chromeBrowserPssKb` | {'int': 10001} |
| `chromeGpuPssKb` | {'int': 10001} |
| `chromeOtherPssKb` | {'int': 10001} |
| `chromeProcesses` | {'int': 10001} |
| `chromeProfiles` | {'int': 10001} |
| `chromeRendererMaxPssKb` | {'int': 10001} |
| `chromeRendererPssKb` | {'int': 10001} |
| `chromeRenderers` | {'int': 10001} |
| `chromeTabs` | {'int': 10001} |
| `chromeTabsProbedProfiles` | {'int': 10001} |
| `chromeUtilityPssKb` | {'int': 10001} |
| `desktopPssKb` | {'int': 10001} |
| `hostPssKb` | {'int': 10001} |
| `kind` | {'str': 10001} |
| `memAvailableKb` | {'int': 10001} |
| `memTotalKb` | {'int': 10001} |
| `otherPssKb` | {'int': 10001} |
| `processes` | {'int': 10001} |
| `pssFallbackProcesses` | {'int': 10001} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 322} |
| `kind` | {'str': 322} |
| `source` | {'str': 322} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
