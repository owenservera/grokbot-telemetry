# sandbox_telemetry_parse — 2026-12-12 09:01:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4516819 lines=10248
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9931 |
| `store_fuse_start` | 299 |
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
| `chromeBrowserPssKb` | {'int': 9931} |
| `chromeGpuPssKb` | {'int': 9931} |
| `chromeOtherPssKb` | {'int': 9931} |
| `chromeProcesses` | {'int': 9931} |
| `chromeProfiles` | {'int': 9931} |
| `chromeRendererMaxPssKb` | {'int': 9931} |
| `chromeRendererPssKb` | {'int': 9931} |
| `chromeRenderers` | {'int': 9931} |
| `chromeTabs` | {'int': 9931} |
| `chromeTabsProbedProfiles` | {'int': 9931} |
| `chromeUtilityPssKb` | {'int': 9931} |
| `desktopPssKb` | {'int': 9931} |
| `hostPssKb` | {'int': 9931} |
| `kind` | {'str': 9931} |
| `memAvailableKb` | {'int': 9931} |
| `memTotalKb` | {'int': 9931} |
| `otherPssKb` | {'int': 9931} |
| `processes` | {'int': 9931} |
| `pssFallbackProcesses` | {'int': 9931} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 299} |
| `kind` | {'str': 299} |
| `source` | {'str': 299} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
