# sandbox_telemetry_parse — 2026-12-08 17:21:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2847237 lines=6305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6291 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6291} |
| `chromeGpuPssKb` | {'int': 6291} |
| `chromeOtherPssKb` | {'int': 6291} |
| `chromeProcesses` | {'int': 6291} |
| `chromeProfiles` | {'int': 6291} |
| `chromeRendererMaxPssKb` | {'int': 6291} |
| `chromeRendererPssKb` | {'int': 6291} |
| `chromeRenderers` | {'int': 6291} |
| `chromeTabs` | {'int': 6291} |
| `chromeTabsProbedProfiles` | {'int': 6291} |
| `chromeUtilityPssKb` | {'int': 6291} |
| `desktopPssKb` | {'int': 6291} |
| `hostPssKb` | {'int': 6291} |
| `kind` | {'str': 6291} |
| `memAvailableKb` | {'int': 6291} |
| `memTotalKb` | {'int': 6291} |
| `otherPssKb` | {'int': 6291} |
| `processes` | {'int': 6291} |
| `pssFallbackProcesses` | {'int': 6291} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
