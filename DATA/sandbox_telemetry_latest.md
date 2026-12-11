# sandbox_telemetry_parse — 2026-12-12 00:12:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4372118 lines=9852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9626 |
| `store_fuse_start` | 208 |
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
| `chromeBrowserPssKb` | {'int': 9626} |
| `chromeGpuPssKb` | {'int': 9626} |
| `chromeOtherPssKb` | {'int': 9626} |
| `chromeProcesses` | {'int': 9626} |
| `chromeProfiles` | {'int': 9626} |
| `chromeRendererMaxPssKb` | {'int': 9626} |
| `chromeRendererPssKb` | {'int': 9626} |
| `chromeRenderers` | {'int': 9626} |
| `chromeTabs` | {'int': 9626} |
| `chromeTabsProbedProfiles` | {'int': 9626} |
| `chromeUtilityPssKb` | {'int': 9626} |
| `desktopPssKb` | {'int': 9626} |
| `hostPssKb` | {'int': 9626} |
| `kind` | {'str': 9626} |
| `memAvailableKb` | {'int': 9626} |
| `memTotalKb` | {'int': 9626} |
| `otherPssKb` | {'int': 9626} |
| `processes` | {'int': 9626} |
| `pssFallbackProcesses` | {'int': 9626} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 208} |
| `kind` | {'str': 208} |
| `source` | {'str': 208} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
