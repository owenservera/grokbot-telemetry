# sandbox_telemetry_parse — 2026-12-07 04:45:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2085616 lines=4621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4609 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4609} |
| `chromeGpuPssKb` | {'int': 4609} |
| `chromeOtherPssKb` | {'int': 4609} |
| `chromeProcesses` | {'int': 4609} |
| `chromeProfiles` | {'int': 4609} |
| `chromeRendererMaxPssKb` | {'int': 4609} |
| `chromeRendererPssKb` | {'int': 4609} |
| `chromeRenderers` | {'int': 4609} |
| `chromeTabs` | {'int': 4609} |
| `chromeTabsProbedProfiles` | {'int': 4609} |
| `chromeUtilityPssKb` | {'int': 4609} |
| `desktopPssKb` | {'int': 4609} |
| `hostPssKb` | {'int': 4609} |
| `kind` | {'str': 4609} |
| `memAvailableKb` | {'int': 4609} |
| `memTotalKb` | {'int': 4609} |
| `otherPssKb` | {'int': 4609} |
| `processes` | {'int': 4609} |
| `pssFallbackProcesses` | {'int': 4609} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
