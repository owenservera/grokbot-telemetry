# sandbox_telemetry_parse — 2026-12-11 00:36:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3954061 lines=8754
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8736 |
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
| `chromeBrowserPssKb` | {'int': 8736} |
| `chromeGpuPssKb` | {'int': 8736} |
| `chromeOtherPssKb` | {'int': 8736} |
| `chromeProcesses` | {'int': 8736} |
| `chromeProfiles` | {'int': 8736} |
| `chromeRendererMaxPssKb` | {'int': 8736} |
| `chromeRendererPssKb` | {'int': 8736} |
| `chromeRenderers` | {'int': 8736} |
| `chromeTabs` | {'int': 8736} |
| `chromeTabsProbedProfiles` | {'int': 8736} |
| `chromeUtilityPssKb` | {'int': 8736} |
| `desktopPssKb` | {'int': 8736} |
| `hostPssKb` | {'int': 8736} |
| `kind` | {'str': 8736} |
| `memAvailableKb` | {'int': 8736} |
| `memTotalKb` | {'int': 8736} |
| `otherPssKb` | {'int': 8736} |
| `processes` | {'int': 8736} |
| `pssFallbackProcesses` | {'int': 8736} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
