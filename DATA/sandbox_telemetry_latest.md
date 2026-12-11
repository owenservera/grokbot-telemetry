# sandbox_telemetry_parse — 2026-12-11 11:53:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4158109 lines=9281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9172 |
| `store_fuse_start` | 91 |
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
| `chromeBrowserPssKb` | {'int': 9172} |
| `chromeGpuPssKb` | {'int': 9172} |
| `chromeOtherPssKb` | {'int': 9172} |
| `chromeProcesses` | {'int': 9172} |
| `chromeProfiles` | {'int': 9172} |
| `chromeRendererMaxPssKb` | {'int': 9172} |
| `chromeRendererPssKb` | {'int': 9172} |
| `chromeRenderers` | {'int': 9172} |
| `chromeTabs` | {'int': 9172} |
| `chromeTabsProbedProfiles` | {'int': 9172} |
| `chromeUtilityPssKb` | {'int': 9172} |
| `desktopPssKb` | {'int': 9172} |
| `hostPssKb` | {'int': 9172} |
| `kind` | {'str': 9172} |
| `memAvailableKb` | {'int': 9172} |
| `memTotalKb` | {'int': 9172} |
| `otherPssKb` | {'int': 9172} |
| `processes` | {'int': 9172} |
| `pssFallbackProcesses` | {'int': 9172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 91} |
| `kind` | {'str': 91} |
| `source` | {'str': 91} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
