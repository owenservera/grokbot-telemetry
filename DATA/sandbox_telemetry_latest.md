# sandbox_telemetry_parse — 2026-12-12 12:20:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4578663 lines=10414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10062 |
| `store_fuse_start` | 334 |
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
| `chromeBrowserPssKb` | {'int': 10062} |
| `chromeGpuPssKb` | {'int': 10062} |
| `chromeOtherPssKb` | {'int': 10062} |
| `chromeProcesses` | {'int': 10062} |
| `chromeProfiles` | {'int': 10062} |
| `chromeRendererMaxPssKb` | {'int': 10062} |
| `chromeRendererPssKb` | {'int': 10062} |
| `chromeRenderers` | {'int': 10062} |
| `chromeTabs` | {'int': 10062} |
| `chromeTabsProbedProfiles` | {'int': 10062} |
| `chromeUtilityPssKb` | {'int': 10062} |
| `desktopPssKb` | {'int': 10062} |
| `hostPssKb` | {'int': 10062} |
| `kind` | {'str': 10062} |
| `memAvailableKb` | {'int': 10062} |
| `memTotalKb` | {'int': 10062} |
| `otherPssKb` | {'int': 10062} |
| `processes` | {'int': 10062} |
| `pssFallbackProcesses` | {'int': 10062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 334} |
| `kind` | {'str': 334} |
| `source` | {'str': 334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
