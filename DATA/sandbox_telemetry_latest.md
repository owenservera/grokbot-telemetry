# sandbox_telemetry_parse — 2026-12-01 09:56:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2261942 lines=5006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4998 |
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
| `chromeBrowserPssKb` | {'int': 4998} |
| `chromeGpuPssKb` | {'int': 4998} |
| `chromeOtherPssKb` | {'int': 4998} |
| `chromeProcesses` | {'int': 4998} |
| `chromeProfiles` | {'int': 4998} |
| `chromeRendererMaxPssKb` | {'int': 4998} |
| `chromeRendererPssKb` | {'int': 4998} |
| `chromeRenderers` | {'int': 4998} |
| `chromeTabs` | {'int': 4998} |
| `chromeTabsProbedProfiles` | {'int': 4998} |
| `chromeUtilityPssKb` | {'int': 4998} |
| `desktopPssKb` | {'int': 4998} |
| `hostPssKb` | {'int': 4998} |
| `kind` | {'str': 4998} |
| `memAvailableKb` | {'int': 4998} |
| `memTotalKb` | {'int': 4998} |
| `otherPssKb` | {'int': 4998} |
| `processes` | {'int': 4998} |
| `pssFallbackProcesses` | {'int': 4998} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
