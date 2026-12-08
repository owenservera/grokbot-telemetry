# sandbox_telemetry_parse — 2026-12-08 20:23:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2902439 lines=6427
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6413 |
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
| `chromeBrowserPssKb` | {'int': 6413} |
| `chromeGpuPssKb` | {'int': 6413} |
| `chromeOtherPssKb` | {'int': 6413} |
| `chromeProcesses` | {'int': 6413} |
| `chromeProfiles` | {'int': 6413} |
| `chromeRendererMaxPssKb` | {'int': 6413} |
| `chromeRendererPssKb` | {'int': 6413} |
| `chromeRenderers` | {'int': 6413} |
| `chromeTabs` | {'int': 6413} |
| `chromeTabsProbedProfiles` | {'int': 6413} |
| `chromeUtilityPssKb` | {'int': 6413} |
| `desktopPssKb` | {'int': 6413} |
| `hostPssKb` | {'int': 6413} |
| `kind` | {'str': 6413} |
| `memAvailableKb` | {'int': 6413} |
| `memTotalKb` | {'int': 6413} |
| `otherPssKb` | {'int': 6413} |
| `processes` | {'int': 6413} |
| `pssFallbackProcesses` | {'int': 6413} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
