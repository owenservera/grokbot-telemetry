# sandbox_telemetry_parse — 2026-12-11 00:37:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3954514 lines=8755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8737 |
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
| `chromeBrowserPssKb` | {'int': 8737} |
| `chromeGpuPssKb` | {'int': 8737} |
| `chromeOtherPssKb` | {'int': 8737} |
| `chromeProcesses` | {'int': 8737} |
| `chromeProfiles` | {'int': 8737} |
| `chromeRendererMaxPssKb` | {'int': 8737} |
| `chromeRendererPssKb` | {'int': 8737} |
| `chromeRenderers` | {'int': 8737} |
| `chromeTabs` | {'int': 8737} |
| `chromeTabsProbedProfiles` | {'int': 8737} |
| `chromeUtilityPssKb` | {'int': 8737} |
| `desktopPssKb` | {'int': 8737} |
| `hostPssKb` | {'int': 8737} |
| `kind` | {'str': 8737} |
| `memAvailableKb` | {'int': 8737} |
| `memTotalKb` | {'int': 8737} |
| `otherPssKb` | {'int': 8737} |
| `processes` | {'int': 8737} |
| `pssFallbackProcesses` | {'int': 8737} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
