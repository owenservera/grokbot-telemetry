# sandbox_telemetry_parse — 2026-12-03 14:27:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=457146 lines=1019
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1009 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1009} |
| `chromeGpuPssKb` | {'int': 1009} |
| `chromeOtherPssKb` | {'int': 1009} |
| `chromeProcesses` | {'int': 1009} |
| `chromeProfiles` | {'int': 1009} |
| `chromeRendererMaxPssKb` | {'int': 1009} |
| `chromeRendererPssKb` | {'int': 1009} |
| `chromeRenderers` | {'int': 1009} |
| `chromeTabs` | {'int': 1009} |
| `chromeTabsProbedProfiles` | {'int': 1009} |
| `chromeUtilityPssKb` | {'int': 1009} |
| `desktopPssKb` | {'int': 1009} |
| `hostPssKb` | {'int': 1009} |
| `kind` | {'str': 1009} |
| `memAvailableKb` | {'int': 1009} |
| `memTotalKb` | {'int': 1009} |
| `otherPssKb` | {'int': 1009} |
| `processes` | {'int': 1009} |
| `pssFallbackProcesses` | {'int': 1009} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
