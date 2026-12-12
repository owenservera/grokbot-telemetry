# sandbox_telemetry_parse — 2026-12-12 04:43:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4442245 lines=10048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9773 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 9773} |
| `chromeGpuPssKb` | {'int': 9773} |
| `chromeOtherPssKb` | {'int': 9773} |
| `chromeProcesses` | {'int': 9773} |
| `chromeProfiles` | {'int': 9773} |
| `chromeRendererMaxPssKb` | {'int': 9773} |
| `chromeRendererPssKb` | {'int': 9773} |
| `chromeRenderers` | {'int': 9773} |
| `chromeTabs` | {'int': 9773} |
| `chromeTabsProbedProfiles` | {'int': 9773} |
| `chromeUtilityPssKb` | {'int': 9773} |
| `desktopPssKb` | {'int': 9773} |
| `hostPssKb` | {'int': 9773} |
| `kind` | {'str': 9773} |
| `memAvailableKb` | {'int': 9773} |
| `memTotalKb` | {'int': 9773} |
| `otherPssKb` | {'int': 9773} |
| `processes` | {'int': 9773} |
| `pssFallbackProcesses` | {'int': 9773} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
