# sandbox_telemetry_parse — 2026-12-10 12:20:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3704361 lines=8201
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8185 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8185} |
| `chromeGpuPssKb` | {'int': 8185} |
| `chromeOtherPssKb` | {'int': 8185} |
| `chromeProcesses` | {'int': 8185} |
| `chromeProfiles` | {'int': 8185} |
| `chromeRendererMaxPssKb` | {'int': 8185} |
| `chromeRendererPssKb` | {'int': 8185} |
| `chromeRenderers` | {'int': 8185} |
| `chromeTabs` | {'int': 8185} |
| `chromeTabsProbedProfiles` | {'int': 8185} |
| `chromeUtilityPssKb` | {'int': 8185} |
| `desktopPssKb` | {'int': 8185} |
| `hostPssKb` | {'int': 8185} |
| `kind` | {'str': 8185} |
| `memAvailableKb` | {'int': 8185} |
| `memTotalKb` | {'int': 8185} |
| `otherPssKb` | {'int': 8185} |
| `processes` | {'int': 8185} |
| `pssFallbackProcesses` | {'int': 8185} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
