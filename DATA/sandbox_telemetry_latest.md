# sandbox_telemetry_parse — 2026-12-10 18:41:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3832226 lines=8485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8467 |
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
| `chromeBrowserPssKb` | {'int': 8467} |
| `chromeGpuPssKb` | {'int': 8467} |
| `chromeOtherPssKb` | {'int': 8467} |
| `chromeProcesses` | {'int': 8467} |
| `chromeProfiles` | {'int': 8467} |
| `chromeRendererMaxPssKb` | {'int': 8467} |
| `chromeRendererPssKb` | {'int': 8467} |
| `chromeRenderers` | {'int': 8467} |
| `chromeTabs` | {'int': 8467} |
| `chromeTabsProbedProfiles` | {'int': 8467} |
| `chromeUtilityPssKb` | {'int': 8467} |
| `desktopPssKb` | {'int': 8467} |
| `hostPssKb` | {'int': 8467} |
| `kind` | {'str': 8467} |
| `memAvailableKb` | {'int': 8467} |
| `memTotalKb` | {'int': 8467} |
| `otherPssKb` | {'int': 8467} |
| `processes` | {'int': 8467} |
| `pssFallbackProcesses` | {'int': 8467} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
