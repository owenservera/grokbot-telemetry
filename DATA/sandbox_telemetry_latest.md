# sandbox_telemetry_parse — 2026-12-12 08:19:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4502429 lines=10212
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9900 |
| `store_fuse_start` | 294 |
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
| `chromeBrowserPssKb` | {'int': 9900} |
| `chromeGpuPssKb` | {'int': 9900} |
| `chromeOtherPssKb` | {'int': 9900} |
| `chromeProcesses` | {'int': 9900} |
| `chromeProfiles` | {'int': 9900} |
| `chromeRendererMaxPssKb` | {'int': 9900} |
| `chromeRendererPssKb` | {'int': 9900} |
| `chromeRenderers` | {'int': 9900} |
| `chromeTabs` | {'int': 9900} |
| `chromeTabsProbedProfiles` | {'int': 9900} |
| `chromeUtilityPssKb` | {'int': 9900} |
| `desktopPssKb` | {'int': 9900} |
| `hostPssKb` | {'int': 9900} |
| `kind` | {'str': 9900} |
| `memAvailableKb` | {'int': 9900} |
| `memTotalKb` | {'int': 9900} |
| `otherPssKb` | {'int': 9900} |
| `processes` | {'int': 9900} |
| `pssFallbackProcesses` | {'int': 9900} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 294} |
| `kind` | {'str': 294} |
| `source` | {'str': 294} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
