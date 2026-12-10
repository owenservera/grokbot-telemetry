# sandbox_telemetry_parse — 2026-12-10 21:48:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3897898 lines=8630
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8612 |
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
| `chromeBrowserPssKb` | {'int': 8612} |
| `chromeGpuPssKb` | {'int': 8612} |
| `chromeOtherPssKb` | {'int': 8612} |
| `chromeProcesses` | {'int': 8612} |
| `chromeProfiles` | {'int': 8612} |
| `chromeRendererMaxPssKb` | {'int': 8612} |
| `chromeRendererPssKb` | {'int': 8612} |
| `chromeRenderers` | {'int': 8612} |
| `chromeTabs` | {'int': 8612} |
| `chromeTabsProbedProfiles` | {'int': 8612} |
| `chromeUtilityPssKb` | {'int': 8612} |
| `desktopPssKb` | {'int': 8612} |
| `hostPssKb` | {'int': 8612} |
| `kind` | {'str': 8612} |
| `memAvailableKb` | {'int': 8612} |
| `memTotalKb` | {'int': 8612} |
| `otherPssKb` | {'int': 8612} |
| `processes` | {'int': 8612} |
| `pssFallbackProcesses` | {'int': 8612} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
