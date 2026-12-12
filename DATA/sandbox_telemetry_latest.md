# sandbox_telemetry_parse — 2026-12-12 02:23:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4406689 lines=9946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9699 |
| `store_fuse_start` | 229 |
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
| `chromeBrowserPssKb` | {'int': 9699} |
| `chromeGpuPssKb` | {'int': 9699} |
| `chromeOtherPssKb` | {'int': 9699} |
| `chromeProcesses` | {'int': 9699} |
| `chromeProfiles` | {'int': 9699} |
| `chromeRendererMaxPssKb` | {'int': 9699} |
| `chromeRendererPssKb` | {'int': 9699} |
| `chromeRenderers` | {'int': 9699} |
| `chromeTabs` | {'int': 9699} |
| `chromeTabsProbedProfiles` | {'int': 9699} |
| `chromeUtilityPssKb` | {'int': 9699} |
| `desktopPssKb` | {'int': 9699} |
| `hostPssKb` | {'int': 9699} |
| `kind` | {'str': 9699} |
| `memAvailableKb` | {'int': 9699} |
| `memTotalKb` | {'int': 9699} |
| `otherPssKb` | {'int': 9699} |
| `processes` | {'int': 9699} |
| `pssFallbackProcesses` | {'int': 9699} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 229} |
| `kind` | {'str': 229} |
| `source` | {'str': 229} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
