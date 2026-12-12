# sandbox_telemetry_parse — 2026-12-12 06:45:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4478105 lines=10144
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9849 |
| `store_fuse_start` | 277 |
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
| `chromeBrowserPssKb` | {'int': 9849} |
| `chromeGpuPssKb` | {'int': 9849} |
| `chromeOtherPssKb` | {'int': 9849} |
| `chromeProcesses` | {'int': 9849} |
| `chromeProfiles` | {'int': 9849} |
| `chromeRendererMaxPssKb` | {'int': 9849} |
| `chromeRendererPssKb` | {'int': 9849} |
| `chromeRenderers` | {'int': 9849} |
| `chromeTabs` | {'int': 9849} |
| `chromeTabsProbedProfiles` | {'int': 9849} |
| `chromeUtilityPssKb` | {'int': 9849} |
| `desktopPssKb` | {'int': 9849} |
| `hostPssKb` | {'int': 9849} |
| `kind` | {'str': 9849} |
| `memAvailableKb` | {'int': 9849} |
| `memTotalKb` | {'int': 9849} |
| `otherPssKb` | {'int': 9849} |
| `processes` | {'int': 9849} |
| `pssFallbackProcesses` | {'int': 9849} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 277} |
| `kind` | {'str': 277} |
| `source` | {'str': 277} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
