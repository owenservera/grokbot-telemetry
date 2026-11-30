# sandbox_telemetry_parse — 2026-11-30 07:00:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1750802 lines=3876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3868 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3868} |
| `chromeGpuPssKb` | {'int': 3868} |
| `chromeOtherPssKb` | {'int': 3868} |
| `chromeProcesses` | {'int': 3868} |
| `chromeProfiles` | {'int': 3868} |
| `chromeRendererMaxPssKb` | {'int': 3868} |
| `chromeRendererPssKb` | {'int': 3868} |
| `chromeRenderers` | {'int': 3868} |
| `chromeTabs` | {'int': 3868} |
| `chromeTabsProbedProfiles` | {'int': 3868} |
| `chromeUtilityPssKb` | {'int': 3868} |
| `desktopPssKb` | {'int': 3868} |
| `hostPssKb` | {'int': 3868} |
| `kind` | {'str': 3868} |
| `memAvailableKb` | {'int': 3868} |
| `memTotalKb` | {'int': 3868} |
| `otherPssKb` | {'int': 3868} |
| `processes` | {'int': 3868} |
| `pssFallbackProcesses` | {'int': 3868} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
