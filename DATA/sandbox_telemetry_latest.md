# sandbox_telemetry_parse — 2026-12-11 01:18:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3967649 lines=8784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8766 |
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
| `chromeBrowserPssKb` | {'int': 8766} |
| `chromeGpuPssKb` | {'int': 8766} |
| `chromeOtherPssKb` | {'int': 8766} |
| `chromeProcesses` | {'int': 8766} |
| `chromeProfiles` | {'int': 8766} |
| `chromeRendererMaxPssKb` | {'int': 8766} |
| `chromeRendererPssKb` | {'int': 8766} |
| `chromeRenderers` | {'int': 8766} |
| `chromeTabs` | {'int': 8766} |
| `chromeTabsProbedProfiles` | {'int': 8766} |
| `chromeUtilityPssKb` | {'int': 8766} |
| `desktopPssKb` | {'int': 8766} |
| `hostPssKb` | {'int': 8766} |
| `kind` | {'str': 8766} |
| `memAvailableKb` | {'int': 8766} |
| `memTotalKb` | {'int': 8766} |
| `otherPssKb` | {'int': 8766} |
| `processes` | {'int': 8766} |
| `pssFallbackProcesses` | {'int': 8766} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
