# sandbox_telemetry_parse — 2026-12-12 04:16:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4434559 lines=10026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9757 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 9757} |
| `chromeGpuPssKb` | {'int': 9757} |
| `chromeOtherPssKb` | {'int': 9757} |
| `chromeProcesses` | {'int': 9757} |
| `chromeProfiles` | {'int': 9757} |
| `chromeRendererMaxPssKb` | {'int': 9757} |
| `chromeRendererPssKb` | {'int': 9757} |
| `chromeRenderers` | {'int': 9757} |
| `chromeTabs` | {'int': 9757} |
| `chromeTabsProbedProfiles` | {'int': 9757} |
| `chromeUtilityPssKb` | {'int': 9757} |
| `desktopPssKb` | {'int': 9757} |
| `hostPssKb` | {'int': 9757} |
| `kind` | {'str': 9757} |
| `memAvailableKb` | {'int': 9757} |
| `memTotalKb` | {'int': 9757} |
| `otherPssKb` | {'int': 9757} |
| `processes` | {'int': 9757} |
| `pssFallbackProcesses` | {'int': 9757} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
