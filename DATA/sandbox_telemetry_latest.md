# sandbox_telemetry_parse — 2026-12-12 12:56:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4588763 lines=10443
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10083 |
| `store_fuse_start` | 342 |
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
| `chromeBrowserPssKb` | {'int': 10083} |
| `chromeGpuPssKb` | {'int': 10083} |
| `chromeOtherPssKb` | {'int': 10083} |
| `chromeProcesses` | {'int': 10083} |
| `chromeProfiles` | {'int': 10083} |
| `chromeRendererMaxPssKb` | {'int': 10083} |
| `chromeRendererPssKb` | {'int': 10083} |
| `chromeRenderers` | {'int': 10083} |
| `chromeTabs` | {'int': 10083} |
| `chromeTabsProbedProfiles` | {'int': 10083} |
| `chromeUtilityPssKb` | {'int': 10083} |
| `desktopPssKb` | {'int': 10083} |
| `hostPssKb` | {'int': 10083} |
| `kind` | {'str': 10083} |
| `memAvailableKb` | {'int': 10083} |
| `memTotalKb` | {'int': 10083} |
| `otherPssKb` | {'int': 10083} |
| `processes` | {'int': 10083} |
| `pssFallbackProcesses` | {'int': 10083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 342} |
| `kind` | {'str': 342} |
| `source` | {'str': 342} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
