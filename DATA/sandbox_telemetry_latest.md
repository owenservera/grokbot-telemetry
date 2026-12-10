# sandbox_telemetry_parse — 2026-12-10 21:43:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3896539 lines=8627
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8609 |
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
| `chromeBrowserPssKb` | {'int': 8609} |
| `chromeGpuPssKb` | {'int': 8609} |
| `chromeOtherPssKb` | {'int': 8609} |
| `chromeProcesses` | {'int': 8609} |
| `chromeProfiles` | {'int': 8609} |
| `chromeRendererMaxPssKb` | {'int': 8609} |
| `chromeRendererPssKb` | {'int': 8609} |
| `chromeRenderers` | {'int': 8609} |
| `chromeTabs` | {'int': 8609} |
| `chromeTabsProbedProfiles` | {'int': 8609} |
| `chromeUtilityPssKb` | {'int': 8609} |
| `desktopPssKb` | {'int': 8609} |
| `hostPssKb` | {'int': 8609} |
| `kind` | {'str': 8609} |
| `memAvailableKb` | {'int': 8609} |
| `memTotalKb` | {'int': 8609} |
| `otherPssKb` | {'int': 8609} |
| `processes` | {'int': 8609} |
| `pssFallbackProcesses` | {'int': 8609} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
