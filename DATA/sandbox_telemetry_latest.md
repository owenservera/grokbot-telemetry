# sandbox_telemetry_parse — 2026-12-09 10:07:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3172872 lines=7025
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7011 |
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
| `chromeBrowserPssKb` | {'int': 7011} |
| `chromeGpuPssKb` | {'int': 7011} |
| `chromeOtherPssKb` | {'int': 7011} |
| `chromeProcesses` | {'int': 7011} |
| `chromeProfiles` | {'int': 7011} |
| `chromeRendererMaxPssKb` | {'int': 7011} |
| `chromeRendererPssKb` | {'int': 7011} |
| `chromeRenderers` | {'int': 7011} |
| `chromeTabs` | {'int': 7011} |
| `chromeTabsProbedProfiles` | {'int': 7011} |
| `chromeUtilityPssKb` | {'int': 7011} |
| `desktopPssKb` | {'int': 7011} |
| `hostPssKb` | {'int': 7011} |
| `kind` | {'str': 7011} |
| `memAvailableKb` | {'int': 7011} |
| `memTotalKb` | {'int': 7011} |
| `otherPssKb` | {'int': 7011} |
| `processes` | {'int': 7011} |
| `pssFallbackProcesses` | {'int': 7011} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
